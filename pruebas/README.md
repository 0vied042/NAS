# Suite de Pruebas — Automatización NAS

Suite de pruebas Ansible para validar que el despliegue automatizado del NAS
funciona correctamente. Todas las pruebas se ejecutan contra el NAS real sin
modificar la configuración existente.

## Estructura

```
pruebas/
├── README.md                  # Este fichero
├── run_all.yml                # Ejecuta todas las pruebas y genera informe
├── 01_funcionales.yml         # Pruebas de acceso y almacenamiento
├── 02_rendimiento.yml         # Pruebas básicas de rendimiento
├── 03_seguridad.yml           # Pruebas de usuarios, permisos y hardening
├── informe.yml                # Genera informe HTML con resultados
├── resultados/                # Directorio de informes generados (auto-creado)
└── templates/
    └── informe.html.j2        # Plantilla del informe HTML
```

## Ejecución

### Todas las pruebas + informe

```bash
ansible-playbook pruebas/run_all.yml
```

### Pruebas individuales

```bash
# Solo funcionales
ansible-playbook pruebas/01_funcionales.yml

# Solo rendimiento
ansible-playbook pruebas/02_rendimiento.yml

# Solo seguridad
ansible-playbook pruebas/03_seguridad.yml
```

### Solo generar informe (requiere haber ejecutado las pruebas antes)

```bash
ansible-playbook pruebas/run_all.yml
```

## Categorías de pruebas

### 01 — Funcionales (18 tests)

Verifican que todos los servicios y componentes del NAS funcionan:

- Conectividad SSH y sudo
- Hostname y configuración de red
- Montaje Btrfs con subvolúmenes y opciones correctas
- Snapper (snapshots) configurado
- Escritura/lectura en el almacenamiento
- Servicios Samba y NFS activos
- Shares y exports correctamente configurados
- Timers de scrub y backup activos
- Servicios cron y chrony (NTP)

### 02 — Rendimiento (7 tests)

Miden el rendimiento básico del sistema:

- Latencia de red (ping)
- Velocidad de escritura secuencial (dd 256 MB)
- Velocidad de lectura secuencial (dd 256 MB)
- IOPS aleatorios (1000 ficheros de 4 KB)
- Uso de CPU y memoria
- Espacio en disco Btrfs
- Limpieza automática de ficheros de prueba

### 03 — Seguridad (14 tests)

Validan la configuración de seguridad:

- Existencia de usuarios y grupos
- Pertenencia a grupos correcta
- Permisos de directorios de shares
- SSH hardening (root login, password auth, pubkey)
- fail2ban activo con jail sshd
- UFW activo con política correcta
- Puertos del firewall abiertos
- Permisos de claves SSH
- Sudoers de ansible-admin
- Parámetros sysctl de hardening

## Informe de resultados

Tras ejecutar `run_all.yml`, se genera un informe HTML en:

```
pruebas/resultados/informe_YYYYMMDD_HHMMSS.html
```

El informe incluye:
- Resumen con contadores PASS/FAIL por categoría
- Tabla detallada con cada prueba y su resultado
- Métricas de rendimiento
- Fecha y hora de ejecución

## Notas

- Las pruebas **no modifican** la configuración del NAS
- Las pruebas de rendimiento crean ficheros temporales en `/mnt/data/.test_rendimiento/` y los eliminan al terminar
- Se requiere acceso SSH como `ansible-admin` con la clave configurada
- Los playbooks existentes del proyecto **no se modifican**
