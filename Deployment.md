# 5.1 Containerisierung mit Docker

# 5.2 Hosting mit Azure

## Voraussetzungen 

### Azure
* Aktives Azure-Konto (z. B. Azure for Students)
* Azure CLI installiert (az)

### SSH
* SSH-Client lokal installiert (z. B. ssh in PowerShell oder WSL)

### WSL
* WSL installiert und aktiviert
* Ubuntu-Distribution installiert (wsl -d Ubuntu)
* Zugriff auf Windows-Dateien via /mnt/c/... 

### rsync
* rsync auf WSL-Ubuntu installiert 


## Vorgehen

In diesem Abschnitt wird beschrieben, wie das Projekt über eine virtuelle Maschine auf Microsoft Azure gehostet werden kann. 

### 🔹 Schritt 1 – Bei Azure anmelden

`az login`

Anmeldung beim Azure-Konto. Ein Browserfenster öffnet sich zur Authentifizierung. Auswahl einer Subscription.

### 🔹 Schritt 2 – SSH-Key erzeugen

`ssh-keygen -t rsa -b 2048`

Erstellt ein neues Schlüsselpaar mit dem Namen id_rsa_vm. Dieser Key wird später für die Anmeldung bei der VM genutzt.
Die Dateien werden unter ~/.ssh/id_rsa_vm (privat) und ~/.ssh/id_rsa_vm.pub (öffentlich) abgelegt.

### Schritt 3 – Wichtige Variablen in PowerShell setzen

`# Variablen setzen
$RG_NAME = "myDockerVM-rg"
$VM_NAME = "myDockerVM"
$LOCATION = "westeurope"         
$VM_SIZE = "Standard_B1s"
$ADMIN_USER = "azureuser"
$SSH_KEY = Get-Content "$HOME\.ssh\id_rsa.pub"`

Legt die wichtigsten Parameter für das Deployment fest: Ressourcenname, VM-Größe, Region, Benutzername und den öffentlichen SSH-Key.

### Schritt 4 – Ressourcengruppe erstellen

`az group create --name $RG_NAME --location $LOCATION`

Erzeugt eine neue Azure-Ressourcengruppe, in der alle Ressourcen (VM, IP-Adresse, Netzwerk etc.) gesammelt werden.

### Schritt 5 – Virtuelle Maschine erstellen

`$VM_SIZE = "Standard_D2as_v5"

az vm create `
  --resource-group $RG_NAME `
  --name $VM_NAME `
  --image Ubuntu2204 `
  --size $VM_SIZE `
  --admin-username $ADMIN_USER `
  --ssh-key-value (Get-Content "$HOME\.ssh\id_rsa.pub" -Raw).Trim() `
  --output json
`