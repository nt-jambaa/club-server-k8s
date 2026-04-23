# Kubernetes core concepts

A short reference for the building blocks we keep coming back to. Expand this
file as we learn more — if a concept needs a deep dive, give it its own file
under `docs/`.

## The four things you need to know first

Kubernetes has a lot of moving parts, but almost everything maps back to four
ideas:

### 1. Cluster

The whole system. A cluster is a group of servers (nodes) working together as
one big computer. When you "deploy to Kubernetes," you are really handing your
workload to the cluster and letting it figure out where to run it.

### 2. Control Plane

The brain of the cluster. It runs on the master node(s) and makes all the
decisions:

- Which node should run which Pod?
- A node just died — where do we reschedule its workloads?
- Someone asked for 5 replicas but only 3 are running — fix it.

You interact with the control plane through the Kubernetes API (usually via
`kubectl`).

### 3. Nodes

The workers. These are the actual machines (virtual or physical) where your
applications run. Each node runs a small agent (`kubelet`) that talks to the
control plane and a container runtime that actually starts your containers.

### 4. Pods

The smallest unit you schedule in Kubernetes. You do **not** run a container
directly — you wrap it in a Pod. A Pod is a thin wrapper around one or more
containers that share networking and storage. Most of the time a Pod has
exactly one container; multiple containers in a Pod is a special case
(sidecars, etc.).

## When to reach for Kubernetes

Kubernetes solves real problems but adds real complexity. It is usually worth
it when at least one of these is true:

- **High traffic or spiky traffic.** Monthly active users in the millions, or
  load that jumps 10x during sales and holidays. K8s makes horizontal scaling
  a config change instead of a project.
- **High availability requirements.** The app cannot tolerate downtime. If a
  node dies, K8s reschedules its Pods onto healthy nodes automatically.
- **Microservices at scale.** Once you have 20–30 services, managing them by
  hand (deploys, restarts, networking, rollouts) stops being realistic.

If none of these apply, a simpler setup (a couple of VMs, a managed PaaS,
Docker Compose) is often the better choice.

## Ways to try Kubernetes

- **[killercoda playgrounds](https://killercoda.com/playgrounds)** — browser-
  based, zero setup. Good for a first `kubectl` session.
- **[kind](https://kind.sigs.k8s.io/)** — "Kubernetes in Docker." Runs a local
  cluster on your laptop inside Docker containers. Good for experiments you
  want to keep around.
- **Physical/VM cluster with Ansible** — the direction we want to explore
  later for a more realistic multi-node setup.

## Further reading

- [Kubernetes official docs](https://kubernetes.io/docs/)
- [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
