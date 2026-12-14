# Tarea 44: canalización de usuarios (dev, qa, uat, staging y prod)

Copie `azure-pipelines.yml`, `deploy-stage.yml` y la carpeta `k8s` a la raíz del repositorio de usuarios.

## 1. Ajustar (es una plantilla)
- En `azure-pipelines.yml`: los valores en MAYÚSCULAS y la RUTA del Dockerfile.
- Variables de base de datos: se usan POSTGRES_HOST, POSTGRES_PORT, POSTGRES_DATABASE, POSTGRES_USER y
  POSTGRES_PASSWORD. **Revise los nombres que lee su `appsettings.json`** y cámbielos en
  `deploy-stage.yml` y en cada `deployment.yaml` si son distintos.
- Puerto 9090, el que espera el microservicio de pedidos.
- La etapa Test busca proyectos `*Tests.csproj`. Si no hay ninguno, no prueba nada.

## 2. En Azure DevOps
1. Environments: dev, qa, uat, staging y prod.
2. Library > Variable group: `users-dev`, `users-qa`, `users-uat`, `users-staging`, `users-prod`
   con las cinco variables POSTGRES_ (POSTGRES_PASSWORD marcada como secreta) y REPLICAS.
3. PostgreSQL debe existir y ser accesible desde cada ambiente.

## 3. Git (desde la rama dev)
    git add azure-pipelines.yml deploy-stage.yml k8s
    git commit -m "Canalizacion de usuarios para todos los ambientes"
    git push
    for r in qa uat staging prod; do git branch $r; git push -u origin $r; done

En PowerShell: `foreach ($r in "qa","uat","staging","prod") { git branch $r; git push -u origin $r }`

Si las ramas ya existen, lleve los cambios con pull request. Después cree la canalización con
"existing YAML" y autorice (Permit) lo que pida. Comprobar: `kubectl get pods,services -n qa`
