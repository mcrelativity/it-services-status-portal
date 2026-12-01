# Evidencias de la sumativa 4 S17

Verificación realizada el 1 de diciembre de 2026 en AWS us-east-1. Los JSON conservan marcas de tiempo UTC y los identificadores necesarios para relacionar despliegue, aplicación y pruebas. La revisión funcional es ce31423b8521b0aa223f7aa66548fc7305d70df7, versión v1.5.0.

| Criterio | Evidencia |
|---|---|
| 1. Identidades y mínimo privilegio | [E03 roles y políticas](E03-identidades-permisos.json) y [E05 AccessDenied desde CodeBuild](E05-codebuild.txt). |
| 2. Credenciales y datos sensibles | [E04 cifrado y configuración](E04-proteccion-recursos.json), [E05 escaneo S02](E05-codebuild.txt) y [E10 revisión del código, historial y entregables](E10-revision-secretos.json). |
| 3. Accesos restringidos | [E02 pruebas HTTPS y acceso anónimo a S3](E02-acceso-https.json) y [E04 rutas, TLS y URL Lambda](E04-proteccion-recursos.json). |
| 4. Seguridad y estándares | Informe PDF y documento de controles en el repositorio, relacionados con AWS Well-Architected Security. |
| 5. IaC reproducible | [E01 plan validado](E01-validacion-previa.json) y [E01 estados y eventos de despliegue](E01-despliegue.json). Código y comandos en GitHub. |
| 6. Servicios AWS pertinentes | Diagrama e informe, con justificación por función y requerimiento. |
| 7. Herramientas DevOps | [E05 pipeline](E05-pipeline.json), [CodeBuild](E05-codebuild.txt) y [E09 GitHub Actions](E09-github-actions.json). |
| 8. Solución operativa, monitoreo y trazabilidad | [E02 versión e interfaz](E02-portal-resumen.jpg), [E06 métricas y logs](E06-monitoreo.json), [gráfico CloudWatch](E06-grafico-cloudwatch.png) y [E08 auditoría](E08-auditoria.json). |
| 9. Funcionamiento conforme a requerimientos | [E02 contrato HTTPS](E02-acceso-https.json), [E05 pruebas automáticas](E05-codebuild.txt), [E07 estímulo real](E07-estimulo-alarma.txt) y [notificación del incidente](E07-prueba-alarma.json), junto con el video. |

La prueba de alarma registra cinco respuestas 404, el cambio de OK a ALARM, la ejecución de SNS y el mensaje SQS 64d6c9c0-a470-4a96-b0d1-90a80a784be3. Las tres alarmas finalizaron en OK después de la prueba. E08 contiene eventos del proyecto y omite identificadores de claves, direcciones de origen y eventos de otras aplicaciones.

El pipeline verificado es 0817cd98-b60b-4018-aa30-022b055af587 y el build es tile23-portal-ci:9ad29389-0ce8-4f78-a987-ddb05a03e8a6. El resultado fue Succeeded, con 11 pruebas aprobadas y las comprobaciones HTTPS y de permisos aprobadas. GitHub Actions completó la ejecución 46720955400 con success.

El video dura 3 minutos y 30 segundos y presenta capturas y registros reales de la implementación. Las capturas completas y los archivos JSON/TXT permiten ampliar los datos resumidos en el informe y el video.
