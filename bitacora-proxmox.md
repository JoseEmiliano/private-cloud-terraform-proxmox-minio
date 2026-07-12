# Gestión Cloud - Bitácora de Implementación

## Proyecto

Diseño e implementación de una plataforma de nube privada para Gestión Cloud utilizando Proxmox, Docker y herramientas Open Source.

---

# Objetivo

Construir una infraestructura modular que permita desplegar servicios empresariales para PyMEs, instituciones educativas y organizaciones utilizando:

- Proxmox VE
- Terraform
- Docker
- Portainer
- Traefik
- Nextcloud
- Dolibarr
- n8n
- Grafana
- Prometheus
- Cloudflare

---

# Infraestructura Inicial

## Hardware

| Recurso | Valor |
|----------|----------|
| Equipo | Notebook Lenovo |
| CPU | Intel Core i5 |
| RAM | 12 GB |
| Almacenamiento | SSD 256 GB |

---

# Fase 1 - Instalación y Actualización de Proxmox

## Versión Instalada

```text
Proxmox VE 9.2.4
Kernel 7.0.14-4-pve
```

---

## Problema Detectado

Durante la actualización se detectaron errores:

```text
401 Unauthorized
enterprise.proxmox.com
```

---

## Resolución

Se deshabilitaron los repositorios Enterprise.

### Configuración

```bash
mv /etc/apt/sources.list.d/pve-enterprise.sources \
   /etc/apt/sources.list.d/pve-enterprise.sources.bak
```

```bash
mv /etc/apt/sources.list.d/ceph.sources \
   /etc/apt/sources.list.d/ceph.sources.bak
```

Se utilizaron repositorios:

```text
pve-no-subscription
```

---

## Actualización

```bash
apt update
apt full-upgrade -y
```

Resultado:

```text
Sistema actualizado correctamente
```

---

# Fase 2 - Verificación de Recursos

## Memoria

```bash
free -h
```

Resultado:

```text
RAM Total: 11 GB
Disponible: 10 GB
```

---

## Storage

```bash
pvesm status
```

Resultado:

```text
local
local-lvm
```

Espacio libre suficiente para laboratorio.

---

# Fase 3 - Template Ubuntu

## Template Utilizado

```text
ubuntu-2204-template
VMID 9000
```

Template preparado para:

- Cloud Init
- Terraform
- Clonado rápido

---

# Fase 4 - Creación de Docker Host

## Máquina Virtual

```text
VMID: 100
Nombre: docker-host
```

---

## Configuración

### CPU

```text
2 vCPU
```

### Memoria

```text
6 GB
```

### Almacenamiento

```text
80 GB
```

### Red

```text
Bridge: vmbr0
```

---

# Fase 5 - Cloud Init

## Usuario

```text
ubuntu
```

---

## Configuración de Red

```text
IP: 10.10.10.210
Máscara: /24
Gateway: 10.10.10.1
```

---

## DNS

```text
1.1.1.1
8.8.8.8
```

---

## Dominio

```text
gestioncloud.com.ar
```

---

# Fase 6 - Validación de Conectividad

## Prueba de Internet

```bash
ping google.com -c 4
```

Resultado:

```text
0% packet loss
~4 ms promedio
```

Conectividad validada.

---

# Fase 7 - Docker

## Instalación

```bash
curl -fsSL https://get.docker.com | sh
```

---

## Versión Instalada

```text
Docker Engine Community 29.6.1
```

---

## Validación

```bash
docker run hello-world
```

Resultado:

```text
Hello from Docker!
```

Docker operativo correctamente.

---

# Fase 8 - Portainer

## Creación del volumen

```bash
docker volume create portainer_data
```

---

## Despliegue

```bash
docker run -d \
--name portainer \
--restart=always \
-p 8000:8000 \
-p 9443:9443 \
-v /var/run/docker.sock:/var/run/docker.sock \
-v portainer_data:/data \
portainer/portainer-ce:latest
```

---

## Acceso

```text
https://10.10.10.210:9443
```

---

## Resultado

✅ Portainer operativo

✅ Usuario administrador creado

✅ Docker Environment conectado

---

# Arquitectura Actual

```text
Proxmox
│
└── VM 100
     docker-host
     │
     ├── Ubuntu 22.04 LTS
     ├── Docker Engine
     └── Portainer CE
```

---

# Arquitectura Objetivo

```text
Cloudflare
        │
gestioncloud.com.ar
        │
      Traefik
        │
 ├── Landing Page
 ├── WordPress
 ├── Dolibarr
 ├── Nextcloud
 ├── n8n
 ├── Grafana
 ├── Prometheus
 └── Portainer
```

---

# Roadmap

## Fase 2

- [ ] Traefik
- [ ] Reverse Proxy
- [ ] Cloudflare DNS

## Fase 3

- [ ] Landing Gestión Cloud
- [ ] WordPress
- [ ] SSL

## Fase 4

- [ ] n8n
- [ ] Automatizaciones

## Fase 5

- [ ] Dolibarr
- [ ] ERP

## Fase 6

- [ ] Nextcloud
- [ ] Gestión documental

## Fase 7

- [ ] Grafana
- [ ] Prometheus
- [ ] Dashboards

---

# Lecciones Aprendidas

- Configuración de repositorios Proxmox.
- Gestión de almacenamiento local-lvm.
- Uso de Templates Ubuntu.
- Implementación Cloud Init.
- Configuración de red estática.
- Administración básica de Proxmox.
- Implementación de Docker sobre Ubuntu Server.
- Administración centralizada mediante
