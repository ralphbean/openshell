---
authors:
  - "@ralphbean"
state: draft
links:
  - https://github.com/ai-openshell/openshell/issues/5463
---

# RFC 0032 - First-class OCI image mounts

## Summary

Let a sandbox attach digest-pinned OCI image content at a chosen path without
building a combined workload image or preparing a PVC. The attachment is
read-only, fixed for the sandbox's lifetime, and separate from the image that
runs the workload. Callers can put the same attachment on a saved workload
template.

The API expresses this as a sandbox image mount rather than Kubernetes driver
configuration. The Kubernetes driver is the first implementation. An operator
approves which images a workspace may attach, and the sandbox's filesystem
policy separately decides whether its processes can access the mounted path.

## Motivation

A repository's development image can supply its usual build tools, while a
separate image supplies an agent harness. Today a user must rebuild a combined
image for each repository, copy those files into another image, or move them
through a PVC. The content is already immutable and published in an OCI
registry; these workarounds add build and storage work without changing what
the sandbox needs to run.

The Kubernetes driver has caller-configured PVC mounts, but those are a
driver-specific escape hatch. An image attachment is part of the workload
itself: a caller should be able to save it beside the primary image in a
template, and the gateway should be able to validate and authorize it before
asking a driver to create anything. The request and the discussion that led
here are in [#5463](https://github.com/ai-openshell/openshell/issues/5463).

## Non-goals

- Mutable image mounts, tag-only references, or changing an attachment on a
  running or stopped sandbox.
- Implicit filesystem policy access to the mount target.
- A general registry authorization service or caller-selected pull credentials.
- Implementing the first-class attachment on Docker, Podman, VM, or MXC in
  this change. Each driver must add and advertise support independently.
- Replacing the existing driver-config PVC mounts or Podman's separate
  driver-config image mount.

## Proposal

### Workload API

Add an `ImageMount` with `image` and `target` fields. The image is a fully
qualified OCI reference containing an explicit registry and a SHA-256 digest;
an optional tag is descriptive, while the digest selects the content. The
target is an absolute container path. Add repeated `image_mounts` fields to
inline `SandboxTemplate`, saved `SandboxWorkloadConfig`, and
`DriverSandboxTemplate` so the request survives gateway storage and driver
transport. An omitted field preserves existing workload behavior.

The CLI accepts repeatable `--image-mount image=REF,target=PATH` values on
sandbox and workload-template creation. A create request using a saved
template uses that template's mounts; it cannot add inline mounts. The Rust
SDK exposes the same typed attachment. For example:

```shell
openshell sandbox create \
  --from registry.example.com/team/devcontainer:stable \
  --image-mount image=registry.example.com/team/harness@sha256:<digest>,target=/opt/agent-tools \
  --policy policy.yaml \
  -- /opt/agent-tools/bin/agent
```

Shared validation bounds the number and length of attachments, rejects
malformed references, and rejects overlapping targets. Drivers also check the
workspace root, OpenShell control paths, and their own existing mounts. A
mount below the workspace root may be valid; a mount replacing or containing
that root is not.

### Operator approval and sandbox access

When resource admission is enabled, the operator supplies positive
`resource_admission.image_mounts` rules for the selected compute driver. Each
rule names one exact workspace, registry, and repository. It may name one
SHA-256 digest or omit the digest to approve any digest in that exact
repository. There are no wildcards, prefix matches, deny rules, or approvals
in image publisher labels. An unmatched attachment is denied. Disabling
resource admission skips operator image approval but does not skip syntax,
target, read-only, or driver-capability checks.

The gateway uses the authorized workspace identity and checks attachments
before provisioning. The driver applies the same admission policy at its
validation boundary. The existing gateway-to-driver admission configuration
and acknowledgement carry the new rules; a driver that cannot acknowledge
them cannot be selected with those rules configured. Caller `driver_config`
does not grant image approval.

Approval permits attaching content, not reading it from inside the sandbox.
The effective filesystem policy must grant the workload access to the target.
Attaching an image does not edit that policy.

### Driver and lifecycle contract

A compute driver advertises an image-mount capability only when it implements
the attachment. The gateway rejects a request before a driver create or start
RPC when the selected driver has not advertised support. A narrow,
workspace-authorized capability query lets callers detect support without
revealing operator approval rules.

The Kubernetes driver renders each attachment as an image volume mounted
read-only in the agent container. It uses the operator-configured image-pull
Secrets and pull policy. Kubernetes image volumes require a cluster and node
runtime that support them; the first implementation targets Kubernetes 1.36
or newer. Other built-in drivers reject first-class attachments until they
implement the contract.

The requested reference and target remain part of the sandbox's stored
workload. The Kubernetes driver also records the admitted image identity and
target alongside the rendered resource so later checks can detect changes
to either. Start, recovery, reconciliation, and primary-image replacement
must retain the attachment and recheck current operator approval. Revoking a
rule prevents a new start and follows the existing reconciliation path for a
running workload. Updating the primary image does not update an attachment.

### Compatibility and rollout

Older protobuf readers ignore new fields, so a mixed-version gateway fleet
can silently omit a mount when it reads a saved template. Operators must
upgrade all gateway instances before using image mounts. A caller should
preflight requests that explicitly contain mounts and reject a gateway or
driver without support. The saved-template preflight needs an authorization
design that preserves write-only template creation; see Open questions.

Existing sandboxes and templates with no image mounts decode with an empty
list and follow their current lifecycle paths. The Kubernetes driver does
not require `allow_driver_config` for first-class mounts.

## Implementation plan

1. Add the typed API, shared validation, and gateway/driver capability
   negotiation. Keep unsupported drivers rejecting nonempty attachments.
2. Add workspace-scoped operator approval to the existing admission
   configuration and enforce it before driver RPCs and at the driver boundary.
3. Render Kubernetes image volumes and retain the admitted identity and target
   through storage, restart, recovery, reconciliation, and primary-image
   updates.
4. Add CLI and Rust SDK inputs, published usage and operator documentation,
   and a focused Kubernetes E2E lane that checks read-only behavior and both
   supported Agent Sandbox API versions.
5. Ship the local walkthrough separately from the implementation so it can be
   reviewed as an example.

## Risks

- Repository-wide approval lets a publisher of that repository supply new
  digests without another operator edit. Operators can use digest-specific
  rules when that is too broad.
- A digest pins content but does not establish publisher trust. Operators
  still choose which registries and repositories a workspace can attach.
- A capability advertised by the Kubernetes driver does not prove every node
  in a cluster can mount image volumes. A cluster below the supported version
  may fail at Pod creation or image pull, which operators diagnose from Pod
  events.
- Mixed-version gateways can discard new protobuf fields when resolving
  saved templates. The all-gateways upgrade requirement and preflight design
  need to be clear before release.
- A stored admission record adds another representation to compare with the
  rendered workload. Checks must reject mismatches, including a changed
  image reference, target, or read-only flag.

## Alternatives

**Kubernetes `driver_config`.** Extending its existing volume schema is a
smaller Kubernetes-only change, but callers need driver-config permission,
saved templates retain platform-specific JSON, and the gateway cannot apply
the same typed validation before driver selection.

**Combined image or PVC.** Both work today. They make the caller rebuild or
copy immutable content for each development image, or manage storage that the
attachment does not need.

**Approve only exact digests.** This minimizes the content a rule permits but
can create substantial approval work for regularly updated harness images.
An exact repository rule is an explicit operator choice for that case.

## Prior art

- [Kubernetes image volumes](https://kubernetes.io/docs/reference/storage/volume-types/#image)
  provide the read-only mount primitive used by the first driver.
- [RFC 0006](../0006-driver-config-passthrough/README.md) defines the
  driver-config boundary that this workload-level request does not use.
- [#1300](https://github.com/ai-openshell/openshell/pull/1300) mounts an
  image for an OpenShell-owned runtime path and shows how to render a
  Kubernetes image volume without a broad Kubernetes API dependency upgrade.

## Open questions

- How should a caller with `sandbox:write` but no `sandbox:read` preflight a
  saved template that may contain mounts? Fetching every template adds a new
  read requirement; skipping the fetch can silently omit mounts on an older
  gateway. Can a write-authorized query report only the template's mount
  requirement and selected driver's support?
- Should the Kubernetes driver check cluster and node support before
  advertising its capability, or is the documented Kubernetes version
  prerequisite sufficient?
