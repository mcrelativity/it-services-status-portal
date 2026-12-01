# Seguridad del Portal TI

El proyecto usa AWS Well-Architected Security como referencia técnica. La aplicación publica la disponibilidad de cuatro sitios HTTPS. Las cuentas, los objetos de auditoría y los artefactos de despliegue requieren autorización AWS.

| Referencia | Aplicación en el proyecto | Verificación |
|---|---|---|
| credenciales temporales | Lambda, CodeBuild, CodePipeline y EventBridge asumen roles de servicio. Los scripts consumen la sesión del operador y no guardan claves. | Políticas de confianza, escaneo del repositorio y ejecución de CodeBuild. |
| mínimo privilegio | Lambda solo escribe en su grupo de logs. CodeBuild lee artefactos y la configuración del portal. EventBridge solo inicia el pipeline del proyecto. | Políticas por acción y recurso, AccessDenied real desde CodeBuild al bucket de auditoría. |
| registros | Accesos HTTP y sondas en CloudWatch Logs. CloudTrail multirregión registra cambios administrativos y valida integridad. | Logs JSON, eventos de actualización y estado del trail. |
| cifrado en reposo | Buckets con SSE-S3, SNS con clave KMS y SQS con cifrado administrado. | Configuración exportada y plantillas IaC. |
| cifrado en tránsito | Entrada HTTPS por API Gateway y políticas S3 que exigen TLS. | Respuestas HTTPS y políticas de bucket. |

## Roles y límites

Lambda usa logs:CreateLogStream y logs:PutLogEvents sobre su grupo de logs. API Gateway y el sondeo programado reciben permiso de invocación con SourceArn y SourceAccount.

CodeBuild puede leer los artefactos de su prefijo y consultar la configuración de Lambda y las rutas de la API. El rechazo a listar el bucket de auditoría forma parte de las pruebas de integración. CodePipeline puede leer el objeto fuente, escribir sus artefactos e iniciar CodeBuild. EventBridge solo inicia el pipeline del proyecto.

En las políticas de la propia clave KMS, Resource igual a asterisco representa esa clave. El principal de administración de la cuenta administra la clave. El permiso a CloudWatch se limita por cuenta y ARN de las alarmas. Los Deny de S3 usan principal asterisco para exigir TLS a todos los solicitantes.

## Acceso a la aplicación

La API expone GET /, GET /health, GET /api/services y GET /static/{proxy+}. La interfaz es pública porque informa disponibilidad. La documentación de FastAPI se deshabilita. La función solo recibe solicitudes desde API Gateway o el sondeo autorizado. API Gateway limita las solicitudes a 10 por segundo con ráfaga de 20.

La aplicación añade Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, Referrer-Policy y Strict-Transport-Security. Los buckets usan bloqueo de acceso público, cifrado y versionado.

## Credenciales y datos

La aplicación no necesita secretos comerciales ni datos personales para consultar sus destinos. Los roles de servicio obtienen credenciales temporales. Los scripts de despliegue utilizan la sesión AWS del operador. El despliegue de esta evaluación se audita con el principal autenticado en AWS. El escaneo del repositorio busca formatos de claves, claves privadas y tokens. GitHub utiliza la cuenta mcrelativity y los commits nuevos se atribuyen a Emiliano Gómez.

## Retención y operación

Los logs se retienen 14 días, SQS conserva mensajes cuatro días y los objetos actuales de auditoría 90 días. Las evidencias fechadas se exportan para revisión académica. Los buckets se retienen al retirar los stacks y se administran expresamente después de la evaluación. El entorno consume servicios facturables según uso y condiciones de la cuenta.

## Fuentes

Amazon Web Services. (2024, 6 de noviembre). Security Pillar — AWS Well-Architected Framework. https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html

Jenkyn, J., & Wadman, L. (2023, 20 de junio). How to use trust policies with IAM roles. AWS Security Blog. https://aws.amazon.com/blogs/security/how-to-use-trust-policies-with-iam-roles/

## Fragmento del permiso de registro

La política WritePortalLogs limita la escritura al grupo de la aplicación. El ARN se resuelve para la cuenta y región del despliegue.

```yaml
Action: [logs:CreateLogStream, logs:PutLogEvents]
Effect: Allow
Resource: !Sub arn:${AWS::Partition}:logs:${AWS::Region}:${AWS::AccountId}:log-group:/aws/lambda/${AWS::StackName}:log-stream:*
```
