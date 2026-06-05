# k3s-bootstrap-config-template

Starter **configuration repo** for [k3s-bootstrap](https://github.com/). The
public code repo (charts, scripts, container images) is reusable; everything
that describes *your* cluster — agents, DNS, egress, VM sizing, mount policy —
lives in a config repo like this one.

## Use it

```bash
# 1. Clone this template next to the code repo and make it your own (private).
git clone <this-template-url> ~/usr/src/k3s-bootstrap-config
cd ~/usr/src/k3s-bootstrap-config
rm -rf .git && git init            # start your own private history
# (then push to a PRIVATE remote)

# 2. Point the code repo at it.
cd ~/usr/src/k3s-bootstrap
cp scripts/config.local.sh.example scripts/config.local.sh
#   set CONFIG_REPO_ROOT=~/usr/src/k3s-bootstrap-config

# 3. Define agents and bootstrap.
./scripts/new-agent.sh agent-alpha --repo=/path/to/project
./scripts/setup.sh
```

## Layout

```
cluster.conf                            VM sizing + mount policy + AGENT_IMAGES (sourced by setup.sh)
agents/*.yaml                           one file per agent env (Helm values)
k3s-manifests/05-coredns-custom.yaml    coredns-custom ConfigMap (forwarders + private zones)
docker/<name>/Dockerfile                agent container image build contexts (built per AGENT_IMAGES)
```

## Notes

- The in-cluster git-server serves this repo's `main` branch; **commit** for
  changes to take effect.
- `cluster.conf` VM settings and the constricted mount set are fixed at VM
  creation. Changing them (or adding an agent repo path under constricted
  mounts) needs `teardown.sh && setup.sh`; the code repo's drift guard enforces it.
- Keep this repo **private** — agent repo paths, egress allowlists, and DNS
  zones are environment-specific.
