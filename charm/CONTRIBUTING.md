# Contributing

## Overview

This document explains the processes and practices recommended for contributing enhancements to
this operator.


- Generally, before developing enhancements to this charm, you should consider [opening an issue
  ](https://github.com/canonical/consul-k8s-operator/issues) explaining your use case.
- If you would like to chat with us about your use-cases or proposed implementation, you can reach
  us at [Canonical Matrix public channel](https://matrix.to/#/#charmhub-charmdev:ubuntu.com)
  or [Discourse](https://discourse.charmhub.io/).
- Familiarising yourself with the [Charmed Operator Framework](https://juju.is/docs/sdk) library
  will help you a lot when working on new features or bug fixes.
- All enhancements require review before being merged. Code review typically examines
  - code quality
  - test coverage
  - user experience for Juju administrators of this charm.
- Please help us out in ensuring easy to review branches by rebasing your pull request branch onto
  the `main` branch. This also avoids merge commits and creates a linear Git commit history.

## Developing

You can use the environments created by `tox` for development:

```shell
tox --notest -e unit
source .tox/unit/bin/activate
```

### Testing

```shell
tox -e fmt           # update your code according to linting rules
tox -e lint          # code style
tox -e static        # static checkers
tox -e unit          # unit tests
tox -e integration   # integration tests on Ubuntu 24.04 and 26.04
tox                  # runs 'lint' and 'unit' environments
```

## Build charm

Use Charmcraft 4.x to build the amd64 charms for Ubuntu 24.04 and 26.04.

```shell
charmcraft pack
```

### Deploy

The example uses the Ubuntu 24.04 artifact. For Ubuntu 26.04, use the artifact
whose filename contains `ubuntu@26.04-amd64`.

```bash
# Create a model
juju add-model dev
# Enable DEBUG logging
juju model-config logging-config="<root>=INFO;unit=DEBUG"
# Deploy the charm
juju deploy ./consul-k8s_ubuntu@24.04-amd64.charm --trust \
    --resource consul-image=ghcr.io/canonical/consul:2.1.0-bare_edge
```

## Canonical Contributor Agreement

We welcome contributions to the Consul K8s Operator Charm. Please check out Canonical's [contributor agreement](https://ubuntu.com/legal/contributors) if you're interested in contributing to the solution.