# Alex Benavente

**Senior Cloud Engineer · AWS & Azure · Kubernetes · Terraform**  
[LinkedIn](https://www.linkedin.com/in/alex-benavente/) · [Public repositories](https://github.com/AlexBenavente?tab=repositories)

I build cloud infrastructure and deployment pipelines. Before I worked in cloud engineering, I was a CG artist and production coordinator on *Injustice 2* and supported render farms at Chapman University and Academy of Art University. I’ve been on both sides of a stalled render queue.

I’m especially interested in the infrastructure behind AI tools, game development, and animation.

## Engineering work

- **Cloud platforms** — At Builders FirstSource, I use Terraform to provision multi-region Azure infrastructure, including Azure AI Foundry projects. At Cloudreach, I built infrastructure on AWS, Azure, and GCP.
- **Application delivery** — I write Azure DevOps YAML pipelines for Terraform and application deployments. I support microservices on Azure Kubernetes Service, automate namespace provisioning, enforce access policies with Kyverno, and manage deployments with Argo CD.
- **Network integration** — I led cloud integration for multiple acquisitions, connecting networks during the transition and migrating workloads into a shared hub-and-spoke network with consistent access and backup policies.

## Selected projects

| Repository | What I built |
| --- | --- |
| [AWS logging stack](https://github.com/AlexBenavente/aws-terraform-ansible-elk) | Terraform provisions the AWS resources. Ansible installs and configures Elasticsearch, Logstash, and Kibana. |
| [Jenkins CI/CD pipeline](https://github.com/AlexBenavente/jenkins-ansible-k8s-pipeline) | A Jenkins pipeline that connects Maven builds with Docker packaging and Kubernetes deployment using Ansible. |
| [GitOps with Flux](https://github.com/AlexBenavente/gitops-flux-dive) | GitHub Actions builds and publishes a Python app’s container image. Flux reconciles the Kubernetes deployment with Git. |

## Field notes from my personal AWS lab

### What happens when a render worker disappears?

I stopped an AWS Deadline Cloud worker agent during a 40-frame Blender job. It took about **5 minutes and 12 seconds** for the service to detect the failure and requeue the stranded work. Meanwhile, Blender kept running. Two frames rendered twice.

The retries were harmless in this test because each frame had a fixed output path. That’s the detail I’d check first when reviewing a render pipeline for safe recovery.

### How do you test a GPU alert?

I connected NVIDIA DCGM Exporter to Prometheus and Grafana. To test the idle GPU alert, I held a GPU allocation below 5% utilization for 30 minutes. To test the temperature alert, I temporarily lowered the threshold, then restored it. I verified that both alerts fired.

**AWS certifications earned** · Solutions Architect · Developer · SysOps Administrator · Security
