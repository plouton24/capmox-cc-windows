Simple split track for management clusters that still serve:

- `cluster.x-k8s.io/v1beta1`
- `bootstrap.cluster.x-k8s.io/v1beta1`
- `controlplane.cluster.x-k8s.io/v1beta1`
- `infrastructure.cluster.x-k8s.io/v1alpha1`

This directory is intentionally self-contained and repo-local. It uses separate
`clusterclass`, `templates`, `variables`, and `patches` files so the old-API
behavior is easy to review without a monolithic manifest.
