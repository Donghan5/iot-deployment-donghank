# iot-deployment-donghank

GitOps manifest repository for part 3 of [inception-of-things](https://github.com/Donghan5/inception-of-things).
Argo CD watches `manifests/` and syncs it into the `dev` namespace of a k3d cluster.

`manifests/deployment.yaml` defines the `playground` Deployment (`wil42/playground`, port 8888) and its ClusterIP
Service. Changing the image tag between `v1` and `v2` and pushing demonstrates an automated rollout.
