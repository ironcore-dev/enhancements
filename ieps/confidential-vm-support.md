---
title: Confidential VM Support

iep-number: XXX

creation-date: 2026-11-24

status: implementable

authors:

- "@SamiraBriongos"
- "@byteocean"

reviewers:

- "@main-reviewer-1"
- "@main-reviewer-2"

---

# IEP-XXX: Confidential VM Support

## Table of Contents

- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [API Changes](#api-changes)
  - [Example Machine](#example-machine)
  - [Requesting Fresh Evidence](#requesting-fresh-evidence)
  - [Challenge Binding](#challenge-binding)
  - [Controller and Provider Interaction](#controller-and-provider-interaction)
  - [Guest Agent](#guest-agent)
- [Security Considerations](#security-considerations)
- [Testing Strategy](#testing-strategy)
  - [API and Controller Tests](#api-and-controller-tests)
  - [Provider Tests](#provider-tests)
  - [Hardware Integration Tests](#hardware-integration-tests)
- [Alternatives](#alternatives)
  - [Explicit Confidential Flag in Machine Spec](#explicit-confidential-flag-in-machine-spec)
  - [Separate Attestation Request Object](#separate-attestation-request-object)
  - [Dedicated Attestation RPC](#dedicated-attestation-rpc)
  - [Nonce in an Annotation](#nonce-in-an-annotation)
  - [Integrated Verification or Secret Release](#integrated-verification-or-secret-release)

## Summary

A confidential VM protects its memory and execution state with a hardware
trusted execution environment (TEE). This proposal adds confidential VMs and
nonce-based attestation to the IronCore `Machine` API.

Users request confidential execution by selecting a MachineClass that advertises
confidential computing capabilities. The provider chooses the supported TEE implementation
and applies its launch configuration. Users do not need to request Intel TDX or
AMD SEV-SNP separately. An ordinary VM should not be created instead of a confidential one.

Hosts must already support confidential computing and have it enabled in BIOS and include the
required packages. These are prerequisites and getting the host ready is outside the proposal.

The initial implementation and hardware validation use Intel TDX. The common
Machine API, provider contract, and attestation challenge construction also
support AMD SEV-SNP by design. AMD hardware validation remains future work.

An optional immutable `userDataRef` supplies guest initialization data through
a Secret reference. For confidential classes, the provider computes its hash, binds  
this measurement into launch evidence and passes userData contents through the 
confidential launch path so guest tools consume it. Providers can supply a
documented default when the reference is omitted.

An imperative `attestation` subresource returns fresh evidence for a running
confidential VM. A caller submits a nonce, the provider retrieves raw evidence
from a guest attestation agent over vsock, and the API server returns the quote
and format metadata in the response. Supported guest images already contain the required tools. 

IronCore does not store quotes or attestation history. An independent verifier
checks the evidence and makes trust and key-release decisions. 

## Motivation

Confidential computing protects guest memory and execution state from the
host, hypervisor, and infrastructure administrators. Users should be able to
request it like other Machine capabilities.

Memory protection alone does not establish trust. An independent verifier
also needs evidence describing the TEE and VM launch, bound to a fresh
challenge to prevent replays. Exposing it through the Machine API lets the
verifier evaluate the VM before trusting it or releasing data to it.

### Goals

- Allow users to request hardware-backed confidential execution by selecting a
  confidential MachineClass.
- Report an error when reconciliation cannot provide the requested
  confidential execution.
- Allow users to reference immutable guest initialization data and bind it to
  a confidential VM's launch measurements.
- Allow callers to request fresh attestation evidence through an imperative
  subresource without changing Machine desired state.
- Return raw evidence and format metadata directly in the response, without
  storing quotes or attestation results in IronCore.
- Support different TEE technologies through the same Machine API.
- Preserve the behavior of existing, non-confidential Machines.

### Non-Goals

- Provisioning hosts, enabling TDX or SEV-SNP in BIOS, or installing host
  software. IronCore metal automation may automate this preparation separately
  in the future.
- Implementing an attestation verifier in IronCore.
- Defining trusted launch measurements, TCB policies, certificate trust stores,
  or workload authorization policies.
- Implementing a key broker, key-release protocol, secret delivery mechanism,
  or workload identity system based on attestation.
- Automatically encrypting VM disks or network traffic because a confidential
  MachineClass was selected.
- Implementing continuous attestation solutions or assuming runtime trustworthiness
  from a single evidence response.
- Requiring all MachinePool implementations to support confidential VMs.
- Supporting live migration of confidential VMs in the initial implementation.
- Building guest images or installing attestation tools when a VM launches.
- Persisting attestation history or providing an audit and evidence-retention
  service. These can be addressed by a separate enhancement.

## Proposal

This section describes the changes proposed to the API and how we envision the attestation
request procedure.

### API Changes

A MachineClass advertises whether it provides confidential execution. Its
provider supplies the implementation technology as information, not as a
separate user requirement:

```go
type MachineClass struct {
    // Metadata and Capabilities are omitted.

    // Confidential marks a class that requires confidential execution.
    // +optional
    Confidential bool `json:"confidential,omitempty"`
}
```

Existing classes without the Confidential field remain non-confidential. Providers
advertise confidential classes only when their hosts and launch stacks support
them. Class matching must preserve this distinction: a confidential class must
never resolve to an ordinary class through a CPU and memory fallback. Providers
choose the supported implementation, so class names do not need to expose TDX or
SEV-SNP.

Add an optional reference to include guest initialization data in
`Machine.spec`:

```go
type MachineSpec struct {
    // Existing fields are omitted.

    // UserDataRef selects guest initialization data from a Secret.
    // The Secret and this reference are immutable after Machine creation.
    // +optional
    UserDataRef *commonv1alpha1.SecretKeySelector `json:"userDataRef,omitempty"`
}
```

The selected Secret contains configuration information for the VM. It must be
immutable since its hash is bound to the attestation quote. The provider reads the
named key when creating the VM and must not replace or ignore its contents.

For a confidential class, it is passed through the confidential initdata
launch path. The VM has guest tools already installed that consume and validate this
initdata against the value committed in the quote at launch time. This measurement 
is also part of the signed launch evidence. The provider must reject a payload 
it cannot measure. Without a reference, it can generate a documented default.

For ordinary classes, the Secret can carry optional provider-specific guest
user data. No confidential measurement is implied without a confidential class.
The payload must contain only configuration data, not private keys or other secret material.

### Example Machine

The following example requests a confidential VM with initdata. The other
Machine resources and references follow the existing API.

```yaml
apiVersion: compute.ironcore.dev/v1alpha1
kind: Machine
metadata:
  name: confidential-vm
spec:
  machineClassRef:
    name: confidential-standard
  userDataRef:
    name: confidential-vm-initdata
    key: initdata.toml
  volumes:
    - name: rootdisk # The first disk is the root disk.
      volumeRef:
        name: my-volume
```

### Requesting Fresh Evidence

A caller submits a fresh 32-byte cryptographically random nonce to the
Machine's `attestation` subresource:

```http
POST /apis/compute.ironcore.dev/v1alpha1/namespaces/<namespace>/machines/<machine-name>/attestation
   Content-Type: application/json                                                                                                                                                                                                                                                                                           
                                                                                                                                                                                                                                                                                                                            
   {                                                                                                                                                                                                                                                                                                                        
     "nonce": "<base64-encoded-32-byte-nonce>"                                                                                                                                                                                                                                                                              
   } 
```

The request contains only the nonce. The API server decodes it and constructs
the report data described in [Challenge Binding](#challenge-binding). The
Machine must use a confidential class and be running. The request must not
create, start, or reboot it.

For an Intel TDX Machine, a successful response looks like:

 ```http                                                                                                                                                                                                                                                                                                                    
   HTTP/1.1 200 OK                                                                                                                                                                                                                                                                                                          
   Content-Type: application/json                                                                                                                                                                                                                                                                                           
                                                                                                                                                                                                                                                                                                                            
   {                                                                                                                                                                                                                                                                                                                        
     "quote": "<base64-encoded-tdx-quote>",                                                                                                                                                                                                                                                                                 
     "quoteFormat": "INTELTDXQuote",                                                                                                                                                                                                                                                                                        
     "reportDataFormat": "ironcore.dev/attestation/v1"                                                                                                                                                                                                                                                                      
   }                                                                                                                                                                                                                                                                                                                        
 ``` 

For Intel TDX, `QuoteFormat` is `INTELTDXQuote` and `Quote` contains the raw TDX
quote. An AMD SEV-SNP provider uses `AMDSEVSNPAttestationReport` and a raw SNP
attestation report. The `reportDataFormat` field identifies how the challenge report data was 
constructed.

Clients authenticate through the normal IronCore API server mechanisms and authorize 
against `machines/attestation`. Provider routing follows the exec model. Defining external 
verifier identities, identity propagation, and verifier-specific authorization policies 
is left to a future enhancement.

A successful response returns only evidence and its metadata. It does not mark the VM as verified. 
Callers that need evidence later must store it themselves. Invalid requests and retrieval failures 
return an error. The caller can retry with a fresh nonce after a failure or timeout.

### Challenge Binding

The nonce must be incorporated into the evidence returned by the TEE. A
retrieval timestamp or a hash recorded outside the signed evidence does not
provide a freshness guarantee.

For the initial TDX implementation, the API server constructs the
64-byte TDX `REPORTDATA` field as follows:

```text
SHA-256(
    "ironcore.dev/attestation/v1" || 0x00 ||
    nonce ||
    string(machine.metadata.uid) ||
    machine.status.machineID
) || 32 zero bytes
```

The API server passes the constructed bytes to the guest attestation agent through 
the provider. The provider maps the common 64-byte report data to TDX `REPORTDATA` or SNP
`REPORT_DATA`. It places the digest at the beginning of REPORTDATA and fills the remaining 
bytes with zeros. Both technologies can therefore use `reportDataFormat: ironcore.dev/attestation/v1` 
without changing the common challenge construction. The verifier should be 
able to independently reconstruct the expected report data.

Initdata is separate from the freshness challenge. During VM creation, the
confidential launch stack commits its digest to a hardware launch measurement.
For a confidential class, the verifier retrieves the referenced immutable 
payload or obtains the provider’s documented default. It derives the expected 
initdata measurement and compares that measurement with the signed quote.
Requesting fresh evidence with a new nonce does not change the initdata or
launch measurements.

Any future change to the challenge construction requires a new format
identifier. 

### Controller and Provider Interaction

When creating a Machine, the poollet resolves the selected class and forwards
its attributes and optional user data to the provider. A provider 
that cannot honor the confidential class must return an error instead of launching
an ordinary VM.

For attestation, the API server locates the Machine's provider and forwards
the request to it. The provider must find a running VM with a provider machine ID
and must not create or start one. On success, the API server returns the raw 
quote and format metadata directly to the caller.

### Guest Agent

The initial implementation uses an attestation agent inside the guest,
reachable by the provider over vsock. The provider sends the constructed
report data to this agent. Supported Linux guest images include a compatible
kernel and the preinstalled agent.

## Security Considerations

A provider can support confidential execution only when its host prerequisites,
VM launch support, and evidence retrieval work with supported guest images.

A controller must not accept a confidential MachineClass and then ignore it
because its provider lacks support. The provider must return an explicit error.

A quote alone does not prove that a VM is trustworthy. An independent
verifier must validate signatures, certificates, TCB claims, launch
measurements, and the nonce binding before using the result to trust the VM.
The nonce creates freshness only if the verifier generates a fresh random value
and checks its binding in the quote. Retrieval timestamps and audit metadata
do not substitute for checking signed report data. Secret material must not be
embedded in a nonce, a user-data payload, or the signed report data.

`userDataRef` references the complete initialization set of configuration 
files and settings. Measuring that payload protects its integrity, not its confidentiality. 
Secret material must still be released only through a trusted mechanism after verification.

A host can still delay requests and deny service. This affects availability
without compromising evidence validity.

Confidential memory does not implicitly protect disks, networking, cloud-init
or ignition data, or data sent to an unverified endpoint. Volume encryption and
authenticated networking continue to use their own mechanisms. Users must not
release secrets to a VM solely because a confidential MachineClass was selected
or an attestation request succeeded.

## Testing Strategy

### API and Controller Tests

- Verify existing Machine and MachineClass compatibility.
- Verify `userDataRef` and Secret immutability, namespace and class-matching 
  behavior without fallback to an ordinary class.
- Verify nonce hashing and the common report-data construction for TDX
  `REPORTDATA` and SNP `REPORT_DATA`.
- Verify the attestation response and format identifiers for `INTELTDX` and
  `AMDSEVSNP` with fake evidence.
- Verify subresource authorization, nonce validation, running-VM requirements,
  and error responses without changing Machine state or storing quotes.
- Verify that an unsupported confidential request or launch failure returns an
  error without creating an ordinary VM.

### Provider Tests

Use a fake confidential launch stack, guest attestation agent and vsock
transport to verify that:

- The provider passes the exact referenced initdata to the launch stack and
  rejects initdata it cannot measure.
- The provider resolves the correct runtime VM and sends the exact report data
  supplied by the API server.
- The provider returns the raw quote without provider-specific re-encoding.
- Other provider status calls do not cause evidence generation.

Provider tests initially cover Intel TDX and libvirt. Common API server 
tests cover the TDX and SNP API representations with fake evidence.

### Hardware Integration Tests

On machines that support TDX, use a valid guest image with the attestation
agent preinstalled and verify that:

- A confidential Machine launches with the expected initdata measurement.
- Successive subresource requests produce fresh evidence for an independent
  verifier without changing the initdata measurement.
- The verifier accepts valid evidence and rejects altered evidence, unexpected
  challenges, and unexpected initdata measurements.
- Existing Machines continue to run without exposing attestation evidence.

AMD SEV-SNP launch and quote validation require an SNP provider and suitable
hardware before end-to-end SNP support can be claimed.

## Alternatives

### Explicit Confidential Flag in Machine Spec

An earlier design used `spec.confidential: true` as a provider-neutral request
independent of the MachineClass. This would let users request confidential
execution without knowing which TEE a provider offers and would avoid
confidential class proliferation.

However, it requires a new immutable Machine field and corresponding provider
interfaces, as well as validation when the provider lacks support. Using
MachineClasses avoids adding that second declaration when a class already
describes the launch offering.

### Separate Attestation Request Object

A `MachineAttestationObject` CRD could represent each immutable attestation
request, with its nonce in spec and quote and result in status. This would
support controller-managed retries, asynchronous retrieval after the caller
disconnects, and user-visible history.

That model requires another public API, controller reconciliation, RBAC rules,
and cleanup of completed objects. Storing every quote also consumes etcd space
and creates additional watch traffic. The initial design needs only synchronous
evidence retrieval, so the subresource avoids this lifecycle overhead.

Keeping the nonce in `Machine.spec` and the quote in `Machine.status` would also
turn a one-shot operation into a reconciliation workflow with request phases
and stale-response handling. A typical quote can be about 5 KB, or roughly
6.7 KB when base64-encoded. Although this fits in a Kubernetes object, storing
it in every confidential Machine adds etcd storage and increases get, list,
and watch payloads. Each new quote also produces a full Machine update for
watchers. The imperative API avoids these Machine updates and keeps quotes out
of status.

### Dedicated Attestation RPC

A verifier could call a dedicated provider RPC directly rather than use an
IronCore subresource. This removes API server involvement but requires the
verifier to discover and reach each provider, with separate routing,
authentication, and authorization. The subresource keeps these concerns behind
the existing IronCore API boundary.

### Nonce in an Annotation

An annotation could request attestation through reconciliation, but it would
not provide a natural synchronous response. It also offers weaker validation
and less discoverability than a typed subresource.

### Integrated Verification or Secret Release

IronCore could verify evidence and release workload secrets itself. This
would require launch policy, TCB, certificate, and key-lifecycle management.
Keeping these concerns external matches the Machine API's role as an
infrastructure abstraction and lets users choose their own verification
policies. 