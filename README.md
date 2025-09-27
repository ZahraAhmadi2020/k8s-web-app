# Kubernetes Web App Deployment

## Process and Decisions
1. **Understood Requirements:**
   - 3 zones, 5 nodes -> Spread pods with PodAntiAffinity for fault tolerance.
   - 5-10s init time -> readinessProbe to wait before sending traffic.
   - 4 pods for peak load -> Start with 4 replicas, use HPA for scaling.
   - CPU high at start, then 0.1; RAM 128Mi -> Set requests/limits accordingly.
   - Daily load cycle -> HPA to scale down at night (min 2 pods).
2. **Research:**
   - Read Kubernetes docs (kubectl explain, affinity, probes, HPA).
   - Learned RollingUpdate for zero-downtime updates.
   - Used soft anti-affinity to avoid crashes if zones are limited.
3. **Decisions:**
   - Chose Deployment (stateless app, no need for StatefulSet).
   - Set minimal requests (0.1 CPU/128Mi) for efficiency.
   - HPA with 70% CPU target to scale before overload.
   - Probes to handle init time and ensure reliability.
4. **Assumptions:**
   - Nodes are labeled with topology.kubernetes.io/zone.
   - App has a simple HTTP health endpoint (used / for nginx).
   - App is stateless (no storage needed).

## How to Use
```bash
kubectl apply -f deployment.yaml
