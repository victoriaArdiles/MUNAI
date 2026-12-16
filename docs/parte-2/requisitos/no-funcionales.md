# Requisitos no funcionales de la Parte 2

Tablas de NFR con su SLI y su SLO, por requisito y por servicio, y los quality gates del pipeline. Las metas las fijaron los instructores; los SLI, los SLO, la forma de medir y los umbrales de los gates los fijó el equipo y siguen los ADR de [`docs/parte-2/ADR/`](../ADR/README.md). Los nombres de los servicios son los de los [diagramas C4](../C4/README.md).

Carga de referencia (la fijaron los instructores): 500 usuarios registrados, 150 concurrentes y 2.000 entregas por semana, con picos de 50 entregas por minuto.

## Definiciones

- **Meta:** lo que debe cumplir el sistema, tal como la fijaron los instructores.
- **SLI** (indicador de nivel de servicio): la medida real de rendimiento o calidad, por ejemplo el p95 de latencia o el % de respuestas 5xx.
- **SLO** (objetivo de nivel de servicio): el valor que debe alcanzar el SLI, con número y ventana.
- **Ventana de medición:** 30 días móviles, salvo que la fila diga otra cosa.
- **Presupuesto de error:** lo que se puede fallar en la ventana sin romper el SLO.
- **p95:** el 95 % de las peticiones tarda eso o menos.

Herramientas de medición: Spring Boot Actuator, Micrometer hacia CloudWatch (métrica `http.server.requests`), OpenTelemetry para trazas, logs JSON con correlation id, sondas sintéticas de CloudWatch, k6 en staging, Lighthouse CI y OWASP ZAP.

## Tabla 1 · NFR con SLI y SLO

| ID | Requisito | Meta | SLI (qué se mide) | SLO (objetivo medible) | Servicios afectados | Cómo y con qué se mide |
|---|---|---|---|---|---|---|
| NFR-01 | Latencia de la API | p95 ≤ 300 ms; ≤ 800 ms al entregar | p95 de `http.server.requests` por ruta, medido en el API Gateway y en cada servicio | Lecturas y demás rutas: p95 ≤ 300 ms. `POST /submissions`: p95 ≤ 800 ms. Las rutas que esperan al LLM tienen su propio SLO (ver `ai-service` en la Tabla 2) | API Gateway, `academic-service`, `submission-service`, `grading-service`, `notification-service` | Micrometer hacia CloudWatch, con alarma si el p95 de 5 min supera la meta. k6 en staging con 150 usuarios virtuales. Trazas de OpenTelemetry para encontrar el tramo lento |
| NFR-02 | Rendimiento web | LCP ≤ 2,5 s; INP ≤ 200 ms; CLS ≤ 0,1 | LCP, INP y CLS en los flujos críticos: login, lista de tareas, entregar y ver notas | LCP ≤ 2,5 s, INP ≤ 200 ms y CLS ≤ 0,1 en el 100 % de los flujos críticos, con perfil móvil | Web SPA, App Android | Lighthouse CI en cada pipeline con perfil móvil (LCP y CLS). INP con un flujo de usuario de Lighthouse, porque la carga de página sola no lo mide |
| NFR-03 | Capacidad y rendimiento | 150 usuarios; 50 entregas/min en pico | Usuarios concurrentes y entregas por minuto sostenidas sin romper el p95 ni el % de 5xx | 150 usuarios concurrentes y 50 entregas/min durante 15 min, con p95 ≤ 300 ms en lecturas, ≤ 800 ms en `POST /submissions` y 5xx < 1 % | API Gateway, `submission-service`, Kafka, PostgreSQL en RDS | k6 en staging: subida de 10 min hasta 150 usuarios virtuales y pico de 15 min con 50 entregas/min. Base de prueba con 500 usuarios |
| NFR-04 | Contenido | 0 archivos; todo vive en DOT y Byte | Archivos académicos guardados en S3 o RDS; subidas de archivo aceptadas; enlaces guardados que no son `https` de DOT o Byte | 0 archivos académicos (la foto de perfil es la única excepción). 0 subidas de archivo aceptadas. 100 % de los enlaces guardados con `https` y dominio permitido | `academic-service`, `submission-service`, `grading-service` | Test en el pipeline que intenta subir un archivo y espera un 4xx. Test del validador de enlaces. Revisión mensual del bucket de S3 y de las tablas de RDS |
| NFR-05 | Disponibilidad | 99,5 %; 0 caídas en la demo | % de sondas correctas contra `/actuator/health` de cada servicio y contra una ruta pública del gateway | ≥ 99,5 % al mes (≤ 216 min de caída). `ai-service` ≥ 99,0 %. 0 min de caída durante la demo | API Gateway, los 5 servicios, Keycloak, Kafka, PostgreSQL en RDS, Web SPA | Sonda sintética de CloudWatch cada minuto. Un minuto con la sonda fallida cuenta como minuto de caída |
| NFR-06 | Tasa de errores | < 1 % 5xx; medido por servicio | Respuestas 5xx / respuestas totales, por servicio | < 1 % de 5xx por servicio en 30 días | API Gateway, los 5 servicios, Web SPA (5xx de CloudFront) | Micrometer `http.server.requests` con la etiqueta `status`. Alarma de CloudWatch si pasa del 1 % durante 5 min |
| NFR-07 | Avisos | In-app < 5 s; push < 1 min | Tiempo desde la hora del evento hasta que `notification-service` lo entrega por STOMP o FCM lo acepta | In-app: p95 < 5 s. Push: p95 < 60 s | `notification-service`, Kafka, Web SPA, App Android | Temporizador de Micrometer en `notification-service` (hora del evento frente a hora de entrega). En la matriz de dispositivos se comprueba que el push llega al teléfono |
| NFR-07 (apoyo) | Eventos al día | Kafka no se atrasa | Retraso del consumidor de Kafka por grupo, en mensajes y en segundos | Retraso < 1.000 mensajes. Alarma si supera 5 s durante 5 min | Kafka y todos sus consumidores | Métricas del consumidor de Kafka publicadas con Micrometer en CloudWatch |
| NFR-09 | Privacidad y seguridad | Solo lo propio; nadie ve notas ajenas | % de pruebas negativas de autorización que pasan; alertas de OWASP ZAP; peticiones sin JWT válido que llegan a un servicio | 100 % de las pruebas negativas pasan (403 o 404). 0 alertas altas de ZAP. 0 peticiones sin JWT válido detrás del gateway | API Gateway, Keycloak, `academic-service`, `submission-service`, `grading-service`, `notification-service`, `ai-service` | Pruebas negativas de autorización en el pipeline (otro estudiante, otro curso, otro rol). OWASP ZAP baseline en staging. Logs JSON del gateway con correlation id |
| NFR-10 | Integridad de entregas | 0 pérdidas; hora oficial | Entregas confirmadas con 201 frente a filas guardadas y eventos `SubmissionCreated`; origen de la hora de cada entrega | 0 diferencias en la reconciliación. 100 % de las entregas con la hora del servidor, nunca la del cliente. Desfase del reloj del servidor < 1 s | `submission-service`, PostgreSQL en RDS, Kafka | Reconciliación diaria de entregas. Test del caso de uso con un reloj fijo (`ServerClock`). Sincronización con Amazon Time Sync |
| NFR-10 (apoyo) | Durabilidad de los datos | No perder datos si cae la base | Punto de recuperación (RPO) y tiempo de recuperación (RTO) medidos en un simulacro | RPO ≤ 5 min. RTO ≤ 1 h. Backups de 7 días con restauración a un punto en el tiempo | PostgreSQL en RDS | Simulacro de restauración mensual en staging: se restaura a un punto y se mide el tiempo y los datos perdidos |
| NFR-10 (apoyo) | Eventos sin perder | Ningún evento se queda en el camino | Eventos del outbox sin publicar; mensajes en el DLT | Ningún evento del outbox sin publicar más de 1 min, salvo con Kafka caído. DLT = 0 sostenido: alarma con el primer mensaje y DLT vacío al cierre de cada día | `submission-service`, `grading-service`, Kafka, `notification-service` | Métrica de Micrometer con los eventos pendientes del outbox. Métrica de mensajes en cada `<topic>.DLT` en CloudWatch |
| NFR-14 | Usabilidad | 1.ª entrega < 3 min; SUS ≥ 75 | Tiempo desde el primer login hasta la primera entrega confirmada; puntaje SUS | ≥ 80 % de los participantes hacen su primera entrega en < 3 min. SUS medio ≥ 75 | Web SPA, App Android, API Gateway, `submission-service` | Prueba de usabilidad con 5 estudiantes, en web y en Android, con cronómetro y cuestionario SUS al final |
| NFR-15 | Compatibilidad | Android 10+; últimos 2 navegadores | % de flujos críticos que pasan en cada dispositivo y navegador de la matriz | 100 % de los flujos críticos pasan en Android 10 y en el Android más reciente, y en las 2 últimas versiones de Chrome, Firefox, Safari y Edge | Web SPA, App Android | Matriz de dispositivos: emulador de Android 10 (API 29) y de la última versión, más los navegadores de la lista. Build de Android con `minSdk` 29 |
| NFR-19 | IA responsable | 0 notas por IA; datos anonimizados | Datos personales que llegan al LLM; notas creadas por el `ai-service`; prompts guardados en logs | 0 datos personales en los prompts (100 % del corpus de prueba anonimizado). 0 notas creadas por la IA. 0 prompts en los logs | `ai-service`, `grading-service` | Test del anonimizador con un corpus de prueba en el pipeline. Prueba negativa: la credencial del `ai-service` recibe 403 al intentar escribir una nota. Revisión de los logs JSON |

## Tabla 2 · SLO por servicio

Los SLO de cada fila se miden con las mismas herramientas de la Tabla 1. «—» indica que no aplica.

| Servicio | Disponibilidad | Latencia p95 | Tasa de errores 5xx | Rendimiento o capacidad | Otros SLO propios |
|---|---|---|---|---|---|
| API Gateway | ≥ 99,5 % | ≤ 300 ms en lecturas; ≤ 800 ms en `POST /submissions` (de extremo a extremo) | < 1 % | 150 usuarios concurrentes, unas 30 peticiones/s en el pico. Límite de 100 peticiones/min por usuario | 0 peticiones sin JWT válido llegan a un servicio. CORS solo desde CloudFront. Correlation id en el 100 % de las peticiones |
| `academic-service` | ≥ 99,5 % | ≤ 300 ms | < 1 % | 150 usuarios concurrentes | 100 % de las pruebas negativas de autorización pasan. 0 archivos académicos guardados |
| `submission-service` | ≥ 99,5 % | ≤ 300 ms en lecturas; ≤ 800 ms en `POST /submissions` | < 1 % | 50 entregas/min en el pico; pasa de 1 a 3 tareas sin tocar el resto | 0 entregas confirmadas perdidas. 100 % con la hora del servidor. Ningún evento del outbox sin publicar más de 1 min. 0 entregas rechazadas porque falle el `ai-service` |
| `grading-service` | ≥ 99,5 % | ≤ 300 ms | < 1 % | 150 usuarios concurrentes | Nadie ve notas ajenas: 100 % de las pruebas negativas pasan. 0 notas creadas por la IA |
| `notification-service` | ≥ 99,5 % | ≤ 300 ms en su API REST | < 1 % | 150 conexiones STOMP simultáneas | In-app p95 < 5 s. Push p95 < 60 s. Consumidor idempotente: 0 avisos duplicados por un evento repetido |
| `ai-service` | ≥ 99,0 % (su caída no bloquea entregas) | `/intent` ≤ 1,5 s; `/ask` ≤ 5 s | < 1 % | — | 0 datos personales al LLM. 0 notas puestas por la IA. 0 prompts en los logs. `/ask` solo busca en los cursos del usuario |
| Web SPA | ≥ 99,5 % | — (se mide con LCP e INP) | < 1 % (5xx de CloudFront) | — | LCP ≤ 2,5 s. INP ≤ 200 ms. CLS ≤ 0,1. 100 % de los flujos críticos pasan en los 2 últimos navegadores |
| App Android | — (depende del gateway) | ≤ 800 ms al confirmar una entrega compartida (medido en el gateway) | — | — | Android 10+ (`minSdk` 29). Push p95 < 60 s. 1.ª entrega < 3 min. No guarda notas en el almacenamiento local |
| Kafka | ≥ 99,5 % del broker | Del outbox al consumidor ≤ 2 s | — | ≥ 500 eventos/min sin superar el retraso permitido | Retraso del consumidor < 1.000 mensajes. DLT = 0 sostenido. Retención de 7 días |
| PostgreSQL en RDS | ≥ 99,5 % (una sola zona en el MVP) | — | — | En el pico: conexiones < 80 % del máximo y CPU < 70 % | RPO ≤ 5 min. RTO ≤ 1 h. Backups de 7 días con restauración a un punto en el tiempo |

Keycloak entra en el SLO de disponibilidad del 99,5 % y en las pruebas de NFR-09. Amazon Bedrock, SES y FCM son externos: no tienen SLO propio, pero su efecto se ve en el `ai-service` y en los tiempos de aviso de `notification-service`.

## Presupuesto de error

Ventana de 30 días = 43.200 min.

| SLO | Caída permitida al mes | Caída permitida a la semana | Dónde aplica |
|---|---|---|---|
| 99,5 % | 216 min ≈ 3,6 h | ≈ 50 min | API Gateway, los 4 servicios Spring Boot, Web SPA, Kafka, PostgreSQL en RDS |
| 99,0 % | 432 min ≈ 7,2 h | ≈ 1,7 h | `ai-service` |
| < 1 % de 5xx | 1 de cada 100 respuestas | — | Cada servicio. En `POST /submissions`, con unas 8.600 entregas al mes, son hasta 86 respuestas 5xx. Una entrega con 5xx no está confirmada: el estudiante reintenta y no cuenta como pérdida |

Si un servicio gasta su presupuesto antes de que termine la ventana, el equipo prioriza la estabilidad sobre las funciones nuevas hasta recuperarlo.

## Quality gates

Un quality gate es un control automático del pipeline de Jenkins: si no se cumple el umbral, el cambio no avanza. Las herramientas son las del núcleo común (Jenkins, SonarQube, tests de contrato, staging, Lighthouse, OWASP ZAP y blue-green). La imagen de un servicio solo se sube a ECR si pasa los gates 1 a 5.

| # | Gate | Herramienta | Cuándo corre | Pasa si | Si falla | NFR |
|---|---|---|---|---|---|---|
| 1 | Build y tests | Jenkins: Maven, pytest y tests de Angular | Cada pull request | El build compila y el 100 % de los tests unitarios y de integración pasa. Cobertura ≥ 80 % en el código nuevo | Bloquea el merge | NFR-06, NFR-10, NFR-19 |
| 2 | Calidad del código | SonarQube | Cada pull request | 0 bugs y 0 vulnerabilidades nuevas, 0 security hotspots sin revisar y duplicación ≤ 3 % en el código nuevo | Bloquea el merge | NFR-06, NFR-09 |
| 3 | Tests de contrato | Tests de contrato contra los OpenAPI, el `.proto` de gRPC y los esquemas de los 7 eventos de Kafka | Cada pull request | El 100 % de los contratos pasa: ningún cambio rompe a un consumidor | Bloquea el merge | NFR-07, NFR-10 |
| 4 | Autorización y datos | Pruebas negativas de autorización y test del anonimizador del `ai-service` | Cada pull request | El 100 % de las pruebas negativas devuelve 403 o 404. 0 datos personales en los prompts del corpus de prueba. 0 subidas de archivo aceptadas | Bloquea el merge | NFR-04, NFR-09, NFR-19 |
| 5 | Rendimiento web | Lighthouse CI con perfil móvil | Cada pull request que toca la Web SPA | LCP ≤ 2,5 s, INP ≤ 200 ms y CLS ≤ 0,1 en los flujos críticos | Bloquea el merge | NFR-02 |
| 6 | Seguridad dinámica | OWASP ZAP baseline | En staging, antes de cada release | 0 alertas altas | Bloquea el paso a producción | NFR-09 |
| 7 | Carga | k6 en staging | En staging, antes de cada release | 150 usuarios virtuales y 50 entregas/min durante 15 min, con p95 ≤ 300 ms en lecturas, ≤ 800 ms en `POST /submissions` y 5xx < 1 % | Bloquea el paso a producción | NFR-01, NFR-03, NFR-06 |
| 8 | Despliegue blue-green | Jenkins y ECS Fargate | En producción, en cada release | `/actuator/health` en verde en el entorno nuevo, y en sus primeros 10 min p95 dentro de la meta y 5xx < 1 % | El tráfico vuelve al entorno anterior | NFR-05, NFR-06 |

## NFR ↔ ADR

Según la línea «Valida:» de cada ADR.

| NFR | ADR que lo sostienen |
|---|---|
| NFR-01 | [ADR-0001](../ADR/0001-cuatro-microservicios-y-ai-service.md), [ADR-0012](../ADR/0012-api-gateway-con-spring-cloud-gateway.md) |
| NFR-02 | [ADR-0004](../ADR/0004-frontend-angular-csr-y-estado-de-servidor.md) |
| NFR-03 | [ADR-0001](../ADR/0001-cuatro-microservicios-y-ai-service.md) |
| NFR-04 | [ADR-0003](../ADR/0003-guardar-enlaces-a-dot-y-byte.md), [ADR-0010](../ADR/0010-amazon-bedrock-y-pgvector.md) |
| NFR-05 | [ADR-0001](../ADR/0001-cuatro-microservicios-y-ai-service.md), [ADR-0007](../ADR/0007-un-esquema-por-servicio-en-una-instancia.md), [ADR-0008](../ADR/0008-postgresql-en-rds-con-jpa-flyway-y-pgvector.md) |
| NFR-06 | [ADR-0001](../ADR/0001-cuatro-microservicios-y-ai-service.md), [ADR-0012](../ADR/0012-api-gateway-con-spring-cloud-gateway.md) |
| NFR-07 | [ADR-0002](../ADR/0002-notificar-por-eventos-de-kafka.md), [ADR-0011](../ADR/0011-kafka-en-contenedor.md) |
| NFR-09 | [ADR-0006](../ADR/0006-keycloak-como-proveedor-de-identidad.md), [ADR-0012](../ADR/0012-api-gateway-con-spring-cloud-gateway.md) |
| NFR-10 | [ADR-0002](../ADR/0002-notificar-por-eventos-de-kafka.md), [ADR-0007](../ADR/0007-un-esquema-por-servicio-en-una-instancia.md), [ADR-0008](../ADR/0008-postgresql-en-rds-con-jpa-flyway-y-pgvector.md), [ADR-0011](../ADR/0011-kafka-en-contenedor.md) |
| NFR-14 | [ADR-0004](../ADR/0004-frontend-angular-csr-y-estado-de-servidor.md), [ADR-0005](../ADR/0005-app-movil-con-pwa-y-capacitor.md) |
| NFR-15 | [ADR-0004](../ADR/0004-frontend-angular-csr-y-estado-de-servidor.md), [ADR-0005](../ADR/0005-app-movil-con-pwa-y-capacitor.md) |
| NFR-19 | [ADR-0010](../ADR/0010-amazon-bedrock-y-pgvector.md) |

[ADR-0009](../ADR/0009-ai-service-con-fastapi.md) solo valida requisitos funcionales, por eso no aparece en esta tabla.
