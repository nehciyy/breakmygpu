# breakmygpu

Break GPUs on purpose: a Kubernetes GPU failure lab built with Ansible and Terraform. No GPU needed.

**Status:** work in progress.

- [x] Prepare Ubuntu nodes and install containerd with Ansible
- [ ] Build the Kubernetes cluster with kubeadm
- [ ] Add simulated GPUs
- [ ] Deploy monitoring and an LLM with Terraform
- [ ] Break a GPU, alert on it and drain the node
