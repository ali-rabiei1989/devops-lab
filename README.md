# devops-lab

Gateway and namespace isolation lab for `kind-platform-lab`, managed by Argo CD.

| Path | Purpose |
|---|---|
| `gateways/` | Three gateways, their baseline policies and the admission guards |
| `gateway-access/` | One file per service: who may call it through `internal-gw` |
| `ns-isolation/` | The same NetworkPolicy for every namespace in `values.yaml` |
| `test-apps/` | Test apps and routes |
| `argocd/` | AppProject and Applications (applied manually) |

- Allow a caller: add its namespace to `gateway-access/<service>.<namespace>.yaml`.
- Isolate a namespace: add it to `ns-isolation/values.yaml`.
- To stop isolating a namespace, remove it from `values.yaml` and delete its `ns-isolation` NetworkPolicy manually; prune is off.

Not managed here: the Envoy Gateway Helm release and the CoreDNS rewrite for `*.svc.internal`.
