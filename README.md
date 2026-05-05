# 🚀 Production-Ready Static Website Hosting on Azure (CLI + Front Door + HTTPS)

## 🧭 Real-World Scenario

You just joined Your Techie Hub as a Junior Cloud Engineer.

The business team needs:

- ⚡ Fast global delivery  
- 🔒 HTTPS security  
- 🌍 Custom domain (www.auemeribetech.com.ng)  
- 💰 Low cost (serverless architecture)

👉 Your task: Build a production-grade static website deployment using Azure CLI.

---

## 🎯 Objective

Deploy a fully production-ready architecture using:

- Azure Storage (Static Website Hosting)
- Azure Front Door (CDN + Global Edge)
- Azure DNS (Custom Domain Management)
- HTTPS (Managed SSL Certificate)

---

## 🏗️ Architecture Diagram

![Architecture](docs/architecture.png)
---

## 🧰 Prerequisites

- Azure Account  
- Azure CLI installed  
- Domain name (Qservers, Namecheap, etc.)  
- Static website files (HTML/CSS/JS)

bash az login az upgrade 

---

# 🧱 PHASE 1 — Resource Group

bash az group create --name techiehub-rg --location westus3 

---

# 🧱 PHASE 2 — Storage Account

bash az storage account create \   --name techiehubsite12345 \   --resource-group techiehub-rg \   --location westus3 \   --sku Standard_LRS \   --kind StorageV2 

---

# 🧱 PHASE 3 — Enable Static Website

bash az storage blob service-properties update \   --account-name techiehubsite12345 \   --static-website \   --index-document index.html \   --404-document 404.html 

---

# 🧱 PHASE 4 — Upload Website

bash az storage blob upload-batch \   --account-name techiehubsite12345 \   --destination '$web' \   --source . \   --auth-mode login 

---

# 🔐 RBAC FIX (if upload fails)

bash az ad signed-in-user show --query id -o tsv 

bash az role assignment create \   --assignee <OBJECT_ID> \   --role "Storage Blob Data Contributor" \   --scope /subscriptions/<SUB_ID>/resourceGroups/techiehub-rg/providers/Microsoft.Storage/storageAccounts/techiehubsite12345 

---

# 🧪 Test Website

bash az storage account show \   --name techiehubsite12345 \   --query "primaryEndpoints.web" -o tsv 

---

# 🌍 PHASE 5 — Azure Front Door

bash az afd profile create \   --resource-group techiehub-rg \   --profile-name techiehub-afd \   --sku Standard_AzureFrontDoor 

bash az afd endpoint create \   --resource-group techiehub-rg \   --profile-name techiehub-afd \   --endpoint-name techiehub-endpoint 

---

# 🧱 PHASE 6 — Origin Setup

bash az afd origin-group create \   --resource-group techiehub-rg \   --profile-name techiehub-afd \   --origin-group-name techiehub-origin-group \   --sample-size 4 \   --successful-samples-required 3 

bash az afd origin create \   --resource-group techiehub-rg \   --profile-name techiehub-afd \   --origin-group-name techiehub-origin-group \   --origin-name storage-origin \   --host-name techiehubsite12345.z1.web.core.windows.net \   --origin-host-header techiehubsite12345.z1.web.core.windows.net 

---

# 🧱 PHASE 7 — Routing

bash az afd route create \   --resource-group techiehub-rg \   --profile-name techiehub-afd \   --endpoint-name techiehub-endpoint \   --route-name default-route \   --origin-group techiehub-origin-group \   --supported-protocols Http Https \   --forwarding-protocol MatchRequest \   --link-to-default-domain Enabled 

---

# 🌐 PHASE 8 — Custom Domain

bash az afd custom-domain create \   --resource-group techiehub-rg \   --profile-name techiehub-afd \   --custom-domain-name auemeribetech-domain \   --host-name www.auemeribetech.com.ng \   --certificate-type ManagedCertificate \   --minimum-tls-version TLS12 

---

# 🌐 PHASE 9 — Azure DNS

bash az network dns zone create \   --resource-group techiehub-rg \   --name auemeribetech.com.ng 

bash az network dns zone show \   --resource-group techiehub-rg \   --name auemeribetech.com.ng \   --query nameServers -o tsv 

👉 Update your domain registrar with Azure nameservers.

---

# 🌐 PHASE 10 — DNS Records

### CNAME

bash az network dns record-set cname create \   --resource-group techiehub-rg \   --zone-name auemeribetech.com.ng \   --name www 

bash az network dns record-set cname set-record \   --resource-group techiehub-rg \   --zone-name auemeribetech.com.ng \   --record-set-name www \   --cname techiehub-endpoint-ctgnhpeverechye7.z03.azurefd.net 

---

### TXT (Validation)

bash az network dns record-set txt create \   --resource-group techiehub-rg \   --zone-name auemeribetech.com.ng \   --name _dnsauth.www 

bash az network dns record-set txt add-record \   --resource-group techiehub-rg \   --zone-name auemeribetech.com.ng \   --record-set-name _dnsauth.www \   --value "<validation-token>" 

---

# 🧪 PHASE 11 — Validate

bash az afd custom-domain show \   --resource-group techiehub-rg \   --profile-name techiehub-afd \   --custom-domain-name auemeribetech-domain \   --query validationState 

👉 Must return:

Approved

---

# 🚀 PHASE 12 — Attach Domain

bash az afd route update \   --resource-group techiehub-rg \   --profile-name techiehub-afd \   --endpoint-name techiehub-endpoint \   --route-name default-route \   --custom-domains auemeribetech-domain 

---

# 🔒 HTTPS

✔ Automatically enabled via Managed Certificate

---

# 🎉 FINAL RESULT

👉 https://www.auemeribetech.com.ng

✔ Global CDN  
✔ HTTPS 🔒  
✔ Serverless  
✔ Production-ready  

---

# ❌ Common Issues

### Page not loading
- Wait for DNS propagation  
- Ensure route is attached  

### Domain not working
- Check CNAME  
- Check TXT validation  

---

# 🧹 Cleanup

bash az group delete --name techiehub-rg --yes --no-wait 

---

# 🧠 DevOps Lessons

- Infrastructure should be reproducible  
- DNS is critical  
- CDN improves performance  
- HTTPS is mandatory  
- CLI > manual clicks  

---

# 🏁 Final Thought

> “Real cloud engineering is not about clicking buttons — it's about building systems that can be recreated from scratch.”

---
