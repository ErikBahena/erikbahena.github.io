# On-prem GPU Kubernetes cluster and CI

Erik Bahena built and operates GitOps for Invintus Media's on-prem Kubernetes (K3s) GPU cluster with eight NVIDIA V100s, and cut a Kubernetes CI policy-check gate from 31 minutes to under 30 seconds without removing any checks.

- Role: Built and operates the cluster's GitOps; built CI for the media engine and its platform
- Dates: July 2026 to present
- Stack: Kubernetes (K3s), Argo CD, Kustomize, Traefik, cert-manager, KEDA, Kueue, NetworkPolicy, NVIDIA V100
- Scale: 8× NVIDIA V100 GPUs
- Status: Cluster in production; the CI work serves systems in pre-launch testing
- Proof: Private employer code

## The problem

Speech recognition, audio description and other AI workloads need GPUs, and work for them arrives unevenly, so GPUs reserved for one job sit idle while other jobs wait. An on-prem cluster also has no cloud provider behind it: certificates, backups, alerting and disaster recovery are the team's job. And as the systems on it grow, their CI checks grow too, until waiting for them slows every change.

## What Erik built

He built and operates GitOps for the on-prem Kubernetes (K3s) GPU cluster, with eight NVIDIA V100s, using Argo CD, Traefik, cert-manager, KEDA scale-to-zero and Kueue job queues, including automated backups, alerting and a disaster-recovery runbook.

[Diagram: Diagram of the GitOps-managed GPU cluster]

Git holds the desired state; Argo CD applies it; GPU workers scale with the job queue.

- **GPU scheduling:** he re-architected GPU scheduling on the cluster into an elastic, queue-driven pool with scale-to-zero, raising estimated processing capacity about 2.5× on the same GPUs.
- **A faster CI gate:** he cut a Kubernetes CI policy-check gate from 31 minutes to under 30 seconds without removing any checks, with parallel rendering, native YAML parsing and content-addressed caching.
- **CI/CD for a GPU media engine:** containerized builds, 30+ end-to-end media gates run in the release image, sharded integration tests and memory-soak gates.
- **Rollouts:** he managed GitOps rollouts on Kubernetes (Argo CD, Kustomize, NetworkPolicy) with digest-pinned images and in-cluster CI gates.

## Results

- A GitOps-managed GPU cluster with automated backups, alerting and a disaster-recovery runbook.
- About 2.5× the estimated processing capacity on the same eight GPUs. This is an estimate of capacity, not measured throughput.
- A CI policy-check gate from 31 minutes to under 30 seconds, with no checks removed.
- 30+ end-to-end media gates run inside the release image of the GPU media engine.

## Hard parts and decisions

### A queue-driven pool

With an elastic, queue-driven pool, jobs wait in Kueue queues and KEDA scales GPU workers with the queue, down to zero when there is no work.

### Faster checks without fewer checks

The gate got faster through how the work is done, not how much of it: parallel rendering, native YAML parsing and content-addressed caching. No check was removed.

### Tests that run inside what ships

The media engine's end-to-end gates run inside the release image itself, so they test the container that ships.

## Related work

- [Live AI captioning and speech recognition](https://erikbahena.github.io/work/live-ai-captioning)
- [Live video transcoding service](https://erikbahena.github.io/work/live-hls-transcoder)

Canonical URL: https://erikbahena.github.io/work/gpu-kubernetes-platform
Last updated: 2026-12-18
