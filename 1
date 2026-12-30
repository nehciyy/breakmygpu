# breakmygpu

**A Kubernetes GPU cluster you can break on purpose. No GPU needed.**

GPUs fail, and the first time you handle it shouldn't be in production. breakmygpu is a two-node Kubernetes cluster that runs on a laptop, simulates eight NVIDIA H100 GPUs, and lets you practise what comes next: spot the fault, raise an alert, and take the node out of service.

> **Status: work in progress.** The cluster, the simulated GPUs and the failure injection work today. Monitoring, the LLM and automatic remediation are next. See the [roadmap](#roadmap).

## Contents

- [What it does](#what-it-does)
- [Architecture](#architecture)
- [How the components talk](#how-the-components-talk)
- [What's real and what's simulated](#whats-real-and-whats-simulated)
- [Quick start](#quick-start)
- [Playbooks](#playbooks)
- [Break a GPU](#break-a-gpu)
- [Design decisions](#design-decisions)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)

## What it does

1. **Ansible** turns two blank Ubuntu VMs into a Kubernetes cluster and adds eight simulated H100 GPUs.
2. **Terraform** deploys monitoring, an LLM and its gateway onto the cluster. *(planned)*
3. **You break a GPU** with one command, and the driver reports it as lost.
4. **The platform reacts:** the metrics change, an alert fires, and the node is cordoned and drained. *(planned)*

## Architecture

This is the finished system. The [roadmap](#roadmap) shows which parts are running today.

![System architecture](docs/system-architecture.svg)

| Layer | Tools | Set up by |
|---|---|---|
| Monitoring | Prometheus, Grafana, Alertmanager, DCGM exporter | Terraform |
| Remediation | A webhook service that cordons and drains a node | Terraform |
| LLM serving | [agentgateway](https://github.com/agentgateway/agentgateway), Ollama | Terraform |
| GPUs | [NVIDIA Mokka](https://github.com/NVIDIA/k8s-test-infra), [NVIDIA device plugin](https://github.com/NVIDIA/k8s-device-plugin) | Ansible |
| Cluster | Kubernetes 1.37 with kubeadm, Flannel | Ansible |
| Runtime | containerd 2.x | Ansible |
| Nodes | Ubuntu Server 24.04 on VMware Workstation | By hand |

## How the components talk

Each arrow points from the caller to the component it calls.

![API calls](docs/api-calls.svg)

| Caller | Calls | Protocol | Why |
|---|---|---|---|
| Ansible | Both nodes | SSH, port 22 | Install and configure the nodes |
| kubectl, Terraform | kube-apiserver | HTTPS, port 6443 | Read and change the cluster |
| kube-apiserver | etcd | gRPC, port 2379 | Store the cluster state |
| kubelet | kube-apiserver | HTTPS, port 6443 | Watch for pods, report node status and GPU count |
| kubelet | containerd | CRI over a gRPC socket | Start and stop containers |
| kubelet | NVIDIA device plugin | gRPC socket: `ListAndWatch`, `Allocate` | Learn which GPUs are healthy, hand them to pods |
| Device plugin, DCGM exporter | Mokka | NVML library calls | Ask the driver about the GPUs |
| Prometheus | DCGM exporter | `GET /metrics`, port 9400 | Collect GPU metrics |
| Prometheus | Alertmanager | `POST /api/v2/alerts`, port 9093 | Send alerts |
| Alertmanager | Remediation | `POST` webhook | Trigger the fix |
| Remediation | kube-apiserver | `PATCH` node, `POST` pod eviction | Cordon and drain the node |
| Grafana | Prometheus | `GET /api/v1/query`, port 9090 | Draw dashboards |
| API client | agentgateway, then Ollama | `POST /v1/chat/completions` | Ask the model a question |

Prometheus **pulls** metrics from the exporter, while alerts are **pushed** to Alertmanager and on to the remediation service.

## What's real and what's simulated

| Real | Simulated |
|---|---|
| The Kubernetes cluster and its scheduling | The GPUs |
| `nvidia-smi` and the NVIDIA device plugin | The NVIDIA driver they talk to |
| The alerts, cordon and drain | GPU failures |
| The LLM, running on CPU | |

Mokka replaces the NVIDIA driver library (NVML) with one that describes eight H100s. Tools that ask the driver get realistic answers, but nothing is computed on a GPU. This project is for practising operations, not for measuring GPU performance.

## Quick start

### What you need

Two Ubuntu Server 24.04 VMs (x86-64) on the same network:

| VM | CPU | RAM | Disk |
|---|---|---|---|
| `cp1` | 2 or more | 4 GB | 30 GB |
| `gpu1` | 4 | 6 GB | 40 GB |

Each needs a fixed IP address, a unique hostname, and a user with passwordless sudo. Ansible runs on `cp1`, so its SSH key must be allowed on both VMs.

### Build the cluster

On `cp1`:

```bash
sudo apt update && sudo apt install -y ansible git
git clone https://github.com/nehciyy/breakmygpu.git
cd breakmygpu/ansible
```

Set your IP addresses and username in `inventory.ini`, then run:

```bash
ansible all -m ping
ansible-playbook site.yml
```

### Check it

```bash
kubectl get nodes
kubectl describe node gpu1 | grep nvidia.com/gpu
kubectl exec -n mokka ds/nvml-mock -- nvidia-smi
```

Both nodes should be `Ready`, and `nvidia-smi` should list eight H100s.

## Playbooks

`site.yml` runs these in order. They're safe to run again: a second run should report `changed=0`.

| Playbook | What it does |
|---|---|
| `prepare.yml` | Turns off swap, loads kernel modules, sets network options |
| `containerd.yml` | Installs containerd with the systemd cgroup driver |
| `kubernetes.yml` | Installs kubeadm, kubelet and kubectl, and pins their versions |
| `control-plane.yml` | Creates the cluster and installs Flannel |
| `workers.yml` | Joins the GPU nodes with a short-lived token |
| `gpus.yml` | Installs Helm, Mokka and the NVIDIA device plugin |

## Break a GPU

Make GPU 3 fall off the bus. NVIDIA reports this as **Xid 79**.

```bash
kubectl exec -n mokka ds/nvml-mock -- nvml-mock-ctl fail --gpu 3 --mode fallen_off_bus --xid 79
```

See the damage:

```bash
kubectl exec -n mokka ds/nvml-mock -- nvidia-smi
kubectl describe node gpu1 | grep nvidia.com/gpu
```

`nvidia-smi` shows `GPU is lost` for GPU 3:

```text
|   3  NVIDIA H100 80GB HBM3          On  |   00000000:4B:00.0 Off |                 ERR! |
| N/A  ERR!    P0           ERR!  /  700W | GPU is lost            |    ERR!      Default |
```

Repair it:

```bash
kubectl exec -n mokka ds/nvml-mock -- nvml-mock-ctl reset
kubectl -n kube-system rollout restart ds/nvidia-device-plugin
```

The device plugin has to restart because it doesn't mark a GPU as healthy again by itself.

**Why this needs automation:** when a GPU is lost, Kubernetes stops placing new GPU pods on the node, but it doesn't alert anyone or move the pods already running there. Closing that gap is the point of this project.

## Design decisions

- **Ansible for machines, Terraform for apps.** Ansible suits step-by-step server setup. Terraform suits apps, because it tracks what it deployed and shows a plan before changing anything.
- **kubeadm, not a packaged distribution.** It shows how a cluster is put together, and it's what the CKA exam uses.
- **Monitoring runs on the control plane node.** If it ran on the GPU node, draining that node would remove the tools handling the failure.
- **GPUs are simulated at the driver level.** The real device plugin and `nvidia-smi` run unmodified, so most of the workflow carries over to real hardware.
- **One GPU node.** It fits on a 16 GB laptop. After a drain, GPU pods stay `Pending` until the node is repaired. With a second GPU node, they would move there.

## Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| SSH to the VM times out from Windows | The VMware VMnet8 adapter on Windows is on a different subnet from the VMs. Give it an address in the VMs' subnet |
| `Missing sudo password` | The user needs passwordless sudo, or run the playbook with `-K` |
| Node stays `NotReady` | Flannel isn't running. Check `kubectl get pods -n kube-flannel` |
| Pod stuck on `Pending` | Run `kubectl describe pod <name>` and read the events. `Insufficient nvidia.com/gpu` means there aren't enough free GPUs |
| GPU count is still low after a repair | Restart the device plugin, as shown above |

## Roadmap

- [x] Prepare Ubuntu nodes with Ansible
- [x] Install and configure containerd
- [x] Build the Kubernetes cluster with kubeadm
- [x] Add a worker node with simulated GPUs
- [x] Break and repair a GPU by hand
- [ ] Deploy Prometheus, Grafana and alerts with Terraform
- [ ] Deploy Ollama and agentgateway with Terraform
- [ ] Drain the node automatically when a GPU fails
- [ ] Run the same setup on AWS
- [ ] Benchmark vLLM on real GPUs

## License

See [LICENSE](LICENSE).

---

This is a personal project and isn't affiliated with NVIDIA.
