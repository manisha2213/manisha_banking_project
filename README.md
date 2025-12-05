# manisha_banking_project
DAY 1 — Architecture & Ingestion 
Objectives

• Create a Storage Account and required containers
• Enable Event Grid notifications on blob upload events
• Create a Service Bus namespace and queue
• Build and deploy an Azure Function skeleton that responds to Event Grid events

1) Create Storage Account

Azure Portal → Storage Accounts → + Create

Basics Tab:
• Select Subscription
• Select Resource Group
• Storage account name: stazbank<shortid> (all lowercase)

Advanced Tab:
• Enable Data Lake Storage Gen2 (Hierarchical namespace = Enabled)

Networking:
• Allow Public access (development mode; will secure later)

Create Containers

Portal → Storage Account → Containers → + Container
Create the following containers/folders:

• raw/transactions (subfolders will be added inside)
• raw/customers
• raw/atm
• raw/upi

2) Enable Event Grid on Storage Container

Event Grid will detect “Blob Created” events.

Portal → Storage Account → Events → + Event Subscription

• Event Type: Blob Created
• Endpoint Type: Service Bus (or Event Grid Topic if linking later)
• Keep endpoint blank if required until Service Bus is ready

This prepares the storage account to publish blob-upload notifications.

3) Create Service Bus Namespace + Queue/Topic

Portal → Service Bus → + Create

Settings:
• Pricing Tier: Basic
• Choose Resource Group and Region

After creation:
Portal → Service Bus Namespace → Queues → + Queue
Create queue name: ingestion-requests

This queue will receive ingestion jobs from Event Grid or from the Azure Function.

4) Create Azure Function App (Python) — Ingestion Skeleton

Portal → Function App → + Create

Basics:
• Runtime Stack: Python
• Operating System: Windows or Linux
• Hosting: Consumption Plan

After creation:
Portal → Function App → Functions → + Add
• Choose Create from template
• Select Event Grid Trigger
• This will act as the ingestion entry point.

5) Prepare Local Function Project in VS Code

On your system:
• Create a new folder, example: azureproject-function-ingest
• Open the folder in VS Code
• Initialize a Function App project
• Set up required Python packages (requirements.txt)
• Add connection strings inside local.settings.json
– Storage account connection string
– Service Bus connection string

Once configuration is done:

Deploy to Function App

VS Code → Azure Extension → Function App → Right-click → Deploy
Select your Function App in Azure to push the ingestion function.

6) Day-1 Completion Summary

* ADLS Gen2-enabled Storage Account created
*  Raw containers for transactions, customers, ATM, UPI created
* Event Grid configured for blob upload notifications
* Service Bus namespace and ingestion queue created
* Azure Function App created with Event Grid Trigger template
* Local function project initialized in VS Code
  *Application deployed to Azure Function App
