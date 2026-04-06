# capmox-cc-windows

ClusterClass manifests for CAPMOX Windows worker deployments, with two tracks:

- `manifests/cc-calico-windows-vb2`: newer API track
- `manifests/cc-calico-windows-vb1`: old-API track split into clusterclass, templates, variables, and patches

Examples live under `examples/`:

- `examples/cluster-template-calico-win-vb2`: renders the newer API track plus a sample cluster
- `examples/cluster-template-calico-win-vb1`: renders the old-API track plus a sample cluster

Both sample clusters are configured for:

- 1 control plane replica
- 1 default worker replica
- 1 Windows worker replica
- default template ID `101`
- Windows template ID `104`
- shared node IP pool `192.168.1.55-192.168.1.95`

The old-API track is intentionally kept small and repo-local instead of mirroring another
project layout.

Render examples:

```bash
kubectl kustomize /home/plouton/capmox-cc-windows/examples/cluster-template-calico-win-vb2
kubectl kustomize /home/plouton/capmox-cc-windows/examples/cluster-template-calico-win-vb1
```

Apply examples:

```bash
kubectl apply -k /home/plouton/capmox-cc-windows/examples/cluster-template-calico-win-vb2
kubectl apply -k /home/plouton/capmox-cc-windows/examples/cluster-template-calico-win-vb1
```

Adjust before deploying:

- `sourceNode` values
- bridge / NIC names for your default worker and control-plane templates
- `virtualIPNetworkInterface` inside the guest image
- Kubernetes version and SSH keys to match your templates

## Attribution

- This repo assembles and adapts patterns from upstream Cluster API, CAPMOX, kube-vip, and Calico.
- The beta2 control-plane kube-vip patch was refactored from an earlier PKE-style working example shared during development, and then aligned closer to the upstream CAPMOX ClusterClass and kube-vip leader-election pattern.
