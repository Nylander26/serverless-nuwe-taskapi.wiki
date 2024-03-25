# Bienvenida a NUWE Cloud Tasker

Bienvenidos al repositorio del proyecto NUWE Cloud Tasker. Este sistema está diseñado para orquestar la inicializacion y construccion de una arquitectura en AWS usando terraform como herramient de IaC (Infrastructure as Code)

## Objetivos del sistema

El NUWE Cloud Tasker tiene como objetivo la creacion de una TaskAPI con dos endpoints:
- POST /createtask -> El cual creara una task y la almacenara en DynamoDB, la task ira compuesta por 2 parametros (task_name, cron_expression) y un ID unico, ejecutando la lambda createScheduledTask

- GET /listtask -> El cual listara todas las tasks creadas mediante el metodo POST, ejecutando la lambda listScheduledTask 

De manera paralela se ejecutara mediante un EventBridge la creacion de unas tasks unicas cada minuto, dicha tarea se realizara con la lambda llamada executeScheduledTask

---

## Requisitos Previos

Antes de comenzar, necesitarás instalar las siguientes herramientas y servicios.

### Terraform

- [Descargar Terraform](https://www.terraform.io/downloads.html)
- [Guía de instalación de Terraform](https://learn.hashicorp.com/tutorials/terraform/install-cli)

### Docker

- [Instalar Docker](https://docs.docker.com/get-docker/)

### AWS CLI

- [Instalar AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- Para configurar AWS CLI, ejecuta:

```sh
aws configure
```

### LocalStack

- [LocalStack en GitHub](https://github.com/localstack/localstack)
- Para usar Localstack, ejecuta: 

```sh
localstack start
```

---

### Configuración del Proyecto
Sigue estos pasos para configurar tu entorno de desarrollo.

- Clonar el Repositorio
- Clona el repositorio y navega al directorio del proyecto:

```sh
git clone <URL del repositorio>
cd <Directorio del proyecto>
```

### Inicializar Terraform
Inicializa Terraform para preparar tu entorno:

```sh
terraform init
```

### Despliegue con Terraform
Planificación
- Revisa los cambios planificados con:

```sh
terraform plan
```

### Aplicar Cambios
Aplica los cambios para desplegar tu infraestructura:

```sh
terraform apply
```

### Destruir Infraestructura
Para destruir la infraestructura, asegúrate de que comprendes las consecuencias y ejecuta:

```sh
terraform destroy
```

---

### Uso de LocalStack para Simulación Local
Servicios de AWS en LocalStack
Lista de servicios simulados de AWS en LocalStack y cómo se utilizan en el proyecto...

Interacción con LocalStack
Para interactuar con LocalStack a través de la AWS CLI, utiliza el endpoint local:

```sh
aws --endpoint-url=http://localhost:4566 <servicio> <acción>
```