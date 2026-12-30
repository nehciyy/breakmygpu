# breakmygpu

**A Kubernetes GPU cluster you can break on purpose. No GPU needed.**

GPUs fail, and the first time you handle it shouldn't be in production. breakmygpu is a small cluster that runs on a laptop, simulates NVIDIA GPU failures, and lets you practise what comes next: spot the fault, raise an alert, and take the node out of service.

> **Status: work in progress.** The control plane builds and runs today. See the [roadmap](#roadmap) for the rest.

## How it will work

```mermaid
flowchart LR
    A[Break a GPU] --> B[Metrics change]
    B --> C[Alert fires]
    C --> D[Node is cordoned and drained]
    D --> E[Workloads move or wait for a healthy GPU]
```

## Architecture

```mermaid
flowchart TB
    subgraph IaC[Infrastructure as code]
        AN[Ansible]
        TF[Terraform]
    end
    subgraph K8S[Kubernetes cluster built with kubeadm]
        CP[cp1: control plane]
        GPU[gpu1: worker with simulated GPUs]
        MON[Prometheus and Grafana]
        GW[agentgateway] --> LLM[Ollama]
    end
    AN -->|builds the nodes and cluster| CP
    AN -->|joins the worker, adds GPUs| GPU
    TF -->|deploys| MON
    TF -->|deploys| GW
    TF -->|deploys| LLM
```

| Layer | Tool | Job |
|---|---|---|
| Nodes | Ansible | Prepare Ubuntu, install containerd and Kubernetes |
| Cluster | kubeadm, Flannel | Kubernetes and pod networking |
| GPUs | [NVIDIA Mokka](https://github.com/NVIDIA/k8s-test-infra) | Simulated GPUs and failures |
| Apps | Terraform | Deploy monitoring, the gateway and the LLM |
| Monitoring | Prometheus, Grafana | GPU metrics, dashboards and alerts |
| Gateway | [agentgateway](https://github.com/agentgateway/agentgateway) | Route LLM requests using the Kubernetes Gateway API |
| LLM | Ollama | Serve a small model on CPU |

## What's real and what's simulated

- **Real:** the Kubernetes cluster, the scheduling, the alerts, the drain, and the LLM (running on CPU)
- **Simulated:** the GPUs and their failures

It's for practising operations, not for measuring GPU performance.

## Quick start

You need an Ubuntu Server 24.04 VM (x86-64) with 2 CPUs, 4 GB of RAM and about 30 GB of disk, plus a user with SSH key login and passwordless sudo.

```bash
sudo apt update && sudo apt install -y ansible git
git clone https://github.com/nehciyy/breakmygpu.git
cd breakmygpu/ansible
```

Set your VM's IP and username in `inventory.ini`, then run:

```bash
ansible all -m ping
ansible-playbook prepare.yml
ansible-playbook containerd.yml
ansible-playbook kubernetes.yml
ansible-playbook control-plane.yml
kubectl get nodes
```

| Playbook | What it does |
|---|---|
| `prepare.yml` | Turns off swap, loads kernel modules, sets network options |
| `containerd.yml` | Installs containerd 2.x with the systemd cgroup driver |
| `kubernetes.yml` | Installs kubeadm, kubelet and kubectl 1.37 and pins their versions |
| `control-plane.yml` | Creates the cluster with kubeadm and installs Flannel |

The playbooks are safe to run again. A second run should report `changed=0`.

Tested on Ubuntu 24.04.5 with Kubernetes 1.37.4 and containerd 2.4.3, on VMware Workstation.

## Roadmap

- [x] Prepare Ubuntu nodes with Ansible
- [x] Install and configure containerd
- [x] Build the Kubernetes cluster with kubeadm
- [ ] Add a worker node with simulated GPUs
- [ ] Deploy Prometheus, Grafana and alerts with Terraform
- [ ] Deploy Ollama and agentgateway with Terraform
- [ ] Break a GPU, alert on it and drain the node automatically
- [ ] Run the same setup on AWS
- [ ] Benchmark vLLM on real GPUs

## License

See [LICENSE](LICENSE).

---

This is a personal project and isn't affiliated with NVIDIA.
