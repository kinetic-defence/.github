# KINETIC Defence

An open-source reference architecture for defence in depth. Assume that each layer will fail, and make the next one independent of it.

**Status: first draft.** A prototype is being built and tested, but it cannot demonstrate the architecture yet, so do not rely on it to protect a real environment. The homepage is [kinetic-defence.github.io](https://kinetic-defence.github.io/).

## Status and ambition

- **Now: a prototype.** This reference architecture is being built and tested in a test lab.
- **Next: examples to try.** Once the prototype can demonstrate the architecture, tangible examples that people can try out will be released.
- **Ambition: the missing glue code.** The ambition is also to build all the glue code for integrations between existing open-source projects that are not in place today.

## The seven layers

| Letter | Layer | Question it answers |
| :-- | :-- | :-- |
| **K** | **Kernel:** workload and runtime | Should this run, and behave like this? |
| **I** | **Identity:** workload identity and secrets | Which service is this, provably? |
| **N** | **Network:** network segmentation | May these two talk at all? |
| **E** | **Edge:** edge and access | Should this user or request get in? |
| **T** | **Telemetry:** detection and recovery | What got through, and can we recover? |
| **I** | **Intent:** source of truth and automation | Is the policy right, and still in place? |
| **C** | **Control:** service authorisation | May this service or user do this? |

The letters spell the name. They are not the order in which a request meets the layers.

## Principles

- **Separate decision from enforcement.** Enforcement continues when the management plane is down.
- **Identity, not location.** An address never grants access by itself.
- **Default deny, in and out.** Every allowed flow is listed and has an owner.
- **Independent layers.** One stolen credential must not open two layers.
- **Policy is reviewed code.** It changes through tests and approval.
- **Open source.** A component under another licence needs its own recorded decision.

## Repositories

| Repository | Content |
| :-- | :-- |
| [kinetic-defence-architecture](https://github.com/kinetic-defence/kinetic-defence-architecture) | The architecture: layers, projects, requirements, decision records and model |
| [.github](https://github.com/kinetic-defence/.github) | This profile and the default contribution, security and pull request files |
| [kinetic-defence.github.io](https://github.com/kinetic-defence/kinetic-defence.github.io) | The [homepage](https://kinetic-defence.github.io/) |

## Contributing and security

- Read [CONTRIBUTING.md](https://github.com/kinetic-defence/.github/blob/main/CONTRIBUTING.md) before you open a pull request. Every commit is signed off under the [Developer Certificate of Origin](https://developercertificate.org/).
- Report vulnerabilities [privately](https://github.com/kinetic-defence/.github/security/advisories/new), never in a public issue. See [SECURITY.md](https://github.com/kinetic-defence/.github/blob/main/SECURITY.md).

## Licence

[MIT](https://github.com/kinetic-defence/.github/blob/main/LICENSE), for documents and code.
