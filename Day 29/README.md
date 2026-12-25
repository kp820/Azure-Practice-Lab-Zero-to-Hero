# Day 29: Create Azure Container Registry and Push Docker Image

## Objective

The Nautilus DevOps team needs an Azure Container Registry to store Docker images for a containerized application.

In this lab, we will create an Azure Container Registry with the Basic pricing tier, build a Docker image using an existing Dockerfile on the `azure-client` host, and push the image to ACR.

## Lab Requirements

| Configuration | Value |
|---|---|
| ACR Name | `nautilusacr582002208` |
| Azure Region | East US |
| Pricing Tier | Basic |
| Client Host | `azure-client` |
| Dockerfile Path | `/root/pyapp/Dockerfile` |
| Image Repository | `nautilusacr582002208` |
| Image Tag | `latest` |

## Step 1: Retrieve Azure Credentials

Connect to the `azure-client` host and execute:

```bash
showcreds
```

Use the provided credentials to log in to Azure.

```bash
az login
```

Verify the active subscription:

```bash
az account show --output table
```

## Step 2: Identify the Resource Group

List the available resource groups:

```bash
az group list --output table
```

Set the resource group assigned to your lab environment:

```bash
RESOURCE_GROUP="<YOUR_RESOURCE_GROUP>"
```

## Step 3: Create Azure Container Registry

Set the registry name and location:

```bash
ACR_NAME="nautilusacr582002208"
LOCATION="eastus"
```

Create the Azure Container Registry with Basic pricing:

```bash
az acr create \
  --resource-group "$RESOURCE_GROUP" \
  --name "$ACR_NAME" \
  --location "$LOCATION" \
  --sku Basic
```

Verify the ACR configuration:

```bash
az acr show \
  --name "$ACR_NAME" \
  --query "{Name:name,Location:location,SKU:sku.name,LoginServer:loginServer}" \
  --output table
```

## Step 4: Inspect the Dockerfile

Navigate to the application directory:

```bash
cd /root/pyapp
```

List the files:

```bash
ls -la
```

Check the Dockerfile:

```bash
cat Dockerfile
```

## Step 5: Build the Docker Image

Build the Docker image using the existing Dockerfile:

```bash
docker build -t nautilusacr582002208:latest .
```

Verify the locally created image:

```bash
docker images
```

## Step 6: Authenticate with Azure Container Registry

Log in to the newly created ACR:

```bash
az acr login --name nautilusacr582002208
```

This authenticates Docker with the Azure Container Registry.

## Step 7: Tag the Docker Image

Get the ACR login server:

```bash
ACR_LOGIN_SERVER=$(az acr show \
  --name nautilusacr582002208 \
  --query loginServer \
  --output tsv)
```

Tag the image for the registry:

```bash
docker tag nautilusacr582002208:latest \
  "$ACR_LOGIN_SERVER/nautilusacr582002208:latest"
```

## Step 8: Push the Docker Image to ACR

Push the image:

```bash
docker push "$ACR_LOGIN_SERVER/nautilusacr582002208:latest"
```

Wait for the push operation to complete successfully.

## Step 9: Verify the Repository and Image Tag

List repositories in Azure Container Registry:

```bash
az acr repository list \
  --name nautilusacr582002208 \
  --output table
```

Verify the image tag:

```bash
az acr repository show-tags \
  --name nautilusacr582002208 \
  --repository nautilusacr582002208 \
  --output table
```

Expected image:

```text
nautilusacr582002208.azurecr.io/nautilusacr582002208:latest
```

## Final Validation

- [x] Azure Container Registry created with the required name.
- [x] Region configured as East US.
- [x] Basic pricing tier selected.
- [x] Docker image built from the existing Dockerfile.
- [x] Image tagged with `latest`.
- [x] Docker image pushed to Azure Container Registry.
- [x] Repository and image tag verified.

## Architecture Flow

```text
azure-client
     |
     v
/root/pyapp/Dockerfile
     |
     v
Docker Build
     |
     v
Local Docker Image
nautilusacr582002208:latest
     |
     v
Azure ACR Authentication
     |
     v
Azure Container Registry
nautilusacr582002208.azurecr.io
     |
     v
Repository: nautilusacr582002208
Tag: latest
```

## Key Learnings

1. Creating Azure Container Registry using Azure CLI.
2. Understanding ACR Basic pricing tier.
3. Building Docker images from an existing Dockerfile.
4. Authenticating Docker with Azure Container Registry.
5. Tagging and pushing Docker images to a private registry.
6. Verifying repositories and image tags using Azure CLI.

**Lab Status:** Completed documentation. Execute and validate all commands in your lab environment before marking the lab as completed.

---

**Follow TriCloudOps for more AWS, Azure, Multi-Cloud, DevOps and Cloud Security hands-on practice labs.**
