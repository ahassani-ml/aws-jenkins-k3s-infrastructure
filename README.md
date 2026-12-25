# AWS Jenkins + K3s infrastructure

Terraform and Ansible code that builds a small CI/CD environment on AWS: one Jenkins server and a two-node K3s (Kubernetes) cluster. It was made to deploy [my portfolio site](https://github.com/ahassani-ml/portfolio), whose Jenkinsfile runs on this setup.

## What it creates

Terraform (`main.tf`) starts three Debian 12 `t3.micro` instances in `eu-west-3` (Paris), each with 1 GB of swap:

| Instance | Role |
|---|---|
| Jenkins-Server | Jenkins, Docker and `kubectl` |
| K8s-Master | K3s server; also runs the Ansible playbooks |
| K8s-Worker | K3s agent |

It then writes `hosts.ini` from the instance addresses, copies `ansible/` to the master and runs the playbooks there.

| Playbook | What it does |
|---|---|
| `master_setup.yml` | Installs the K3s server |
| `jenkins_setup.yml` | Installs Jenkins, Docker and `kubectl`, and gives Jenkins the cluster's kubeconfig |
| `worker_setup.yml` | Joins the worker to the cluster |
| `reconfigure.yml` | Refreshes addresses and the join token when they change |

## Usage

You need Terraform, AWS credentials, and an EC2 key pair named `cloud-project-key` with its private key saved as `cloud-project-key.pem` in this folder.

```bash
terraform init
terraform plan
terraform apply
```

Jenkins listens on port 8080 of the Jenkins server. The deployed app is served on port 30080 of the worker.

The instances cost money while they run. Remove everything with:

```bash
terraform destroy
```

## Known issues

- Ports 22, 8080, 6443 and 30080 are open to every address. Limit `cidr_blocks` to your own IP before real use.
- `jenkins_setup.yml` and `worker_setup.yml` contain values from one past cluster (the master's private address and a join token). Replace them with those of your own cluster.
- `worker_setup.yml` targets the group `workers`, but the generated inventory calls it `worker`, so the playbook matches no host until the names agree.
