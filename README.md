
# Nube Privada Local con Terraform, Proxmox y MinIO

Este repositorio contiene la Infraestructura como Código (IaC) para el despliegue automatizado de un *datacenter* local basado en Proxmox VE. El objetivo central de esta arquitectura es emular los servicios principales de AWS (EC2 y S3) de forma segura y *on-premise*, preparando el entorno para la migración de cargas de trabajo productivas desde GCP.

## 🚀 Hitos Alcanzados

- [x] **Fase 1: Arquitectura y Base de Código**
  - Definición de la estructura de directorios modular para Terraform (`envs/` y `modules/`).
  - Implementación del escudo de seguridad (`.gitignore`) para proteger secretos y archivos de estado (`.tfstate`).
  - Configuración inicial del *provider* de Proxmox (`telmate/proxmox`) inyectando credenciales mediante variables seguras.

## 🏗️ Próximos Pasos (Roadmap)

- [ ] Ejecución de `terraform init` y prueba de conexión contra la API del hipervisor.
- [ ] Desarrollo del módulo base para aprovisionar Máquinas Virtuales.
- [ ] Despliegue del almacenamiento de objetos S3 local utilizando MinIO.
- [ ] Integración de escaneos estáticos (Shift-Left Security) con Trivy.
- [ ] Preparación de la topología de red para el ecosistema de servicios integrados (GestionCloud).
