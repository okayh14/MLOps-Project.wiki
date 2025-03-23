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

### 🔹 Schritt 3 – Wichtige Variablen in PowerShell setzen

`# Variablen setzen
$RG_NAME = "myDockerVM-rg"
$VM_NAME = "myDockerVM"
$LOCATION = "westeurope"         
$VM_SIZE = "Standard_B1s"
$ADMIN_USER = "azureuser"
$SSH_KEY = Get-Content "$HOME\.ssh\id_rsa.pub"`

Legt die wichtigsten Parameter für das Deployment fest: Ressourcenname, VM-Größe, Region, Benutzername und den öffentlichen SSH-Key.

### 🔹 Schritt 4 – Ressourcengruppe erstellen

`az group create --name $RG_NAME --location $LOCATION`

Erzeugt eine neue Azure-Ressourcengruppe, in der alle Ressourcen (VM, IP-Adresse, Netzwerk etc.) gesammelt werden.

### 🔹 Schritt 5 – Virtuelle Maschine erstellen

`az vm create 
  --resource-group $RG_NAME `
  --name $VM_NAME `
  --image Ubuntu2204 `
  --size $VM_SIZE `
  --admin-username $ADMIN_USER `
  --ssh-key-value (Get-Content "$HOME\.ssh\id_rsa.pub" -Raw).Trim() `
  --output json
`

Erstellt eine neue VM mit Ubuntu 22.04, bindet den SSH-Key und gibt die Konfiguration als JSON aus. Die Ausgabe enthält u.a. die öffentliche IP-Adresse der VM – sollte notiert werden.

### 🔹 Schritt 6 – Ports für die Anwendung öffnen

`az vm open-port --resource-group $RG_NAME --name $VM_NAME --port 22 --priority 1000
az vm open-port --resource-group $RG_NAME --name $VM_NAME --port 8501 --priority 1010
az vm open-port --resource-group $RG_NAME --name $VM_NAME --port 8001 --priority 1020
az vm open-port --resource-group $RG_NAME --name $VM_NAME --port 8002 --priority 1030
az vm open-port --resource-group $RG_NAME --name $VM_NAME --port 8003 --priority 1040
`

Öffnet Ports für SSH (22), das Frontend (8501) und optional für APIs (8001–8003). Jede Regel benötigt eine eindeutige Priorität.

### 🔹 Schritt 7 – SSH-Verbindung zur VM aufbauen

`ssh -i ~/.ssh/id_rsa_vm azureuser@<VM-IP>
`

Verbindet sich per SSH mit der VM. Ersetze <VM-IP> durch die öffentliche IP, die im vorherigen Schritt notiert wurde.

### 🔹 Schritt 8 – Docker & Docker Compose auf der VM installieren

`sudo apt update
sudo apt install -y docker.io docker-compose
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER
newgrp docker
`

Installiert Docker und Docker Compose, aktiviert den automatischen Start und gibt dem Benutzer die nötigen Rechte.

### 🔹 Schritt 9 – Projektverzeichnis auf der VM vorbereiten

`mkdir -p ~/myapp
exit
`

Erstellt einen Ordner, in den später das Projekt hochgeladen wird. mit dem exit-Befehl wird die SSH-Session beendet.

### 🔹 Schritt 10 – Projekt per rsync auf die VM übertragen 

`wsl -d Ubuntu
rsync -avz --info=progress2 -e "ssh -i ~/.ssh/id_rsa_vm" \
/mnt/c/Users/<DEIN_USERNAME>/Desktop/MLOps-Project/ \
azureuser@<VM-IP>:/home/azureuser/myapp/`

Kopiert das gesamte Projekt inkl. versteckter Dateien (.env, .gitignore, etc.) vom lokalen Rechner auf die VM. Ersetze <DEIN_USERNAME> und <VM-IP> entsprechend.

### 🔹 Schritt 11 – Erneut mit der VM verbinden & ins Projektverzeichnis wechseln

`ssh -i ~/.ssh/id_rsa_vm azureuser@<VM-IP>
cd ~/myapp
`

Erneute Anmeldung auf der VM via SSH und Navigation in den /myapp Ordner.

### Schritt 12 – Docker Compose starten

`docker compose build --no-cache
docker compose up 
`

Start der Docker-Container auf der VM.

### 🔹 Schritt 13 – (Optional) DNS-Namen für deine VM setzen

`az network public-ip update `
  --name myDockerVMPublicIP `
  --resource-group $RG_NAME `
  --dns-name predictmyheart
`

Optional kann der öffentlichen IP-Adresse ein DNS-Namen zugewiesen werden. Danach ist die Anwendung z. B. unter http://predictmyheart.westeurope.cloudapp.azure.com:8501 erreichbar.