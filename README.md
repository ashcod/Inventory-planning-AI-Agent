## Live Demo

[Open the live app](https://inventory-frontend.happyforest-6f22e5e0.southindia.azurecontainerapps.io)

# Inventory Management Agent 

## Overview

Inventory Management Agent is an AI powered assistant that helps users interact with inventory data using natural language. It combines a Gradio web interface, a Python backend, LangChain based tool orchestration, and a SQLite inventory database to answer operational questions such as stock availability, reorder needs, and item level inventory summaries.

The application is designed to be practical, secure, and deployable. It includes input guardrails to reduce misuse, a caching layer to avoid repeated model calls, and a cloud deployment pattern using Azure Container Apps, Azure Container Registry, and Azure Storage.

This repository can serve two purposes:

1. a working inventory assistant project
2. a learning resource for beginners who want to understand how to deploy a containerized AI application on Azure

---

## What the application does

The assistant accepts questions such as:

- Should I reorder SKU001?
- Show the current stock position for Widget A?
- What is the recommended reorder quantity for SKU003?

Instead of only generating generic text, the agent uses backend tools to read actual inventory data and respond based on the database content.

---

## Core capabilities

### Conversational inventory assistant
The application uses an LLM powered agent to interpret user questions and choose the right backend function.

### Inventory data access
The backend connects to a SQLite inventory database and returns up to date stock related information.

### Tool based reasoning
The agent can call task specific functions such as:

- `get_inventory_data` to fetch inventory details for a single product
- `get_all_inventory` to summarize all inventory items
- `calculate_reorder_quantity` to estimate whether and how much to reorder

### Email alert utility
The application also includes support for sending email alerts from the user interface.

---

## Security and performance

### Input guardrails
A custom guardrail layer is used before the request reaches the model. This helps reduce unsafe or irrelevant requests.

Examples of what it protects against:

- prompt injection attempts
- role change requests
- attempts to reveal internal system instructions
- suspicious or excessively long inputs

### Response caching
A custom cache reduces repeat calls for the same questions.

Benefits:

- faster responses for repeated queries
- lower model usage cost
- temporary caching with expiration to keep answers reasonably fresh
- cache visibility in the UI through hit and miss statistics

---

## User interface and observability

### Gradio UI
The frontend is built with Gradio to provide a simple browser based experience.

### Example prompts
The UI includes example prompts to help new users get started quickly.

### Tracing and debugging
Observability support is included so agent execution can be inspected more easily during development and debugging.

---

## High level architecture

The application follows a tool augmented agent pattern.

1. A user enters a question in the Gradio UI.
2. The input is checked by the guardrail layer.
3. If valid, the cache is checked for a recent answer.
4. If there is no cache hit, the request is sent to the agent.
5. The agent chooses the right tool.
6. The selected tool reads from the SQLite inventory database.
7. The model formats the returned result into a natural language answer.
8. The answer is cached and shown in the UI.

---

## Tech stack

- Python
- LangChain
- Gradio
- SQLite
- Docker
- Azure Container Registry
- Azure Container Apps
- Azure Storage Account and Azure File Share

---

## Repository structure

The exact structure may vary slightly, but the deployment flow assumes a layout similar to this:

```text
backend/
  Dockerfile
  ...backend source...
frontend/
  Dockerfile
  ...frontend source...
db/
  schema.sql
  inventory.db
```

---

## Azure deployment overview

This project was deployed to Azure using the following services:

### 1. Azure Resource Group
A resource group is the logical container that holds all resources related to one deployment.

### 2. Azure Container Registry
This stores Docker images for the backend and frontend.

### 3. Azure Storage Account and File Share
This is used to persist the database volume across container restarts.

### 4. Azure Container Apps Environment
This acts as the hosting environment for the containerized services.

### 5. Azure Container Apps
Two container apps are deployed:

- `inventory-backend` for the API and agent logic
- `inventory-frontend` for the public UI

---

## Deployment plan

The deployment was executed in the following order.

### Phase 1: Prepare Azure session
- log in to Azure
- select the correct subscription
- define versioned deployment variables

### Phase 2: Create base infrastructure
- create a resource group
- create a storage account
- create an Azure file share
- create a Container Apps environment

### Phase 3: Build and publish application images
- create or identify the Azure Container Registry
- build backend and frontend Docker images
- push both images to ACR

### Phase 4: Deploy application services
- deploy backend container app
- mount Azure file share to the backend
- deploy frontend container app
- connect frontend to backend using internal backend URL

### Phase 5: Test and stabilize
- verify frontend and backend revisions
- inspect logs
- fix unhealthy revisions
- scale replicas appropriately

---

## Deployment variables used

Example variable block used during deployment:

```powershell
$VERSION = "v5"
$RG = "inventory-rg-$VERSION"
$ENV = "inventory-env-$VERSION"
$LOCATION = "southindia"
$SHARE = "inventorydb"
$ACR_NAME = "inventoryacr9583"
$ACR = "$ACR_NAME.azurecr.io"
$STORAGE = "inventorysa40894"
$API_KEY = "<your-app-api-key>"
$GROQ_API_KEY = "<your-groq-api-key>"
```

---

## Step by step Azure deployment

## Step 1: Log in and select subscription

```powershell
az login --tenant <tenant-id>
az account set --subscription <subscription-id-or-name>
```

Why this matters:
Azure commands only work against the active subscription. If the wrong subscription is selected, resource creation fails.

---

## Step 2: Create the resource group

```powershell
az group create --name $RG --location $LOCATION
```

Why this matters:
This creates the logical container that keeps all deployment resources grouped together.

---

## Step 3: Create the storage account and file share

```powershell
az storage account create --name $STORAGE --resource-group $RG --location $LOCATION --sku Standard_LRS --min-tls-version TLS1_2
az storage share create --name $SHARE --account-name $STORAGE
$STORAGE_KEY = az storage account keys list --account-name $STORAGE --resource-group $RG --query "[0].value" -o tsv
```

Why this matters:
The backend stores its SQLite database under a mounted path. Without persistent storage, database contents may be lost during container restart or revision replacement.

---

## Step 4: Create Azure Container Registry

```powershell
az provider register -n Microsoft.ContainerRegistry --wait
az acr create --resource-group $RG --name $ACR_NAME --sku Basic --location $LOCATION
az acr update -n $ACR_NAME --admin-enabled true
$ACR_PASSWORD = az acr credential show --name $ACR_NAME --query "passwords[0].value" -o tsv
```

Why this matters:
Container Apps pulls images from ACR, so the registry must exist and expose credentials.

---

## Step 5: Build and push Docker images

```powershell
az acr login --name $ACR_NAME

docker build --platform linux/amd64 -f backend/Dockerfile -t "${ACR}/inventory-backend:${VERSION}" .
docker build --platform linux/amd64 -f frontend/Dockerfile -t "${ACR}/inventory-frontend:${VERSION}" .

docker push "${ACR}/inventory-backend:${VERSION}"
docker push "${ACR}/inventory-frontend:${VERSION}"
```

Why this matters:
Azure Container Apps runs images from the registry, not your local project files.

---

## Step 6: Create the Container Apps environment

```powershell
az provider register -n Microsoft.OperationalInsights --wait
az provider register -n Microsoft.App --wait
az containerapp env create --name $ENV --resource-group $RG --location $LOCATION
```

Why this matters:
The Container Apps environment is the shared hosting layer where both frontend and backend run.

---

## Step 7: Attach Azure file share to the environment

```powershell
az containerapp env storage set --name $ENV --resource-group $RG --storage-name inventorydbstorage --azure-file-account-name $STORAGE --azure-file-account-key $STORAGE_KEY --azure-file-share-name $SHARE --access-mode ReadWrite
```

Why this matters:
This makes the Azure file share available for mounting into the backend container.

---

## Step 8: Deploy the backend container app

```powershell
az containerapp create --name inventory-backend --resource-group $RG --environment $ENV --image "${ACR}/inventory-backend:${VERSION}" --target-port 8000 --ingress internal --registry-server $ACR --registry-username $ACR_NAME --registry-password "$ACR_PASSWORD" --secrets "groq-key=$GROQ_API_KEY" "api-key=$API_KEY" --env-vars "GROQ_API_KEY=secretref:groq-key" "API_KEY=secretref:api-key" "DB_PATH=/app/db/inventory.db" --cpu 1.0 --memory 2Gi
```

Why this matters:
The backend exposes the application logic and connects to the mounted database path.

---

## Step 9: Mount the persistent volume to the backend

```powershell
$SUB_ID = az account show --query id -o tsv

@"
{
  "properties": {
    "template": {
      "volumes": [
        {
          "name": "dbvolume",
          "storageType": "AzureFile",
          "storageName": "inventorydbstorage"
        }
      ],
      "containers": [
        {
          "name": "inventory-backend",
          "image": "$ACR/inventory-backend:$VERSION",
          "env": [
            {"name": "GROQ_API_KEY", "secretRef": "groq-key"},
            {"name": "API_KEY", "secretRef": "api-key"},
            {"name": "DB_PATH", "value": "/app/db/inventory.db"}
          ],
          "resources": {"cpu": 1.0, "memory": "2Gi"},
          "volumeMounts": [
            {"volumeName": "dbvolume", "mountPath": "/app/db"}
          ]
        }
      ]
    }
  }
}
"@ | Set-Content -Path volume_patch.json

az rest --method PATCH --url "https://management.azure.com/subscriptions/$SUB_ID/resourceGroups/$RG/providers/Microsoft.App/containerApps/inventory-backend?api-version=2023-05-01" --headers "Content-Type=application/json" --body "@volume_patch.json"
```

Why this matters:
The backend must mount the file share at `/app/db` so the database path remains consistent.

---

## Step 10: Get backend internal URL

```powershell
$BACKEND_FQDN = az containerapp show -n inventory-backend -g $RG --query "properties.configuration.ingress.fqdn" -o tsv
echo "Backend URL: https://$BACKEND_FQDN"
```

Why this matters:
The backend is intentionally internal. It is meant to be called by the frontend, not directly from the public internet.

---

## Step 11: Deploy the frontend container app

```powershell
az containerapp create --name inventory-frontend --resource-group $RG --environment $ENV --image "${ACR}/inventory-frontend:${VERSION}" --target-port 7860 --ingress external --registry-server $ACR --registry-username $ACR_NAME --registry-password "$ACR_PASSWORD" --env-vars "BACKEND_URL=https://$BACKEND_FQDN" "API_KEY=$API_KEY" "PORT=7860" --min-replicas 1
```

Why this matters:
The frontend is the browser facing UI and needs the internal backend URL to send requests.

---

## Step 12: Keep backend warm

```powershell
az containerapp update -n inventory-backend -g $RG --min-replicas 1
```

Why this matters:
Keeping at least one replica active avoids cold start delay during testing and live demos.

---

## Step 13: Get the live frontend URL

```powershell
az containerapp show -n inventory-frontend -g $RG --query "properties.configuration.ingress.fqdn" -o tsv
```

Open the returned URL in the browser and test the app.

---

## What did not work and how it was resolved

### Issue 1: Subscription not found
**Error**
`SubscriptionNotFound`

**Reason**
Azure CLI was not fully aligned with the correct subscription context or required providers.

**Resolution**
- logged in again to the right tenant
- set the correct subscription
- registered missing resource providers

---

### Issue 2: Storage account name already taken
**Error**
`StorageAccountAlreadyTaken`

**Reason**
Storage account names must be globally unique across Azure.

**Resolution**
Created a new random storage account name and retried.

---

### Issue 3: Missing provider registration for Container Apps environment
**Error**
`Microsoft.OperationalInsights` not registered

**Reason**
Azure Container Apps environment depends on required resource providers being registered first.

**Resolution**
Registered:

```powershell
az provider register -n Microsoft.OperationalInsights --wait
az provider register -n Microsoft.App --wait
```

---

### Issue 4: Docker not installed locally
**Error**
`docker is not recognized`

**Reason**
Docker CLI was missing on the local machine.

**Resolution**
Installed Docker Desktop locally and verified Docker CLI availability.

---

### Issue 5: ACR Tasks not allowed
**Error**
`TasksOperationsNotAllowed`

**Reason**
The active subscription did not allow ACR Tasks based remote builds.

**Resolution**
Switched to local Docker build and push instead of `az acr build`.

---

### Issue 6: Missing Container Registry provider registration
**Error**
`MissingSubscriptionRegistration` for `Microsoft.ContainerRegistry`

**Reason**
The subscription was not registered for ACR resource creation.

**Resolution**
Registered the provider before creating ACR.

---

### Issue 7: ACR admin credentials missing
**Error**
`Run 'az acr update -n <acr-name> --admin-enabled true'`

**Reason**
Registry admin credentials were disabled, so Container Apps could not pull images with username and password.

**Resolution**
Enabled admin user and retrieved the password.

---

### Issue 8: Secret values invalid during backend deployment
**Error**
`ContainerAppSecretInvalid`

**Reason**
`API_KEY` or `GROQ_API_KEY` variables were empty in the current shell session.

**Resolution**
Set the variables again and reran the deployment command.

---

### Issue 9: Frontend showed connection lost
**Reason**
The latest backend revision became unhealthy and traffic was still effectively pointed to the failed state.

**Resolution**
- inspected revisions
- changed revision mode where needed
- rolled back to the healthy backend revision
- rechecked logs and live status

---

## Commands used for troubleshooting

### Check running status

```powershell
az containerapp show -n inventory-frontend -g $RG --query "properties.runningStatus" -o tsv
az containerapp show -n inventory-backend -g $RG --query "properties.runningStatus" -o tsv
```

### View logs

```powershell
az containerapp logs show -n inventory-frontend -g $RG --follow
az containerapp logs show -n inventory-backend -g $RG --follow
az containerapp logs show -n inventory-frontend -g $RG --type system --tail 100
az containerapp logs show -n inventory-backend -g $RG --type system --tail 100
```

### Check revisions

```powershell
az containerapp revision list -n inventory-frontend -g $RG -o table
az containerapp revision list -n inventory-backend -g $RG -o table
```

### Scale replicas

Keep warm:

```powershell
az containerapp update -n inventory-backend -g $RG --min-replicas 1
az containerapp update -n inventory-frontend -g $RG --min-replicas 1
```

Save cost:

```powershell
az containerapp update -n inventory-backend -g $RG --min-replicas 0
az containerapp update -n inventory-frontend -g $RG --min-replicas 0
```

---

## Cost saving guidance

If the app is for occasional testing or demos, set both apps to zero minimum replicas:

```powershell
az containerapp update -n inventory-backend -g $RG --min-replicas 0
az containerapp update -n inventory-frontend -g $RG --min-replicas 0
```

If you want a faster response and smoother demo experience, keep both at one minimum replica.

---

## Redeployment

### Frontend only update

```powershell
docker build --platform linux/amd64 -f frontend/Dockerfile -t "${ACR}/inventory-frontend:${VERSION}" .
docker push "${ACR}/inventory-frontend:${VERSION}"
az containerapp update -n inventory-frontend -g $RG --image "${ACR}/inventory-frontend:${VERSION}"
```

### Backend only update

```powershell
docker build --platform linux/amd64 -f backend/Dockerfile -t "${ACR}/inventory-backend:${VERSION}" .
docker push "${ACR}/inventory-backend:${VERSION}"
az containerapp update -n inventory-backend -g $RG --image "${ACR}/inventory-backend:${VERSION}"
```

### Full cleanup

```powershell
az group delete --name $RG --yes --no-wait
```

---

## Who this README is for

This README is written for:

- developers using this project directly
- beginners who want to understand Azure deployment step by step
- anyone troubleshooting container based AI app deployment on Azure for the first time

---

## Final outcome

At the end of the deployment:

- backend was deployed privately inside Azure Container Apps
- frontend was deployed publicly and opened in the browser
- frontend and backend communicated successfully
- persistent database storage was mounted
- the inventory assistant became live and usable

