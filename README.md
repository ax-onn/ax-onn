## AXONN Vantis

We build **Vantisso**, a platform for running AI agents in isolation and keeping them
under control, and we advise enterprises moving to agentic AI.

An agent decides on its own what to run and where to connect. That autonomy is the
point, and it is also the risk. Vantisso merges what has until now been split between
isolation sandboxes and agent frameworks, so neither half is left to the developer.

### What Vantisso does

- **Hardware-level isolation per agent** — every agent runs in its own KVM-backed
  Firecracker MicroVM, the same way on a laptop, an on-premises server, or a cloud host.
- **Complete resource reclamation** — disk, network and process are returned when an
  agent finishes, so nothing leaks into the next run.
- **Fast enough to be disposable** — a fresh environment in under a second, about 2 ms
  from the warm pool, and snapshot restore under 200 ms regardless of guest memory size.
- **A native in-VM runtime** — built in-house, with no dependency on third-party agent
  frameworks, and not tied to a single model provider.
- **Credentials never enter the VM** — the host-side MCP gateway holds them and exposes
  only a namespaced, profile-filtered catalog of tools to the agent.
- **Egress under host control** — cloud metadata (169.254.169.254) is blocked by default,
  private networks too in strict mode, from the host where the agent cannot reach it.

### Where to look

| | |
|---|---|
| Product | https://ax-onn.com/product |
| Docs and API reference | https://ax-onn.com/docs |
| Hands-on guides | https://ax-onn.com/docs/user-guides |
| Engineering blog | https://ax-onn.com/blog |
| Downloads | [vantisso-releases](https://github.com/ax-onn/vantisso-releases) |

Vantisso is proprietary software; the source is not published here. The site is written
in Korean, with an English version at [ax-onn.com/en](https://ax-onn.com/en).

한국어 사이트는 [ax-onn.com](https://ax-onn.com) 에서 보실 수 있습니다.

Licensing and evaluation requests: **sales@ax-onn.com**
