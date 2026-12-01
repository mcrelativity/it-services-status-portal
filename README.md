# Portal de Monitoreo de Servicios TI

**Evaluación sumativa 4 · Semana 17 · DevOps · TILE23**

Emiliano Gómez · Ingeniería en Informática · Profesor Roberto Fica Domke

El caso continúa el trabajo de la semana 15. Un equipo de soporte necesita consultar desde un mismo lugar la disponibilidad de GitHub API, PyPI, Python.org y AWS, detectar fallos y reconstruir cambios del entorno. El portal realiza solicitudes HTTPS en paralelo y muestra estado, código, latencia y hora UTC. La versión de esta sumativa es v1.5.0.

[Portal en AWS](https://ha4ykpn74a.execute-api.us-east-1.amazonaws.com)

## Arquitectura y servicios AWS

API Gateway publica cuatro rutas GET por HTTPS. Lambda ejecuta FastAPI con Mangum y EventBridge realiza un sondeo cada cinco minutos. CloudWatch recibe logs de acceso y resultados de las sondas, calcula métricas y evalúa tres alarmas. SNS envía las notificaciones cifradas a una cola SQS privada. CloudTrail registra cambios administrativos en S3 y habilita validación de integridad.

Los artefactos de Lambda y el código fuente se almacenan en S3 con versionado. La publicación de source/portal.zip activa EventBridge, que inicia CodePipeline con esa versión S3. CodeBuild valida el código y prueba por HTTPS la revisión publicada. CloudFormation aprovisiona los tres stacks y fija la versión del objeto Lambda.

Lambda evita administrar servidores para una carga académica intermitente. API Gateway aporta acceso HTTPS y límites de tráfico. S3 permite identificar versiones y conservar auditoría. IAM distribuye permisos por función. CloudWatch permite operar el servicio y CloudTrail identificar sus cambios. CodePipeline y CodeBuild conservan el resultado de las pruebas de la versión desplegada.

## Requerimientos

| ID | Resultado esperado | Validación |
|---|---|---|
| RF01 | Consultar cuatro dependencias con estado, código, latencia y hora UTC. | API HTTPS, interfaz y pruebas ASGI. |
| RF02 | Identificar versión y revisión del despliegue. | /health y cabecera X-Portal-Revision contrastadas con el commit. |
| RT01 | Reproducir la infraestructura y publicar un artefacto versionado. | Tres plantillas, script release.py y eventos CloudFormation. |
| RT02 | Ejecutar pruebas en el flujo DevOps. | GitHub Actions y S3 → EventBridge → CodePipeline → CodeBuild. |
| RM01 | Observar tráfico, latencia, errores y dependencias. | Dashboard, métricas y logs JSON. |
| RM02 | Auditar cambios administrativos. | CloudTrail activo, registros en S3 y eventos del despliegue. |
| RS01 | Limitar permisos a cada rol y proteger auditoría. | Políticas de servicio y AccessDenied real en CodeBuild. |
| RS02 | Proteger credenciales y datos operativos. | Roles de servicio, escaneo, cifrado, versionado y TLS. |
| RS03 | Restringir accesos y proteger la interfaz. | Rutas explícitas, ausencia de URL Lambda, documentación deshabilitada y cabeceras de seguridad. |

## Reproducción

Se necesitan Python 3.12, Git, AWS CLI v2 y una sesión AWS autorizada para CloudFormation, IAM y los servicios de las tres plantillas. La cuenta y la región se eligen en la sesión del operador. Los scripts utilizan la cadena de credenciales del CLI y evitan guardar claves en el repositorio.

```bash
git clone --branch evaluacion/sumativa-4-s17 https://github.com/mcrelativity/it-services-status-portal.git
cd it-services-status-portal
python -m pip install -r requirements-dev.txt -r requirements-lambda.txt cfn-lint
ruff check app tests scripts/evaluacion
cfn-lint -r us-east-1 -t infra/evaluacion/*.yml
python -m pytest -q
python scripts/evaluacion/check_credentials.py
python scripts/evaluacion/release.py all --region us-east-1 --name tile23-portal
```

Usa un nombre propio en --name para reproducir el proyecto en otro entorno. El script despliega artefactos, portal y pipeline, incorpora el SHA a la configuración Lambda y publica el código de ese commit para probarlo. El subcomando deploy aprovisiona y publish activa la validación de la revisión que está desplegada. Para otro perfil se agrega --profile NOMBRE. El árbol Git debe estar limpio y se espera el resultado de una publicación antes de iniciar la siguiente.

La política de logs, las rutas, la confianza entre servicios y el cifrado se definen en las plantillas. Los parámetros del portal son ArtifactBucket, CodeKey, CodeVersion, Release, Revision y DeployedAt. El pipeline recibe ArtifactBucket, AuditBucket, PortalUrl, FunctionName y ApiId, tomados de las salidas de los stacks anteriores.

## Archivos

| Ruta | Contenido |
|---|---|
| app/ | Aplicación, interfaz y adaptador Lambda. |
| infra/evaluacion/ | Plantillas de artefactos, portal y pipeline. |
| scripts/evaluacion/ | Despliegue, comprobaciones HTTPS y escaneo de credenciales. |
| tests/ | Pruebas funcionales, sondeo programado y cabeceras de seguridad. |
| buildspec.yml | Validación de IaC y pruebas de la revisión desplegada. |
| .github/workflows/ci.yml | Integración continua con permisos de lectura del repositorio. |
| docs/sumativa-4/ | Informe, diagrama, controles y evidencias de la sumativa S17. |

[Controles y correspondencia con estándares](docs/sumativa-4/seguridad.md)

[Informe, video e índice de evidencias de esta sumativa](docs/sumativa-4/README.md)

## Monitoreo y operación

Los umbrales son tres HTTP 4xx por minuto, un HTTP 5xx por minuto y tres dependencias no disponibles en cinco minutos. Los logs describen ruta, estado, requestId, destino, latencia y fecha. CloudTrail cubre cambios de administración en varias regiones. Las evidencias de esta entrega se capturan el 1 de diciembre de 2026.

Los logs se retienen 14 días, los mensajes cuatro días y los objetos actuales de auditoría 90 días. El entorno usa servicios facturables según uso y condiciones de la cuenta. Para retirarlo se eliminan los stacks tile23-portal-ci, tile23-portal y tile23-portal-artefactos en ese orden. Los buckets tienen Retain y se administran por separado después de conservar la evidencia necesaria.

## Reflexión

La integración exigió comprobar el acceso efectivo de los roles y la revisión que llega al endpoint. Un pipeline exitoso resulta más informativo cuando identifica el commit y ejecuta también las pruebas de acceso. El control de versión del objeto S3 y la cabecera X-Portal-Revision permiten relacionar código, despliegue y respuesta. La revisión de esta sumativa también permitió ajustar la descripción de la interfaz a la arquitectura serverless y proteger las rutas en la propia aplicación. La principal dificultad fue coordinar la actualización con la validación del entorno, manteniendo una revisión identificable durante todo el proceso.
