# EFT AUY1103 — Infraestructura como código I

Evaluación Final Transversal: ejecución práctica sobre el proyecto Terraform del semestre (caso OmniRetail).

## Estructura

| Archivo / carpeta | Contenido |
|---|---|
| `providers.tf` | provider AWS y versión de Terraform |
| `variables.tf` | variables tipadas y validadas |
| `locals.tf` | funciones internas, perfiles dev/prod y nombres derivados |
| `main.tf` | recursos: EC2, RDS, Security Groups, ELB y S3 |
| `outputs.tf` | salidas del despliegue |
| `modulos/` | módulos del registro público de Terraform |
| `evidencias/` | capturas y registros de cada ejecución |

## Comandos

```bash
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan  -var="ambiente=dev"
terraform apply -var="ambiente=dev"
terraform state list
```
