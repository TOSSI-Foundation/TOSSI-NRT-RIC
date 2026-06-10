<!-- SPDX-FileCopyrightText: 2026 TOSSI Foundation -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

<p align="center">
  <img src="docs/images/tossi_logo.webp" width="96" alt="TOSSI logo">
</p>

<h1 align="center">TOSSI Near-RT RIC</h1>

<p align="center">
  The Near-Real-Time RAN Intelligent Controller of the TOSSI platform, with E2, A1 and O1 interfaces and an xApp runtime.
</p>

<p align="center">
  <a href="https://tossi.org/docs/"><b>Documentation</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/TOSSI-Foundation/TOSSI-SMO">TOSSI SMO</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/TOSSI-Foundation/TOSSI-ANAF">TOSSI ANAF agents</a>
  &nbsp;·&nbsp;
  <a href="ric-plt-ric-dep/docs/installation-ric.rst">Build guide</a>
  &nbsp;·&nbsp;
  <a href="#repository-contents">Repository contents</a>
</p>

## Overview

TOSSI-NRT-RIC is the Near-Real-Time RAN Intelligent Controller (Near-RT RIC) of the TOSSI platform. It provides the control plane through which the **TOSSI NMS** and the SMO steer the RAN within a 10 ms to 1 s control loop: policy enforcement, E2 connectivity to the RAN, and a hosting environment for xApps.

TOSSI Near-RT RIC is based on the Near-RT RIC platform projects of the O-RAN Software Community (O-RAN SC), M release. The TOSSI Foundation maintains this codebase. The original copyright notices and licences of every component are kept.

## Capabilities

| Capability | Value to the platform |
|---|---|
| **E2 interface** | Standards-based connectivity to the RAN nodes (CU and DU), with E2 setup, subscription and control handled by the platform. |
| **A1 interface** | Policies issued from the SMO are received, validated and delivered to the xApps they apply to. |
| **O1 interface** | Configuration, fault and performance management of the RIC itself from the SMO. |
| **xApp lifecycle** | Onboarding, deployment, configuration and removal of xApps through a managed catalogue and application manager. |
| **Subscription and routing** | Dynamic management of E2 subscriptions and message routing between xApps and E2 nodes. |
| **Shared data layer and database** | A low-latency data store shared between platform components and xApps. |
| **Alarm and event management** | Alarms raised by the RIC and its xApps are collected and forwarded to the SMO. |
| **xApp frameworks** | Libraries in Go, Python and C++ for building xApps against the platform. |

## NMS and RIC Integration

The NMS does not operate the RIC's services individually. A **RIC agent** performs the work on behalf of the operator:

- **Deployment.** Installs the Near-RT RIC on a Kubernetes cluster, on the local server or on any server reachable by the TOSSI agents, including a server without Kubernetes. Prerequisites are verified first, the installation is run from a pinned, validated version of this codebase, and a definitive health verdict is returned.
- **xApp management.** Installs and removes xApps on the RIC and creates the A1 policy types they serve, including after a RIC restart.
- **SMO registration.** Publishes each available RIC to the SMO deploy agent, which registers it with the SMO's Policy Management Service so that A1 policies reach the right RIC.
- **Monitoring.** Watches the RIC continuously and reports its state back to the NMS.

Together with the SMO and the O1 agent, this gives the operator one console from which the RIC is deployed, connected to the RAN and the SMO, and kept healthy.

## Build and deployment

The [Near-RT RIC build guide](ric-plt-ric-dep/docs/installation-ric.rst) covers cluster setup, deployment recipes, installation, health checks and removal.

**Prerequisites:** a dedicated Ubuntu 20.04 server with root access. To use an existing Kubernetes cluster with Helm 3, skip the first script below.

> [!WARNING]
> `install_k8s_and_helm.sh` removes any Docker and Kubernetes packages already on the server and resets the existing cluster. Run it only on a fresh server.

Run the following as root, from the root of this repository. It installs with [the TOSSI recipe](ric-plt-ric-dep/RECIPE_EXAMPLE/example_recipe_tossi.yaml):

```bash
cd ric-plt-ric-dep/bin
./install_k8s_and_helm.sh
./install_common_templates_to_helm.sh
./install -f ../RECIPE_EXAMPLE/example_recipe_tossi.yaml
```

Check the deployment:

```bash
kubectl get pods -n ricplt
curl -v http://localhost:32080/appmgr/ric/v1/health/ready
```

To uninstall, run `./uninstall` from the same directory.

The recipe pulls the platform images from the TOSSI Foundation's [Docker Hub](https://hub.docker.com/u/tossifoundation). They are copies of the O-RAN SC images, not builds of this source tree. Optional components added with `-c` still come from their original registries.

For xApps, see the [xApp installation guide](ric-plt-ric-dep/docs/installation-xapps.rst).

## Repository contents

| Group | Directories |
|-------|-------------|
| Core services | `ric-plt-a1` (A1 Mediator), `ric-plt-e2mgr` (E2 Manager), `ric-plt-e2` (E2 Termination), `ric-plt-submgr` (Subscription Manager), `ric-plt-rtmgr` (Routing Manager), `ric-plt-appmgr` (Application Manager) |
| Management interfaces | `ric-plt-o1` (O1 Mediator), `ric-plt-alarm-go` (Alarm Manager), `ric-plt-vespamgr` (VES Manager) |
| Data layer | `ric-plt-dbaas` (Database), `ric-plt-sdl`, `ric-plt-sdlgo`, `ric-plt-sdlpy` (Shared Data Layer) |
| Messaging and xApp frameworks | `ric-plt-lib-rmr` (RMR library), `ric-plt-xapp-frame`, `ric-plt-xapp-frame-py`, `ric-plt-xapp-frame-cpp` |
| Deployment | `ric-plt-ric-dep` (Helm charts and recipes) |

Component-level build and run instructions are provided in each component's own `README` or `docs/` directory. Components are primarily implemented in Go, C++ and Python, packaged as containers and deployed with Helm.

## Contributing

1. Fork the repository and create a feature branch.
2. Implement the change within the relevant component directory.
3. Submit a pull request describing the change and its rationale.

## License

Each component directory keeps its own licence file and the copyright notices of its authors. All components are
licensed under the Apache License, Version 2.0. This README and the files added by the TOSSI Foundation are licensed
under the Apache License, Version 2.0.

## References

| Project | Use in this repository | Licence |
|---|---|---|
| [O-RAN SC ric-plt-a1](https://github.com/o-ran-sc/ric-plt-a1) | `ric-plt-a1`, A1 Mediator | Apache-2.0 |
| [O-RAN SC ric-plt-e2mgr](https://github.com/o-ran-sc/ric-plt-e2mgr) | `ric-plt-e2mgr`, E2 Manager | Apache-2.0 |
| [O-RAN SC ric-plt-e2](https://github.com/o-ran-sc/ric-plt-e2) | `ric-plt-e2`, E2 Termination | Apache-2.0 |
| [O-RAN SC ric-plt-submgr](https://github.com/o-ran-sc/ric-plt-submgr) | `ric-plt-submgr`, Subscription Manager | Apache-2.0 |
| [O-RAN SC ric-plt-rtmgr](https://github.com/o-ran-sc/ric-plt-rtmgr) | `ric-plt-rtmgr`, Routing Manager | Apache-2.0 |
| [O-RAN SC ric-plt-appmgr](https://github.com/o-ran-sc/ric-plt-appmgr) | `ric-plt-appmgr`, xApp Manager | Apache-2.0 |
| [O-RAN SC ric-plt-o1](https://github.com/o-ran-sc/ric-plt-o1) | `ric-plt-o1`, O1 Mediator | Apache-2.0 |
| [O-RAN SC ric-plt-alarm-go](https://github.com/o-ran-sc/ric-plt-alarm-go) | `ric-plt-alarm-go`, Alarm Manager | Apache-2.0 |
| [O-RAN SC ric-plt-vespamgr](https://github.com/o-ran-sc/ric-plt-vespamgr) | `ric-plt-vespamgr`, VES Manager | Apache-2.0 |
| [O-RAN SC ric-plt-dbaas](https://github.com/o-ran-sc/ric-plt-dbaas) | `ric-plt-dbaas`, Database as a service | Apache-2.0 |
| [O-RAN SC ric-plt-sdl](https://github.com/o-ran-sc/ric-plt-sdl) | `ric-plt-sdl`, Shared Data Layer (C++) | Apache-2.0 |
| [O-RAN SC ric-plt-sdlgo](https://github.com/o-ran-sc/ric-plt-sdlgo) | `ric-plt-sdlgo`, Shared Data Layer (Go) | Apache-2.0 |
| [O-RAN SC ric-plt-sdlpy](https://github.com/o-ran-sc/ric-plt-sdlpy) | `ric-plt-sdlpy`, Shared Data Layer (Python) | Apache-2.0 |
| [O-RAN SC ric-plt-lib-rmr](https://github.com/o-ran-sc/ric-plt-lib-rmr) | `ric-plt-lib-rmr`, RIC Message Router library | Apache-2.0 |
| [O-RAN SC ric-plt-xapp-frame](https://github.com/o-ran-sc/ric-plt-xapp-frame) | `ric-plt-xapp-frame`, xApp framework (Go) | Apache-2.0 |
| [O-RAN SC ric-plt-xapp-frame-py](https://github.com/o-ran-sc/ric-plt-xapp-frame-py) | `ric-plt-xapp-frame-py`, xApp framework (Python) | Apache-2.0 |
| [O-RAN SC ric-plt-xapp-frame-cpp](https://github.com/o-ran-sc/ric-plt-xapp-frame-cpp) | `ric-plt-xapp-frame-cpp`, xApp framework (C++) | Apache-2.0 |
| [O-RAN SC ric-plt-ric-dep](https://github.com/o-ran-sc/ric-plt-ric-dep) | `ric-plt-ric-dep`, Helm charts and deployment recipes | Apache-2.0 |
| O-RAN E2 interface specifications (E2AP, E2SM), O-RAN Alliance WG3 | Interface implemented by the components | Specification |
| O-RAN A1 interface specifications (A1AP, A1TD), O-RAN Alliance WG2 | Interface implemented by the components | Specification |
| O-RAN O1 interface specification, O-RAN Alliance WG10 | Interface implemented by the components | Specification |
