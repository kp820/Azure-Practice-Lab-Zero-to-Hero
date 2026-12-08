# Azure VM Nginx Accessibility Troubleshooting Lab

## Objective

Troubleshoot and resolve connectivity issues for an Azure Virtual Machine hosting an Nginx web server.

## Requirements

- Verify the VNet allows internet access.
- Attach the existing Public IP (`nautilus-pip`) to the VM (`nautilus-vm`).
- Ensure the VM is accessible from the internet on port 80.
- Install and configure Nginx.
- Verify that Nginx is running and serving web traffic.

---

## Environment Details

| Resource | Value |
|-----------|---------|
| Resource Group | KML_RG_MAIN-E288D9782D44477B |
| Virtual Machine | nautilus-vm |
| Virtual Network | nautilus-vnet |
| Subnet | nautilus-subnet |
| Public IP | nautilus-pip |
| Network Security Group | nautilus-vmNSG |
| Route Table | nautilus-rtb |
| Region | West US |

---

## Step 1: Verify VM Information

Retrieve VM information:

```bash
az vm list --query "[?name=='nautilus-vm'].{RG:resourceGroup,Name:name}" -o table
```

Expected Output:

```text
RG                            Name
----------------------------  -----------
KML_RG_MAIN-E288D9782D44477B  nautilus-vm
```

---

## Step 2: Verify VNet Configuration

Check the VNet configuration:

```bash
az network vnet show \
  --resource-group KML_RG_MAIN-E288D9782D44477B \
  --name nautilus-vnet
```

Verify:

- VNet exists.
- Subnet is attached.
- NSG is associated.
- Route table is attached.

---

## Step 3: Identify VM NIC

Get the VM Network Interface:

```bash
NIC=$(az vm show \
  -g KML_RG_MAIN-E288D9782D44477B \
  -n nautilus-vm \
  --query "networkProfile.networkInterfaces[0].id" \
  -o tsv | awk -F/ '{print $NF}')

echo $NIC
```

Output:

```text
nautilus-vmVMNic
```

---

## Step 4: Attach Existing Public IP

Verify NIC configuration:

```bash
az network nic ip-config list \
  --nic-name $NIC \
  --resource-group KML_RG_MAIN-E288D9782D44477B \
  -o table
```

Attach the existing Public IP:

```bash
az network nic ip-config update \
  --resource-group KML_RG_MAIN-E288D9782D44477B \
  --nic-name $NIC \
  --name ipconfignautilus-vm \
  --public-ip-address nautilus-pip
```

Verify attachment:

```bash
az network nic show \
  --resource-group KML_RG_MAIN-E288D9782D44477B \
  --name $NIC \
  --query "ipConfigurations[0].publicIPAddress.id" \
  -o tsv
```

---

## Step 5: Verify NSG Rules

Check NSG rules:

```bash
az network nsg rule list \
  --resource-group KML_RG_MAIN-E288D9782D44477B \
  --nsg-name nautilus-vmNSG \
  -o table
```

Expected rules:

```text
default-allow-ssh   Allow TCP 22
allow_http          Allow TCP 80
```

---

## Step 6: Troubleshoot Connectivity

### VM Status

Verify VM is running:

```bash
az vm show -d \
  -g KML_RG_MAIN-E288D9782D44477B \
  -n nautilus-vm \
  -o table
```

Output:

```text
PowerState : VM running
```

---

## Step 7: Identify the Root Cause

Inspect route table:

```bash
az network route-table route list \
  --resource-group KML_RG_MAIN-E288D9782D44477B \
  --route-table-name nautilus-rtb \
  -o table
```

Problematic route:

```text
Address Prefix : 0.0.0.0/0
Route Name     : Block-Internet
Next Hop Type  : None
```

### Impact

The route:

```text
0.0.0.0/0 -> None
```

blackholes all internet traffic, preventing SSH and HTTP access.

---

## Step 8: Remove Blocking Route

Delete the route:

```bash
az network route-table route delete \
  --resource-group KML_RG_MAIN-E288D9782D44477B \
  --route-table-name nautilus-rtb \
  --name Block-Internet
```

Verify:

```bash
az network route-table route list \
  --resource-group KML_RG_MAIN-E288D9782D44477B \
  --route-table-name nautilus-rtb \
  -o table
```

Expected:

```text
No routes found
```

---

## Step 9: Connect to the VM

Retrieve Public IP:

```bash
az network public-ip show \
  -g KML_RG_MAIN-E288D9782D44477B \
  -n nautilus-pip \
  --query ipAddress \
  -o tsv
```

SSH:

```bash
ssh azureuser@<PUBLIC_IP>
```

---

## Step 10: Install Nginx

Update packages:

```bash
sudo apt update
```

Install Nginx:

```bash
sudo apt install nginx -y
```

Enable service:

```bash
sudo systemctl enable nginx
```

Start service:

```bash
sudo systemctl start nginx
```

---

## Step 11: Verify Nginx

Check service status:

```bash
sudo systemctl status nginx
```

Verify port 80:

```bash
sudo ss -tulpn | grep :80
```

Expected:

```text
LISTEN 0 511 *:80
```

---

## Step 12: Validate*Web Access

From the Azure client*

```bash
curl http://<PUBLIC_IP>
*``

Expected response*

```html
Welcome to nginx!
```

A*ternatively, open in a browser:

`*`text
http://<PUBLIC_IP>
```

---
*## Root Cause Analysis

### Proble*

The VM was inaccessible despite:*
- Public IP being available.
- NS* allowing SSH*(22) and HTTP (80).
* VM running normally.

### Root Ca*se

A custom route in the route ta*le denied all internet traffic:

`*`text
0.0.0.0/0 -> None
```

### R*solution

The blocking route was r*moved, restoring connectivity to t*e VM. Nginx was then installed, en*bled, and verified on port 80.

--*

## Final Validation Checklist

-*[x] Public IP attached to VM
- [x]*VM running
- [x] NSG allows SSH (2*)
- [x] NSG allows HTTP (80)
- [x]*Blocking route removed
- [x] SSH a*cess verified
- [x] Nginx installe*
- [x] Nginx enabled
- [x] Nginx r*nning
- [x] HTTP access verified

*# Result

The Azure VM `nautilus-v** is now publicly accessible, and t*e Nginx web server is successfully*serving traffic on port 80.
