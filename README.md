# ✅ README.md — Instalación de **ONLYOFFICE 9.1** en **Kali Linux 2025**

📌 **Introducción**

Este tutorial describe paso a paso cómo instalar la versión más reciente de ONLYOFFICE Desktop Editors (9.1) en Kali Linux 2025, utilizando principalmente el método recomendado: AppImage.

**Incluye**:

- Actualización del sistema

- Instalación de herramientas opcionales

- Descarga y ejecución del AppImage

- Integración con el sistema (acceso desde menú, icono personalizado)
---

## 🛰️ 1. Actualizar el Sistema

Antes de instalar cualquier aplicación, actualiza tu sistema:

```bash
sudo apt update
sudo apt upgrade -y 
```
---
##🧰**2. Instalar Herramientas Opcionales (no relacionadas con OnlyOffice)**

```bash
sudo apt install hcxtools
sudo apt install hcxdumptools
```
---
## 📝 **3. Instalación de ONLYOFFICE 9.1 (Método AppImage — Recomendado)**
La instalación mediante AppImage es la forma más estable de ejecutar ONLYOFFICE en Kali Linux.

### 🔽 **3.1 Descargar el archivo AppImage**
```bash
wget https://github.com/ONLYOFFICE/DesktopEditors/releases/download/v9.1.0/DesktopEditors-x86_64.AppImage
```
### ▶️ **3.3 Ejecutar la aplicación**
```bash
./DesktopEditors-x86_64.AppImage
```
---
## 📂 **4. (Opcional) Instalarlo en /opt para uso permanente**
```bash
sudo mv DesktopEditors-x86_64.AppImage /opt/onlyoffice-desktop.AppImage
sudo ln -s /opt/onlyoffice-desktop.AppImage /usr/local/bin/onlyoffice-desktop
```
**Ahora podrás abrirlo escribiendo:**
```bash
onlyoffice-desktop
```
---
## 🖥️ **5. Crear acceso directo en el menú de Kali**

### 📌 5.1 Crear el archivo .desktop 
 ```bash
cd ~/.local/share/applications/
nano onlyoffice.desktop
```
Copia lo siguiente en el Archivo:
```ini
[Desktop Entry]
Name=ONLYOFFICE Desktop Editors
Exec=/opt/onlyoffice-desktop.AppImage
Type=Application
Icon=/opt/onlyoffice-desktop.AppImage
Categories=Office;Utility;
Terminal=false
```

**Guarda con:**
CTRL + O, ENTER
Salir: CTRL + X
---
## 🎨 6. (Opcional) Agregar icono personalizado
Edita el archivo:
 ```bash
nano ~/.local/share/applications/onlyoffice.desktop
```
Modifica la línea del icono:
 ```ini
Icon=/home/tu_usuario/Imágenes/onlyoffice.png
```
⚠️ Reemplaza **tu_usuario** por tu usuario real de Kali.</br>
La imagen onlyoffice.png la bajas de internet, Elije una bonita. 
### 🔄 6.1 Actualizar el menú de aplicaciones
```bash
update-desktop-database ~/.local/share/applications/
```
🎉 ¡Listo! ONLYOFFICE 9.1 está instalado, configurado y accesible </br> desde el menú de Kali Linux 2025.
