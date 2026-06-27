# EVA DevOps — Plataforma de Ventas y Despachos desplegada en AWS EKS

Este repositorio contiene el proyecto desarrollado para la **Evaluación EVA de DevOps**, cuyo propósito es implementar un flujo completo de construcción, publicación, despliegue, monitoreo y automatización de una aplicación contenerizada en AWS.

La solución corresponde a una plataforma compuesta por un **frontend web**, dos **servicios backend independientes** y una **base de datos MySQL**. Todos los componentes se ejecutan en contenedores Docker y son administrados mediante Kubernetes en **Amazon EKS**.

El proyecto integra los siguientes servicios y herramientas:

- Docker y Docker Desktop.
- Kubernetes.
- Amazon EKS.
- Amazon ECR.
- Amazon VPC.
- Amazon EC2.
- Elastic Load Balancing.
- Amazon CloudWatch.
- GitHub.
- GitHub Actions.
- React con Vite.
- Spring Boot.
- MySQL.
- PowerShell y AWS CLI.

---

## 1. Descripción general del proyecto

La aplicación permite gestionar información relacionada con ventas y despachos mediante una arquitectura distribuida.

La solución se divide en cuatro componentes principales:

### Frontend

Aplicación web desarrollada con React y Vite. Su función es proporcionar la interfaz visual para consultar, crear y administrar los datos del sistema.

El frontend se publica mediante Nginx y se expone hacia Internet utilizando un Service de Kubernetes de tipo `LoadBalancer`.

### Backend de ventas

API REST desarrollada con Spring Boot, responsable de gestionar las operaciones relacionadas con ventas.

Puerto utilizado:

```text
8080
```

Ruta principal:

```text
/api/v1/ventas
```

### Backend de despachos

API REST desarrollada con Spring Boot, encargada de administrar los procesos de despacho.

Puerto utilizado:

```text
8081
```

Ruta principal:

```text
/api/v1/despachos
```

### Base de datos

Base de datos MySQL utilizada por ambos servicios backend.

Datos principales de conexión dentro del clúster:

```text
Servicio: mysql-service
Puerto: 3306
Base de datos: eftdb
Usuario de aplicación: eftuser
```

Las credenciales se almacenan mediante un Secret de Kubernetes y no deben publicarse en GitHub.

---

## 2. Objetivo del proyecto

El objetivo principal es implementar un proceso DevOps completo que permita:

1. Contenerizar cada componente de la aplicación.
2. Construir imágenes Docker reproducibles.
3. Publicar las imágenes en Amazon ECR.
4. Desplegar los componentes en Amazon EKS.
5. Exponer el frontend mediante un Load Balancer.
6. Configurar escalamiento automático con HPA.
7. Validar tolerancia a fallas y recuperación automática.
8. Centralizar métricas y registros.
9. Automatizar el proceso mediante GitHub Actions.
10. Mantener un flujo CI/CD desde GitHub hacia AWS.

Flujo general:

```text
Desarrollador
    ↓
GitHub
    ↓
GitHub Actions
    ↓
Docker Build
    ↓
Amazon ECR
    ↓
Amazon EKS
    ↓
Load Balancer
    ↓
Usuario final
```

---

## 3. Arquitectura de la solución

La infraestructura fue desplegada en la región:

```text
us-east-1
```

Clúster EKS:

```text
EXA-EKS
```

Namespace de Kubernetes:

```text
eft
```

La arquitectura considera:

- Una VPC principal.
- Subredes públicas y privadas.
- Dos zonas de disponibilidad.
- Internet Gateway.
- NAT Gateway.
- Tablas de rutas públicas y privadas.
- Grupos de seguridad.
- Tres instancias EC2 para representar las capas web, aplicación y datos.
- Amazon EKS para la ejecución de los contenedores.
- Amazon ECR para el almacenamiento de imágenes.
- Load Balancer para publicar el frontend.
- CloudWatch para registros y métricas.

### Componentes EC2 utilizados

La infraestructura considera tres instancias:

```text
EX-WEB
EX-APP
EX-DATOS
```

Su propósito es representar una arquitectura por capas:

- `EX-WEB`: capa de presentación.
- `EX-APP`: capa de aplicación.
- `EX-DATOS`: capa de datos.

Estas instancias utilizan grupos de seguridad separados y reglas específicas según su función.

---

## 4. Justificación del uso de Amazon EKS

Se seleccionó Amazon EKS porque permite ejecutar Kubernetes como servicio administrado dentro de AWS.

Las principales razones fueron:

- Administración centralizada de contenedores.
- Integración directa con Amazon ECR.
- Escalamiento automático mediante HPA.
- Recuperación automática de Pods.
- Actualizaciones graduales mediante Deployments.
- Integración con Load Balancers.
- Integración con CloudWatch.
- Separación de componentes mediante namespaces y Services.
- Posibilidad de escalar cada microservicio de forma independiente.

EKS permite que el frontend, ventas y despachos puedan ejecutarse de manera desacoplada, manteniendo disponibilidad y facilitando futuras mejoras.

---

## 5. Estructura del repositorio

```text
EVA_devops/
├── front_despacho/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── src/
│
├── back-Ventas_SpringBoot/
│   └── Springboot-API-REST/
│       ├── Dockerfile
│       ├── pom.xml
│       └── src/
│
├── back-Despachos_SpringBoot/
│   └── Springboot-API-REST-DESPACHO/
│       ├── Dockerfile
│       ├── pom.xml
│       └── src/
│
├── db/
│   └── Dockerfile
│
├── k8s/
│   ├── namespace.yaml
│   ├── mysql-deployment.yaml
│   ├── mysql-service.yaml
│   ├── ventas-deployment.yaml
│   ├── ventas-service.yaml
│   ├── despachos-deployment.yaml
│   ├── despachos-service.yaml
│   ├── frontend-deployment.yaml
│   ├── frontend-service.yaml
│   ├── ventas-hpa.yaml
│   ├── despachos-hpa.yaml
│   └── frontend-hpa.yaml
│
├── .github/
│   └── workflows/
│       └── deploy-eks.yml
│
├── .gitignore
└── README.md
```

---

## 6. Contenedores Docker

Cada componente tiene su propia imagen Docker.

### Imágenes locales

```text
eft-frontend:latest
eft-ventas:latest
eft-despachos:latest
eft-db:latest
```

### Repositorios ECR

```text
eft-frontend
eft-ventas
eft-despachos
eft-db
```

### Etiqueta utilizada inicialmente

```text
eks-v1
```

Ejemplo de imagen en ECR:

```text
810371258415.dkr.ecr.us-east-1.amazonaws.com/eft-ventas:eks-v1
```

---

## 7. Construcción local de imágenes

Desde la raíz del proyecto:

### Frontend

```powershell
docker build -t eft-frontend:latest ".\front_despacho"
```

### Backend de ventas

```powershell
docker build -t eft-ventas:latest ".\back-Ventas_SpringBoot\Springboot-API-REST"
```

### Backend de despachos

```powershell
docker build -t eft-despachos:latest ".\back-Despachos_SpringBoot\Springboot-API-REST-DESPACHO"
```

### Base de datos

```powershell
docker build -t eft-db:latest ".\db"
```

Comprobación:

```powershell
docker image ls | Select-String "eft-"
```

---

## 8. Publicación en Amazon ECR

Variables utilizadas:

```powershell
$REGION = "us-east-1"
$ACCOUNT_ID = aws sts get-caller-identity --query Account --output text
$REGISTRY = "$ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com"
$TAG = "eks-v1"
```

Autenticación:

```powershell
aws ecr get-login-password --region $REGION |
docker login --username AWS --password-stdin $REGISTRY
```

Etiquetado de una imagen:

```powershell
docker tag eft-ventas:latest "${REGISTRY}/eft-ventas:${TAG}"
```

Publicación:

```powershell
docker push "${REGISTRY}/eft-ventas:${TAG}"
```

Comprobación:

```powershell
aws ecr describe-images `
  --repository-name eft-ventas `
  --region us-east-1 `
  --query "imageDetails[].imageTags" `
  --output table
```

---

## 9. Despliegue en Amazon EKS

Conexión al clúster:

```powershell
aws eks update-kubeconfig --region us-east-1 --name EXA-EKS
```

Comprobación del nodo:

```powershell
kubectl get nodes
```

Creación del namespace:

```powershell
kubectl apply -f ".\k8s\namespace.yaml"
```

Despliegue de MySQL:

```powershell
kubectl apply -f ".\k8s\mysql-deployment.yaml"
kubectl apply -f ".\k8s\mysql-service.yaml"
```

Despliegue del backend de ventas:

```powershell
kubectl apply -f ".\k8s\ventas-deployment.yaml"
kubectl apply -f ".\k8s\ventas-service.yaml"
```

Despliegue del backend de despachos:

```powershell
kubectl apply -f ".\k8s\despachos-deployment.yaml"
kubectl apply -f ".\k8s\despachos-service.yaml"
```

Despliegue del frontend:

```powershell
kubectl apply -f ".\k8s\frontend-deployment.yaml"
kubectl apply -f ".\k8s\frontend-service.yaml"
```

Comprobación general:

```powershell
kubectl get pods,deployments,services -n eft -o wide
```

Estado esperado:

```text
mysql       1/1 Running
ventas      1/1 Running
despachos   1/1 Running
frontend    1/1 Running
```

---

## 10. Configuración de conexión a MySQL

Los backends se conectan mediante variables de entorno almacenadas en Kubernetes.

Variables principales:

```text
DB_ENDPOINT=mysql-service
DB_PORT=3306
DB_NAME=eftdb
DB_USERNAME=eftuser
DB_PASSWORD=<secreto>
```

La URL JDBC utiliza:

```text
jdbc:mysql://mysql-service:3306/eftdb
```

Para MySQL 8 se incorporó la opción:

```text
allowPublicKeyRetrieval=true
```

Ejemplo:

```text
jdbc:mysql://mysql-service:3306/eftdb?allowPublicKeyRetrieval=true&useSSL=false&serverTimezone=UTC
```

---

## 11. Services de Kubernetes

Los Services permiten que cada componente pueda comunicarse utilizando nombres internos estables.

```text
mysql-service
ventas-service
despachos-service
frontend-service
```

Tipos utilizados:

```text
mysql-service        ClusterIP
ventas-service       ClusterIP
despachos-service    ClusterIP
frontend-service     LoadBalancer
```

El frontend utiliza Nginx como proxy inverso:

```text
/api/v1/ventas     → ventas-service:8080
/api/v1/despachos  → despachos-service:8081
```

---

## 12. Load Balancer

El frontend se publica mediante un Service de tipo:

```text
LoadBalancer
```

Comprobación:

```powershell
kubectl get service frontend-service -n eft -o wide
```

Obtención de la URL:

```powershell
$URL = kubectl get service frontend-service `
  -n eft `
  -o jsonpath="{.status.loadBalancer.ingress[0].hostname}"

$URL
```

Prueba del puerto:

```powershell
Test-NetConnection $URL -Port 80
```

Prueba de las APIs:

```powershell
Invoke-RestMethod "http://$URL/api/v1/ventas"
Invoke-RestMethod "http://$URL/api/v1/despachos"
```

---

## 13. Horizontal Pod Autoscaler

El proyecto utiliza HPA para ajustar automáticamente la cantidad de Pods según el consumo de CPU.

Componentes configurados:

```text
ventas-hpa
despachos-hpa
frontend-hpa
```

Parámetros principales:

```text
Mínimo de réplicas: 1
Máximo de réplicas: 4
Objetivo de CPU: 70%
```

Aplicación:

```powershell
kubectl apply -f ".\k8s\ventas-hpa.yaml"
kubectl apply -f ".\k8s\despachos-hpa.yaml"
kubectl apply -f ".\k8s\frontend-hpa.yaml"
```

Comprobación:

```powershell
kubectl get hpa -n eft
kubectl top pods -n eft
```

Durante las pruebas se generó carga artificial para comprobar el aumento automático de réplicas.

---

## 14. Tolerancia a fallas y auto-healing

Kubernetes mantiene la cantidad de réplicas definida en los Deployments.

Al eliminar un Pod, el ReplicaSet crea uno nuevo automáticamente.

Ejemplo:

```powershell
$POD = kubectl get pods `
  -n eft `
  -l app=ventas `
  -o jsonpath="{.items[0].metadata.name}"

kubectl delete pod $POD -n eft
kubectl get pods -n eft -w
```

Esto permite validar:

- Eliminación del Pod anterior.
- Creación automática de un nuevo Pod.
- Recuperación del servicio.
- Continuidad operacional.

También se validó el reinicio del contenedor mediante la finalización del proceso principal.

---

## 15. Readiness y liveness probes

Los Deployments incluyen sondas de salud.

### Readiness Probe

Determina cuándo un Pod puede comenzar a recibir tráfico.

### Liveness Probe

Permite reiniciar el contenedor si la aplicación deja de responder.

Puertos utilizados:

```text
ventas: 8080
despachos: 8081
frontend: 8080
mysql: 3306
```

---

## 16. CI/CD con GitHub Actions

El pipeline se encuentra en:

```text
.github/workflows/deploy-eks.yml
```

Se ejecuta mediante:

```text
push a la rama main
```

o manualmente con:

```text
workflow_dispatch
```

El pipeline realiza:

1. Descarga del repositorio.
2. Validación de estructura.
3. Configuración de credenciales AWS.
4. Autenticación en ECR.
5. Construcción de imágenes Docker.
6. Publicación en ECR.
7. Conexión a Amazon EKS.
8. Actualización de imágenes en los Deployments.
9. Validación del rollout.
10. Comprobación final de Pods y Services.

Flujo:

```text
Commit
  ↓
Push a GitHub
  ↓
GitHub Actions
  ↓
Docker Build
  ↓
Amazon ECR
  ↓
Amazon EKS
  ↓
Rolling Update
  ↓
Aplicación actualizada
```

---

## 17. Secrets de GitHub

El workflow requiere los siguientes Secrets:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_SESSION_TOKEN
AWS_REGION
AWS_ACCOUNT_ID
EKS_CLUSTER_NAME
EKS_NAMESPACE
```

Valores generales:

```text
AWS_REGION=us-east-1
EKS_CLUSTER_NAME=EXA-EKS
EKS_NAMESPACE=eft
```

Las credenciales de AWS Academy son temporales y deben actualizarse al iniciar una nueva sesión.

---

## 18. Monitoreo y CloudWatch

Las métricas se validan mediante Metrics Server:

```powershell
kubectl top nodes
kubectl top pods -n eft
```

Los logs de cada componente se revisan con:

```powershell
kubectl logs deployment/mysql -n eft --tail=100
kubectl logs deployment/ventas -n eft --tail=100
kubectl logs deployment/despachos -n eft --tail=100
kubectl logs deployment/frontend -n eft --tail=100
```

Grupo de logs del clúster:

```text
/aws/eks/EXA-EKS/cluster
```

CloudWatch permite revisar:

- Logs del API Server.
- Auditoría.
- Scheduler.
- Controller Manager.
- Autenticación.
- Eventos del clúster.

---

## 19. Seguridad

Medidas aplicadas:

- Uso de subredes públicas y privadas.
- Separación de responsabilidades mediante Security Groups.
- Base de datos no expuesta directamente a Internet.
- Uso de Secrets de Kubernetes.
- Exclusión de archivos sensibles mediante `.gitignore`.
- Uso de credenciales temporales de AWS Academy.
- Repositorios ECR privados.
- Exposición pública únicamente del frontend.
- Comunicación interna mediante Services `ClusterIP`.

Archivo que no debe publicarse:

```text
k8s/mysql-secret.yaml
```

---

## 20. Comprobaciones finales

### Estado de Pods

```powershell
kubectl get pods -n eft
```

### Estado de Services

```powershell
kubectl get services -n eft
```

### Endpoints internos

```powershell
kubectl get endpoints -n eft
```

### Imágenes desplegadas

```powershell
kubectl get pods `
  -n eft `
  -o custom-columns="POD:.metadata.name,IMAGEN:.spec.containers[*].image"
```

### Métricas

```powershell
kubectl top pods -n eft
```

### HPA

```powershell
kubectl get hpa -n eft
```

### Eventos

```powershell
kubectl get events -n eft --sort-by=".lastTimestamp"
```

---

## 21. Resultados obtenidos

Durante el desarrollo se logró:

- Crear la infraestructura de red en AWS.
- Configurar subredes públicas y privadas.
- Crear instancias EC2 para las capas web, aplicación y datos.
- Construir las imágenes Docker.
- Publicar imágenes en Amazon ECR.
- Crear el clúster Amazon EKS.
- Desplegar MySQL, ventas, despachos y frontend.
- Exponer la aplicación mediante Load Balancer.
- Validar comunicación entre frontend, backend y base de datos.
- Configurar HPA.
- Validar escalamiento automático.
- Validar auto-healing.
- Revisar métricas y logs.
- Automatizar el despliegue mediante GitHub Actions.

---

## 22. Consideraciones importantes

- No eliminar el namespace mientras se necesiten evidencias.
- No reemplazar el Pod de MySQL sin considerar la persistencia.
- El Deployment de MySQL utiliza almacenamiento temporal para fines académicos.
- Para producción se recomienda utilizar Amazon RDS o volúmenes persistentes.
- Las credenciales de AWS Academy expiran.
- El Load Balancer puede tardar algunos minutos en estar disponible.
- Metrics Server puede tardar en mostrar métricas después de crear Pods nuevos.

---

## 23. Mejoras futuras

- Reemplazar MySQL en Kubernetes por Amazon RDS.
- Implementar Persistent Volumes.
- Configurar HTTPS con ACM.
- Incorporar Ingress.
- Aplicar OIDC para GitHub Actions.
- Agregar pruebas automáticas.
- Implementar análisis de calidad de código.
- Utilizar caché de Docker en GitHub Actions.
- Crear ambientes separados para desarrollo, pruebas y producción.
- Incorporar alertas automáticas en CloudWatch.

---

## 24. Repositorio

```text
https://github.com/LilMax2005/EVA_devops.git
```

---

## 25. Autor

Maximo Lorca
Matias Alarcon

**LilMax2005**

Proyecto académico de DevOps orientado a contenerización, automatización CI/CD y despliegue en AWS EKS.
