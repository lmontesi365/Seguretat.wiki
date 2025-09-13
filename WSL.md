# WSL (Windows Subsystem for Linux)

## 🛡️ Instal·lació Ubuntu WSL

**1. Accedir a PowerShell.**

**2. Configurar la versió de WSL per defecte:**
```powershell
wsl --set-default-version 2
```

**3. Actualitzar WSL:**
```powershell
wsl --update
```

**4. Comprovar l'estat de WSL:**
```powershell
wsl --status
```

**5. Llistar les distribucions de Linux que es poden instal·lar:**
```powershell
wsl -l -o
```

**6. Comprovar les distribucions de Linux instal·lades:**
```powershell
wsl -l -v
```

**7. Instal·lar una distribució de Linux:**
```powershell
wsl --install Ubuntu-24.04
```

**8. Desinstal·lar una distribució de Linux:**
```powershell
wsl --unregister Ubuntu-24.04
```

---

## 🛡️ Instal·lació i configuració de WireGuard i SSH a Ubuntu WSL

**1. Instal·lar els paquets:**
```bash
sudo apt update
sudo apt install -y wireguard openssh-server
```

**2. Iniciar i activar el servei SSH:**
```bash
sudo systemctl start ssh
sudo systemctl enable ssh
```

**3. Descarregar el fitxer de configuració VPN de l'IsardVDI:**
```bash
ls /mnt/c/Users/usuario_anfitrion/Downloads/isard-vpn.conf
```

**4. Copiar el fitxer de configuració VPN al WireGuard:**
```bash
sudo cp /mnt/c/Users/usuario_anfitrion/Downloads/isard-vpn.conf /etc/wireguard
```

---

## 🛡️ Accés remot a IsardVDI per VPN i SSH des d'Ubuntu WSL

**1. Iniciar la connexió VPN:**
```bash
sudo wg-quick up isard-vpn
```

**2. Iniciar la connexió SSH:**
```bash
ssh usuario_isard@ip_maquina_isard
```

**3. Finalitzar la connexió SSH:**
```bash
exit
```

**4. Finalitzar la connexió VPN:**
```bash
sudo wg-quick down isard-vpn
```

---

## 🛡️ Importació d'una màquina WSL

**1. Accedir a PowerShell.**

**2. Importar la màquina WSL:**
```powershell
wsl --import Seguretat C:\Users\usuario_anfitrion\Desktop\ C:\Users\usuario_anfitrion\Desktop\Seguretat.tar
```

**3. Accedir a la màquina WSL nova:**
```powershell
wsl -d Seguretat -u alumne
```

**4. Ubicar-se a la carpeta d'inici de l'usuari:**
```bash
cd
```