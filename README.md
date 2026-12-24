# BankNifty Intelligence Platform — GitOps Repository

This repository manages the Kubernetes deployment configuration for the BankNifty Intelligence Platform.

It uses Helm to package the BANKNIFTY Open Interest (OI) collector deployment and Argo CD to continuously synchronize the desired Kubernetes state from Git with the Amazon EKS cluster.

The purpose of this repository is to separate application deployment configuration from application source code and AWS infrastructure provisioning, while connecting all three through an automated delivery workflow.

## Architecture

The GitOps repository acts as the deployment configuration source for the application running inside Amazon EKS.

The deployment workflow connects three repositories:

- **aws-infra:** Provisions the AWS infrastructure, EKS cluster, EKS Pod Identity and supporting services.
- **application-repository:** Maintains the Python application, Dockerfile and container image build workflow.
- **gitops-repository:** Maintains Helm charts and Kubernetes deployment configuration consumed by Argo CD.

## How GitOps Works

The deployment process connects application build automation with Kubernetes reconciliation.

1. A developer pushes application changes to `application-repository`.
2. GitHub Actions builds the application Docker image.
3. The workflow authenticates to AWS using GitHub OIDC and publishes the image to Amazon ECR.
4. The application workflow updates the image reference in this GitOps repository.
5. Argo CD monitors the GitOps repository for configuration changes.
6. When an update is detected, Argo CD reconciles the Kubernetes resources in the EKS cluster.
7. Kubernetes pulls the updated image from Amazon ECR and deploys the collector using the configuration defined in the Helm chart.

This separates building an application artifact from deploying it. GitHub Actions produces and publishes the image, while Argo CD manages the desired deployment state.

## Helm Chart and Kubernetes Resources

The BANKNIFTY OI collector is packaged as a Helm chart.

Helm provides a reusable deployment definition, while environment-specific values allow the same chart to be configured for a particular deployment environment.

The chart connects the following Kubernetes resources:

### Deployment

Defines the BANKNIFTY OI collector pods, including the container image, replica configuration and application execution settings.

Kubernetes Deployment manages pod creation and replacement, ensuring that the required number of replicas is maintained.

### ServiceAccount

Provides the Kubernetes identity used by the collector pods.

The ServiceAccount is integrated with the EKS Pod Identity association provisioned through the infrastructure repository, allowing the application to access authorized AWS services such as Systems Manager Parameter Store and Secrets Manager.

### Horizontal Pod Autoscaler

The HPA monitors the configured resource metrics and adjusts the Deployment replica count based on demand.

For this demonstration, the collector can scale between 1 and 3 replicas.

Metrics Server must be available in EKS for the HPA to obtain the required resource metrics.

## Why There Is No Service or Ingress

The BANKNIFTY OI collector is a background workload rather than an HTTP application that accepts incoming user requests.

Its primary responsibility is to communicate with the Upstox API, collect option-chain data, process market information and persist results to PostgreSQL RDS.

Because the collector does not expose an application endpoint for external or internal consumers, a Kubernetes Service or Ingress is not required.

The workload initiates outbound connections to its dependencies instead of receiving application traffic.

## Configuration and AWS Integration

The GitOps repository defines the Kubernetes configuration required to run the collector, while AWS infrastructure and application credentials are managed outside the Helm chart.

The integration works as follows:

- **EKS Pod Identity:** Associates the collector ServiceAccount with an IAM role provisioned by the infrastructure repository.
- **SSM Parameter Store:** Provides application configuration and RDS connection information.
- **AWS Secrets Manager:** Manages the dynamically generated RDS database password.
- **Upstox access token:** Is managed manually for security reasons rather than automatically provisioned through Terraform.
- **Amazon RDS PostgreSQL:** Stores the collected option-chain snapshots and processed analysis data.

This keeps infrastructure provisioning, Kubernetes deployment configuration and application execution responsibilities separate.

## Repository Structure

The main deployment configuration is organized around the Helm chart and Argo CD application definition.

- `charts/banknifty-oi-collector/` — Contains the Helm chart for the collector.
- `charts/banknifty-oi-collector/values-dev.yaml` — Contains development environment-specific deployment values.
- Argo CD Application manifest — Defines the GitOps source and target EKS deployment configuration.

