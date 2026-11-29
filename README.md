> [!NOTE]
> **Adapt2Move fork.** This fork focuses on private-IP clusters: control plane and nodes only on the
> Hetzner private network, and an API load balancer without a public interface. It is maintained for
> our own use and is not intended for upstream contribution.
>
> Differences to upstream:
>
> - `HetznerCluster.spec.controlPlaneLoadBalancer.publicInterface` (`enabled` | `disabled`). With
>   `disabled`, CAPH creates the load balancer without public IPs (after the network exists), or
>   disables the public interface of an existing one in place once it is attached to the network. An
>   empty `controlPlaneEndpoint.host` then defaults to the private IP of the load balancer; a set host
>   is never changed. The webhook requires `controlPlaneLoadBalancer.enabled` and
>   `hcloudNetwork.enabled` for `disabled`. Not set behaves like upstream. See
>   [the HetznerCluster reference](docs/caph/03-reference/02-hetzner-cluster.md#control-plane-load-balancer-without-public-interface).
> - The load balancer status contains an empty string instead of `<nil>` for an IP that is not set.
> - Builds use a supported Go release (`go.mod`) and current `golang.org/x` modules even when
>   upstream's release branch still pins older ones. CI keeps upstream's builder image and lets its
>   `go` command fetch the official toolchain (`GOTOOLCHAIN=auto`); Go lint runs with the official
>   golangci-lint action on the fork's changes, and releases generate on the runner.
> - Releases use plain upstream-style tags. Upstream's tags are kept unchanged; our builds take the
>   next patch number on `release-X.Y-a2m` branches (`v1.1.11` = upstream `v1.1.10`, `v1.1.14` =
>   upstream `v1.1.13`, each plus our changes). To follow upstream, rebase `release-X.Y-a2m` onto
>   the new upstream tag. If upstream later releases the same number, that tag is a different build: we never
>   reuse a number and move on to the next free one. Only tags on `release-*-a2m` branches build. `.github/workflows/release-a2m.yaml` pushes the image to `ghcr.io/adapt2move/caph` for
>   linux/amd64 and linux/arm64 and attaches `infrastructure-components.yaml`, `metadata.yaml` and
>   the cluster templates to the GitHub release.
> - Upstream workflows that need syself's registry, secrets or Hetzner test accounts are removed:
>   the e2e workflows, the scheduled jobs (update bot, image scan, cache cleaner), the builder image
>   promotion, the staging image build and upstream's release workflow.
>
> `main` is upstream `main` plus these changes. Upstream:
> https://github.com/syself/cluster-api-provider-hetzner

[![Kubernetes Cluster API Provider Hetzner](https://cdn.syself.com/caph.png)](https://syself.com)

<br>

<div align="center">
<a href="https://syself.com/docs/caph/getting-started/quickstart/prerequisites">Quickstart</a> |
<a href="https://syself.com/docs/caph/getting-started/introduction">Docs</a> |
<a href="https://cluster-api.sigs.k8s.io/">Cluster API Book</a><br><br>
<p>⭐ Consider leaving a star — it motivates us a lot! ⭐</p>
</div>

---

<div align="center">
<a href="https://github.com/syself/cluster-api-provider-hetzner/releases"><img src="https://img.shields.io/github/release/syself/cluster-api-provider-hetzner/all.svg?style=flat-square" alt="GitHub release"></a>
<a href="https://pkg.go.dev/github.com/syself/cluster-api-provider-hetzner?tab=overview"><img src="https://godoc.org/github.com/syself/cluster-api-provider-hetzner?status.svg" alt="GoDoc"></a>
<a href="https://goreportcard.com/report/github.com/syself/cluster-api-provider-hetzner"><img src="https://goreportcard.com/badge/github.com/syself/cluster-api-provider-hetzner" alt="Go Report Card"></a>
<a href="https://bestpractices.coreinfrastructure.org/projects/5682"><img src="https://bestpractices.coreinfrastructure.org/projects/5682/badge" alt="CII Best Practices"></a>
<a href="https://opensource.org/license/apache-2-0/"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License"></a>
<a href="https://quay.io/repository/syself/cluster-api-provider-hetzner?tab=tags"><img src="https://img.shields.io/github/v/tag/syself/cluster-api-provider-hetzner?include_prereleases&label=quay.io" alt="Latest quay.io image tags"></a>
</div>

<br>

## Table of Contents

- [What is CAPH](#-what-is-the-cluster-api-provider-hetzner)
- [Documentation](#-documentation)
- [Getting Started](#-getting-started)
- [Version Compatibility](#%EF%B8%8F-compatibility-with-cluster-api-and-kubernetes-versions)
- [Node Images](#-operating-system-images)
- [Contributing](#-getting-involved-and-contributing)
- [Contact](#-contact)

## 📰 What is the Cluster API Provider Hetzner?

> [!NOTE]
> The Cluster API Provider Hetzner is independently maintained by [Syself](https://syself.com) and the community. It is not an official Hetzner project.
>
> If you have any questions about this project, please start a conversation in the [Discussions](https://github.com/syself/cluster-api-provider-hetzner/discussions) tab or contact us at [contact@syself.com](mailto:contact@syself.com?subject=cluster-api-provider-hetzner).

The Cluster API Provider Hetzner (CAPH) provides a way to declaratively create and manage infrastructure on Hetzner, in a Kubernetes-native way. It extends the Kubernetes API with Custom Resource Definitions (CRDs) allowing you to interact with clusters in the same fashion you interact with workload.

Key benefits include:

- **Self-healing**: CAPH and CAPI controllers react to every change in your infrastructure, identifying and resolving issues without human intervention
- **Declarative**: Specify the desired state of your infrastructure and let the operators do the rest, ensuring repeatability and idempotency
- **Kubernetes native**: Everything is a Kubernetes resource, meaning you can use tools you're already familiar with while working with CAPH

CAPH enables you to have DIY Kubernetes on Hetzner at any scale, with full control over your infrastructure and clusters configuration.

If you want a batteries-included solution instead, you can try [Syself](https://syself.com) free for 14 days.

## 📖 Documentation

Documentation can be found at [caph.syself.com](https://caph.syself.com). You can contribute to it by modifying the contents of the `/docs` directory.

## 🚀 Getting Started

The best way to get started with CAPH is to spin up a cluster. For that you can follow our [**Managing Kubernetes on Hetzner with Cluster API**](https://community.hetzner.com/tutorials/kubernetes-on-hetzner-with-cluster-api) article featured in the Hetzner Community Tutorials.

Additional resources from the documentation:

- [**Cluster API Provider Hetzner 15 Minute Tutorial**](https://syself.com/docs/caph/getting-started/quickstart/prerequisites): Set up a bootstrap cluster using Kind and deploy a Kubernetes cluster on Hetzner.
- [**Develop and test Kubernetes clusters with Tilt**](https://syself.com/docs/caph/developers/development-guide): Start using Tilt for rapid testing of various cluster flavors, like with/without a private network or bare metal.
- [**Develop and test your own node-images**](https://syself.com/docs/caph/topics/node-image): Learn how to use your own machine images for production systems.

In addition to the pure creation and operation of Kubernetes clusters, this provider can also validate and approve certificate signing requests. This increases security as the kubelets of the nodes can be operated with signed certificates, and enables the metrics-server to run securely. [Click here](https://syself.com/docs/caph/topics/advanced/csr-controller) to read more about the CSR controller.

## 🖇️ Compatibility with Cluster API and Kubernetes Versions

[Compatibility Table](./docs/caph/01-getting-started/01-introduction.md#compatibility-with-cluster-api-and-kubernetes-versions)

**NOTE:** As the versioning for this project is tied to the versioning of Cluster API, future modifications to this policy may be made to more closely align with other providers in the Cluster API ecosystem.

## 💿 Operating System Images

Cluster API Provider Hetzner relies on a few prerequisites that must be already installed in the operating system images, such as a container runtime, kubelet, and kubeadm.

Reference images are available in kubernetes-sigs/image-builder.

If it's not possible to pre-install these prerequisites, [custom scripts can be deployed](/docs/caph/02-topics/03-node-image.md) through the kubeadm config.

In case you want a solution with managed node images, [Syself](https://syself.com) might be interesting for you.

## 🤝 Getting Involved and Contributing

We, the maintainers and the community, welcome any contributions to Cluster API Provider Hetzner. Feel free to contact the maintainers for suggestions, contributions and help.

To set up your environment, refer to the [development guide](https://syself.com/docs/caph/developers/development-guide).

For new contributors, check out issues tagged as [`good first issue`][good_first_issue]. These are typically smaller in scope and great for getting familiar with the codebase.

We encourage **all** active community members to act as if they were maintainers, even without "official" write permissions. This is a collaborative effort serving the Kubernetes community.

If you have an active interest and you want to get involved, you have real power! Don't assume that the only people who can get things done around here are the "maintainers".

We would also love to add more "official" maintainers, so show us what you can do!

### ⚖️ Code of Conduct

Participation in the Kubernetes community is governed by the [Kubernetes Code of Conduct](/code-of-conduct.md).

### :shipit: GitHub Issues

#### 🐛 Bugs

If you think you have found a bug, please follow these steps:

- Take some time to give due diligence to the issue tracker. Your issue might be a duplicate.
- Get the logs from the cluster controllers and paste them in your issue.
- Open a [bug report][bug_report].
- Give it a meaningful title to help others who might be searching for your issue in the future.
- For questions, reach out to the Cluster API community on the [Kubernetes Slack channel][slack_info].

#### 🌟 Tracking New Features

We also use the issue tracker to track features. If you have an idea for a feature or think that you can help Cluster API Provider Hetzner become even more awesome, then follow these steps:

- Open a [feature request][feature_request].
- Give it a meaningful title to help others who might be searching for your issue in the future.
- Clearly define the use case with concrete examples, e.g. "I type `this` and Cluster API Provider Hetzner does `that`".
- Some of our larger features will require some design. If you would like to include a technical design for your feature, please include it in the issue.
- Once the new feature is well understood and the design is agreed upon, we can start coding. We would love for you to take part in this process, so we encourage you to take the lead and start coding it yourself. Please open a **WIP** _(work in progress)_ pull request. Happy coding!

## 💬 Contact

For more information about Syself, our platform, or any general information about the Cluster API Provider Hetzner, feel free to reach out to us. Below are some ways to contact our team:

- **Email**: Send us questions at <contact@syself.com>
- **Website**: Visit [our website](https://syself.com) for more information about Syself
- **LinkedIn**: Follow us on [LinkedIn](https://www.linkedin.com/company/syself/) for announcements
- **Newsletter**: Consider subscribing to [our LinkedIn newsletter](https://www.linkedin.com/newsletters/the-syselfer-7223788357485543424/) for regular news about CAPH

[![Kubernetes Cluster API Provider Hetzner](https://cdn.syself.com/caph-alt.png)](https://syself.com/demo)

<!-- References -->

[good_first_issue]: https://github.com/syself/cluster-api-provider-hetzner/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc+label%3A%22good+first+issue%22
[bug_report]: https://github.com/syself/cluster-api-provider-hetzner/issues/new?template=bug_report.md
[feature_request]: https://github.com/syself/cluster-api-provider-hetzner/issues/new?template=feature_request.md
[slack_info]: https://github.com/kubernetes/community/tree/master/communication#slack
