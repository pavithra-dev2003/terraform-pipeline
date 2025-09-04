# Terraform Azure Deployment Pipeline via GitHub Actions
Summary
This repository uses GitHub Actions to run a CI/CD pipeline that automates infrastructure deployment using Terraform.

<u>It sets up Azure resources like Resource Group, Container Registry, Key Vault, Managed Identity, and Access Policies.

Terraform state file is stored securely in an existing Azure Storage Account inside a Blob Container for backend tracking.<u>

Azure credentials (Client ID, Secret, Subscription ID, Tenant ID) are stored securely in GitHub Secrets to authenticate with Azure.

