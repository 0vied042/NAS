# nas-ansible

Proyecto Ansible para la configuración automatizada de un NAS doméstico sobre Debian stable.

## Tecnologías

- **SO**: Debian 13 
- **Filesystem**: Btrfs con snapshots vía Snapper
- **Recursos compartidos**: Samba (SMB/CIFS) + NFS v4
- **Seguridad**: SSH  + fail2ban + UFW
- **Monitorización**: Cockpit (opcional)
- **Backup**: rsync vía systemd timer

## Requisitos previos detallados

Para desplegar con éxito esta configuración, es necesario realizar una serie de preparativos tanto en el equipo desde el cual gestionarás el despliegue (**Máquina Administradora**) como en el servidor que se convertirá en tu almacenamiento en red (**Máquina NAS**).

---

### 1. Preparación de la Máquina Administradora (Equipo de Control)

Esta es la máquina (Linux, macOS o WSL bajo Windows) desde donde ejecutarás las playbooks de Ansible para configurar el NAS.

1. **Instalar Ansible y Dependencias**:
   sudo apt update
   sudo apt install -y ansible sshpass whois
2. **Generar la clave SSH dedicada**:
   El proyecto está configurado en `ansible.cfg` para buscar una clave SSH específica en tu equipo. Genera una clave con el formato ED25519 (recomendada por seguridad y rendimiento):
   ssh-keygen -t ed25519 -f ~/.ssh/nas_ansible_ed25519 -C "ansible-admin@nas"
   *No utilices passphrase* si deseas un despliegue totalmente automatizado y sin interrupciones por terminal.

3. **Descargar Colecciones de Ansible**:
   Instala las dependencias y colecciones externas de Ansible Galaxy definidas en `requirements.yml`:
   ansible-galaxy collection install -r requirements.yml

4. **Configurar el sistema de cifrado (Ansible Vault)**:
   Para que Ansible maneje contraseñas y claves de forma segura, primero crea un archivo que contendrá la clave maestra de cifrado del Vault:
   # Genera una contraseña segura y guárdala en el archivo
   echo "tu_contraseña_maestra_aqui" > .vault_password_file
   # Ajusta los permisos para proteger el archivo
   chmod 600 .vault_password_file

---

### 2. Preparación de la Máquina NAS 

Este es el equipo físico o máquina virtual que actuará como servidor NAS. Debe tener Debian instalado antes de continuar.

1. **Instalación de Debian Stable**:
   Para garantizar una instalación limpia y óptima del servidor NAS doméstico, se recomienda usar la imagen **Debian Netinst (instalador de red)**. A continuación se detallan todos los pasos del proceso:
   
   * **A. Preparación del medio**:
     - Descarga la ISO oficial `netinst` de Debian Stable (de 64 bits/amd64) desde el sitio web oficial de Debian.
     - Graba la imagen ISO en una unidad flash USB utilizando herramientas como **Rufus** (seleccionando el modo de escritura DD si hay problemas), **BalenaEtcher** o **Ventoy**.
   
   * **B. Inicio y configuración inicial**:
     - Inserta el USB en el equipo que funcionará como NAS.
     - Enciende el equipo y pulsa la tecla correspondiente para acceder al menú de arranque de la BIOS/UEFI (generalmente `F12`, `F11`, `F8` o `Supr`). Selecciona arrancar desde el pendrive USB.
     - En la pantalla de bienvenida del instalador de Debian, selecciona **Install** y pulsa `Enter`.
     - Selecciona el idioma (español), tu ubicación geográfica y la distribución del teclado correspondientes.
   
   * **C. Red y Nombre de Host**:
     - El instalador intentará configurar la red automáticamente por DHCP a través del puerto Ethernet (se recomienda conectar la máquina por cable directamente al router).
     - Introduce el **Nombre de máquina** (hostname) que desees (por ejemplo, `nas-server` o `nas-temp`).
     - Introduce el **Nombre de dominio** (por ejemplo, `local` o déjalo en blanco si no estás en un dominio local gestionado).
   
   * **D. Cuentas de usuario y contraseñas (¡CRÍTICO!)**:
     - **Contraseña del superusuario (`root`)**: **DEBES configurar una contraseña fuerte para el usuario `root`** y recordarla.
     - **Usuario común**: Introduce el nombre completo y el nombre de usuario de la cuenta estándar temporal (por ejemplo, `admin-temp` o tu nombre de pila) y su contraseña correspondiente. Esta cuenta no será utilizada por Ansible.
   
   * **E. Particionado de discos (¡ATENCIÓN!)**:
     - Elige la opción **Guiado - utilizar todo el disco** si tienes varios discos .
     - Si tienes un unico disco deberas crear una partición para EFI, otra para el SO, otra para el SwaP y lo que quede, libre para el NAS
   
   * **F. Gestor de paquetes y réplicas**:
     - Selecciona el país y elige una réplica de Debian cercana (por ejemplo, `deb.debian.org` o `ftp.es.debian.org` para España).
     - Si no utilizas un proxy de red para salir a internet, deja el campo del proxy en blanco y pulsa continuar.
   
   * **G. Selección de programas (Tasksel) (¡CRÍTICO!)**:
     - En la pantalla de selección de software, usa la barra espaciadora para marcar/desmarcar opciones solo de marcadas esta:
     - **MARCA** la opción **SSH server** (Servidor SSH). Esto instalará `openssh-server` y permitirá las conexiones de red indispensables para Ansible.
     - **MARCA** la opción **Utilidades estándar del sistema** (Standard system utilities).
     - Pulsa continuar para proceder a la instalación.
   * **I. Finalización**:
     - Una vez completada la instalación, el instalador expulsará el USB o te pedirá retirarlo.
     - Confirma la finalización y el sistema se reiniciará automáticamente hacia tu nuevo y limpio servidor Debian.


2. **Habilitar temporalmente el acceso SSH como root con contraseña**:
   Por defecto, Debian restringe el acceso de root por SSH con contraseña. Para permitir el bootstrap inicial, haz lo siguiente en la consola física del NAS:
   - Inicia sesión como `root`.
   - Abre el archivo de configuración de SSH:
     nano /etc/ssh/sshd_config
   - Busca o añade la directiva:
     PermitRootLogin yes
   - Guarda el archivo 
   - Reinicia el servicio de SSH para aplicar el cambio:
     systemctl restart ssh
    Esto es estrictamente temporal. Durante la fase de bootstrap, Ansible creará el usuario seguro `ansible-admin` con claves SSH y, posteriormente, deshabilitará por completo el acceso al usuario `root` por SSH y cualquier autenticación por contraseña.

3. **Identificar la Interfaz de Red y la IP Asignada**:
   - Ejecuta el siguiente comando para ver la interfaz de red y la dirección IP que le ha asignado tu router por DHCP de forma temporal:
     ip a
   - Anota la IP asignada temporalmente (por ejemplo, `192.168.1.79`).
   - Anota el nombre de la interfaz de red principal conectada (por ejemplo, `enp3s0` o `eth0`).

4. **Identificar el Disco Duro de Datos**:
   - Lista los discos disponibles en el sistema:
     lsblk -o NAME,SIZE,TYPE,MODEL
   - Identifica cuál es el disco que utilizarás para almacenar tus datos del NAS (por ejemplo, `/dev/sdb`).
   - **PRECAUCIÓN**: Asegúrate de seleccionar el disco correcto. El rol `storage` formateará por completo este disco utilizando el sistema de archivos Btrfs, borrando todo su contenido.

5. **Configurar los parámetros de hardware en el Administrador**:
   Una vez obtenidos los datos físicos del NAS, edita el archivo [nas-server.yml]en la máquina del administrador para configurar:
   - `nas_network_interface` (el nombre de la interfaz anotada en el paso 3)
   - `nas_data_disk` (el disco anotado en el paso 4)

## Puesta en marcha desde cero

### Fase B — Configurar el Vault

ansible-vault edit vault/secrets.yml

Contenido mínimo para el bootstrap:


vault_root_password: "<contraseña-root-Debian>"
vault_ansible_admin_pubkey: "ssh-ed25519 AAAA..."
vault_users:
  alejandro:
    password_hash: "<hash generado con mkpasswd>"
    samba_password: "<contraseña-samba>"

Para generar el hash de contraseña:
mkpasswd --method=sha-512

### Fase C — Ajustar el inventario

Editar `hosts.yml` con la IP temporal.

### Fase D — Bootstrap (una sola vez)

ansible-playbook playbooks/bootstrap.yml

### Fase E — Actualizar IP estática en inventario

Editar `hosts.yml` con `ansible_host: 192.168.1.50`.

### Fase F — Despliegue completo

# Dry-run primero (recomendado)
ansible-playbook playbooks/site.yml --check --diff

# Aplicar
ansible-playbook playbooks/site.yml

# Eliminar vault_root_password del Vault (ya no necesario)
ansible-vault edit vault/secrets.yml


## Playbooks disponibles

| Playbook              | Descripción                                      |
|-----------------------|--------------------------------------------------|
| `bootstrap.yml`       | Inicialización — ejecutar UNA sola vez como root |
| `site.yml`            | Configuración completa (punto de entrada habitual)|
| `provision.yml`       | Sistema base: common + security + users          |
| `storage.yml`         | Almacenamiento Btrfs + snapper                   |
| `network_services.yml`| Samba + NFS                                     |
| `users.yml`           | Gestión de usuarios                              |
| `security.yml`        | Hardening SSH + fail2ban + UFW                   |
| `monitoring.yml`      | Cockpit (requiere nas_cockpit_enabled: true)     |

## Estructura del proyecto

nas-ansible/
├── ansible.cfg                   # Configuración global
├── requirements.yml              # Colecciones de Galaxy
├── vault/secrets.yml             # Secretos cifrados (Vault)
├── inventory/
│   ├── hosts.yml                 # Definición del NAS
│   ├── group_vars/nas.yml        # Variables funcionales
│   └── host_vars/nas-server.yml  # Variables de hardware
├── playbooks/                    # Playbooks de entrada
└── roles/                        # Roles reutilizables
    ├── common                    # Base del sistema
    ├── storage                   # Btrfs + snapper
    ├── samba                     # Compartición SMB
    ├── nfs                       # Exportaciones NFS
    ├── users                     # Gestión de usuarios
    ├── security                  # Hardening
    ├── cockpit                   # Panel web (opcional)
    └── backup                    # Backup rsync

