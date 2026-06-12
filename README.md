# Innovatech Chile — Infraestructura AWS con Terraform y CI/CD

**Descripción**  
Proyecto semestral DevOps (EP2) que despliega un sistema de gestión de **ventas** y **despachos** contenedorizado, con:

- **Docker** multi-stage y `docker-compose` para desarrollo local.
- **Amazon ECR** como registro de imágenes.
- **3 instancias EC2** en capas (frontend, backend, base de datos) dentro de una **VPC** con subred pública y privada.
- **NAT Gateway** para salida segura de instancias privadas hacia ECR.
- **GitHub Actions** para integración continua (CI) y despliegue continuo (CD).

Repositorio: [MonserratHL/Devops-EV2](https://github.com/MonserratHL/Devops-EV2)

---

## Diagrama de arquitectura

```mermaid
flowchart TB
    U["Usuarios<br/>HTTP :80"] --> F

    subgraph AWS["AWS Cloud - us-east-1"]
        subgraph VPC["Amazon VPC 10.0.0.0/16"]
            subgraph PUB["Subred publica 10.0.1.0/24"]
                F["EC2 Frontend<br/>nginx + React :80<br/>Bastion SSH"]
                NAT["NAT Gateway"]
            end
            subgraph PRIV["Subred privada 10.0.2.0/24"]
                B["EC2 Backend<br/>Spring Boot :8080 / :8081"]
                D["EC2 Database<br/>MySQL 8 :3306"]
            end
            IGW["Internet Gateway"]
        end
        ECR["Amazon ECR<br/>3 repositorios Docker"]
    end

    GHA["GitHub Actions<br/>rama deploy"] -->|SSH ProxyJump| F
    GHA -->|push imagenes| ECR
    ECR -->|docker pull via NAT| B
    ECR -->|docker pull| F
    F -->|proxy API| B
    B -->|MySQL| D
    # DEVOPSLOKISIMOOOOOOOOOOOOOOOOOO

    Proyecto EP3 — Orquestación y CI/CD en AWS

    Descripción
    - Infraestructura y código para desplegar un sistema de ventas y despachos en AWS (ECS/ECR, ALB, EC2 MySQL) y pipeline CI/CD con GitHub Actions.

    Contenido principal
    - `proyecto semestral/` — frontend, backends y Dockerfiles
    - `proyecto semestral/infra/etapa_kubernetes/` — Terraform para VPC, ECS/EKS, ALB, ECR y MySQL
    - `k8s/` — manifiestos Kubernetes (deployments, services, hpa, mysql)
    - `.github/workflows/` — workflows CI/CD

    Requisitos rápidos
    - `git`, `docker` y `terraform` instalados localmente para pruebas.
    - GitHub Actions secrets: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` (permisos para ECR, ECS y Terraform if using workflow apply).

    1) Desarrollo local (Docker Compose)

    ```bash
    cd "proyecto semestral"
    cp .env.example .env
    docker compose up -d --build
    ```

    2) Despliegue infra en AWS (Terraform)

    ```bash
    cd "proyecto semestral/infra/etapa_kubernetes"
    terraform init
    terraform plan -out=plan.tf
    terraform apply "plan.tf"
    ```

    3) Pipeline CI/CD
    - El workflow principal está en `.github/workflows/deploy-ecs.yml`. Cuando se haga push a `main` el workflow crea la infra (Terraform), construye y sube imágenes a ECR y actualiza los servicios ECS.

    Flujo Git sugerido
    - `develop` para integración; `feature/*` para trabajo; `hotfix/*` y `fix/*` para correcciones; `deploy` para despliegues controlados; `main` código estable.

    Notas
    - Verifica el role `LabRole` y permisos en AWS Academy antes de ejecutar `terraform apply` desde Actions.
    - Ajusta `variables.tf` si usas otra región o nombre de proyecto.

    Contacto
    - Equipo DevOps

|--------|-------------|
| `AWS_ACCESS_KEY_ID` | Credencial AWS |
| `AWS_SECRET_ACCESS_KEY` | Credencial AWS |
| `AWS_SESSION_TOKEN` | Token de sesión (requerido en AWS Academy) |
| `EC2_FRONTEND_HOST` | IP **pública** del frontend (`terraform output frontend_public_ip`) |
| `EC2_BACKEND_PRIVATE_IP` | IP privada del backend |
| `EC2_DB_PRIVATE_IP` | IP privada de la instancia database |
| `EC2_SSH_PRIVATE_KEY` | Contenido completo del archivo `.pem` (key pair usado en Terraform) |
| `DB_NAME` | Nombre de la base (ej. `innovatech_db`) |
| `DB_PASSWORD` | Misma contraseña que `db_password` en `terraform apply` |

Tras un **reset del Learner Lab**, actualiza las IPs con `terraform output` y vuelve a pegar el `.pem` si el key pair cambió.

---

## Arquitectura de contenedores (local y EC2)

| Servicio | Imagen | Puerto | Usuario |
|----------|--------|--------|---------|
| Frontend | `innovatech-frontend` | 80 → 8080 (nginx) | no root (UID 101) |
| Backend ventas | `innovatech-backend-ventas` | 8080 | no root |
| Backend despachos | `innovatech-backend-despachos` | 8081 | no root |
| MySQL | `mysql:8` | 3306 | — |

**Red Docker local:** `innovatech-net` (bridge)  
**Volumen:** `innovatech-mysql-data`

---

## Requisitos EP2 cubiertos

- [x] Dockerfiles **multi-stage** con usuario no root  
- [x] `docker-compose.yml` con redes, volúmenes y healthchecks  
- [x] Publicación de imágenes en **Amazon ECR**  
- [x] Pipeline **CI/CD** en GitHub Actions  
- [x] Infraestructura **Terraform** (ECR + VPC + EC2)  
- [x] Solo el **frontend** accesible desde Internet  
- [x] **3 capas** en subredes (presentación, lógica, datos)  

---

## Mejores prácticas incluidas

- **Separación de responsabilidades:** Terraform en dos etapas (ECR vs. cómputo/red).
- **Principio de mínimo privilegio:** Security Groups por capa; backend y BD sin IP pública.
- **Bastion SSH:** el frontend permite despliegue CI/CD hacia instancias privadas.
- **Variables y outputs:** configuración centralizada en `variables.tf` / `outputs.tf`.
- **Imágenes inmutables:** tags en ECR por commit SHA y `latest`.
- **Healthchecks** en MySQL para orden de arranque en Compose.
- **Trazabilidad DevOps:** historial de fallos y correcciones documentado en Actions.

---

## Cómo extender el proyecto

- Añadir **Application Load Balancer** delante del frontend con HTTPS (ACM).
- Migrar MySQL a **Amazon RDS** en subred privada.
- Usar **AWS Secrets Manager** para credenciales en lugar de secrets planos.
- Implementar **Terraform remote state** (S3 + DynamoDB lock).
- Añadir `workflow_dispatch` para despliegues manuales desde GitHub.
- Configurar **CloudWatch** logs y alarmas por instancia.
- Escalar backends con **ECS Fargate** manteniendo la misma VPC.

---

## Solución de problemas

| Síntoma | Causa probable | Acción |
|---------|----------------|--------|
| Página carga pero tablas vacías | APIs con 502 | Revisar logs en EC2 backend; verificar secrets `EC2_DB_PRIVATE_IP` y `DB_PASSWORD` |
| `Permission denied (publickey)` en deploy | PEM o IP incorrectos | Actualizar secrets tras `terraform apply` |
| CI falla con `Public Key Retrieval` | MySQL 8 + driver JDBC | Corregido con `allowPublicKeyRetrieval=true` en `application.properties` |
| Diagrama no se ve en GitHub | SVG con caracteres invalidos | Usar diagrama Mermaid + PNG en README (sin archivos .svg) |
| `terraform destroy` lento | NAT Gateway + EC2 | Normal en Learner Lab; esperar varios minutos |

### Conectar a MySQL en la instancia database

```bash
ssh -i mi-key-duoc.pem -J ec2-user@<IP_PUBLICA_FRONTEND> ec2-user@<IP_PRIVADA_DATABASE>
sudo docker exec -it mysql mysql -u root -p innovatech_db
```

### Verificar APIs desde tu máquina

```bash
curl http://<IP_PUBLICA_FRONTEND>/api/v1/ventas
curl http://<IP_PUBLICA_FRONTEND>/api/v1/despachos
```

---

## Historial del pipeline (trazabilidad)

| Problema | Solución aplicada |
|----------|-------------------|
| Repositorios ECR duplicados | Data sources en etapa 2 |
| Variables ECR no llegaban al EC2 | Password ECR desde Actions + `envs` |
| `permission denied` en Docker | `sudo docker` en scripts de deploy |
| SSH `unable to authenticate` | `ssh-agent` + ProxyJump; secrets actualizados |
| CI 502 / timeout | Reintentos + `allowPublicKeyRetrieval` para MySQL 8 |

Runs: [GitHub Actions](https://github.com/MonserratHL/Devops-EV2/actions)

---

## Equipo y contexto académico

- **Asignatura:** DevOps — Evaluación Parcial 2 (EP2)  
- **Institución:** Duoc UC  
- **Proyecto:** Innovatech Chile — ventas y despachos  

---

## Referencias

- [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [GitHub Actions](https://docs.github.com/en/actions)
- Ejemplo de estructura README IaC: [deployment_azure_netwrok_terraform](https://github.com/jorgee-lab/deployment_azure_netwrok_terraform)
#   D E V O P S L O K I S I M O O O O O O O O O O O O O O O O O O 
 
 