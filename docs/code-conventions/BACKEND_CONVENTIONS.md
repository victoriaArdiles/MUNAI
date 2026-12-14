# Estándares y buenas prácticas de backend
## Spring Boot, Java, DDD, Clean Architecture y CQRS

**Estado:** Borrador de estándar técnico  
**Objetivo:** establecer una base común para diseñar, desarrollar, probar y mantener los servicios backend de una futura plataforma de aprendizaje tipo Moodle.

---

## 1. Propósito y alcance

Este documento define los criterios técnicos que el equipo debe seguir al construir el backend. No describe todavía todos los módulos funcionales del LMS ni sus reglas de negocio definitivas. Establece **cómo vamos a desarrollar**: tecnologías, arquitectura, organización del código, patrones, convenciones, persistencia, seguridad, pruebas y criterios para tomar decisiones.

Los objetivos son:

- Mantener una arquitectura comprensible y consistente entre módulos.
- Separar las reglas del negocio de los detalles técnicos.
- Facilitar cambios futuros en la plataforma y sus integraciones.
- Evitar acoplamiento innecesario entre módulos.
- Mantener un rendimiento adecuado sin introducir complejidad prematura.
- Hacer que las decisiones arquitectónicas sean explícitas y verificables.

Este documento debe evolucionar mediante decisiones arquitectónicas registradas (ADR). No se debe interpretar como una obligación de aplicar todos los patrones en todos los casos.

## 2. Principios arquitectónicos

### 2.1. Principios base

1. **Domain First:** el modelo de negocio y sus reglas no dependen de frameworks ni de la base de datos.
2. **Separation of Concerns:** cada componente tiene una responsabilidad clara.
3. **Dependency Inversion:** las capas internas no dependen de implementaciones externas.
4. **High Cohesion, Low Coupling:** el código relacionado permanece junto y los módulos se comunican mediante contratos definidos.
5. **Explicit Use Cases:** cada operación relevante del sistema debe poder identificarse como un caso de uso.
6. **YAGNI:** no introducir abstracciones o infraestructura que todavía no resuelven una necesidad real.
7. **KISS:** preferir la solución más sencilla que cumpla los requisitos.
8. **DRY con criterio:** evitar duplicación accidental, pero no crear abstracciones prematuras para eliminar toda repetición.
9. **Secure by Design:** seguridad, autorización y validación forman parte del diseño, no son tareas posteriores.
10. **Testability:** el diseño debe permitir probar reglas de negocio y límites arquitectónicos.

### 2.2. Cómo se complementan los enfoques

| Enfoque | Qué resuelve | Qué no resuelve por sí solo |
|---|---|---|
| DDD | Modelado del negocio, lenguaje ubicuo, límites y agregados | Organización completa de infraestructura |
| Clean / Hexagonal Architecture | Dirección de dependencias y aislamiento de tecnología | Cómo modelar el negocio |
| Repository Pattern | Abstracción de persistencia de agregados | Optimización de todas las consultas |
| CQRS | Separación entre operaciones de escritura y lectura | Escalabilidad automática ni microservicios |
| Modular Architecture | Separación interna por capacidades de negocio | Distribución física de servicios |

**Decisión base:** combinar DDD táctico, arquitectura hexagonal/Clean y modularidad por funcionalidad. CQRS se aplicará de forma lógica cuando ayude a separar escritura y lectura. No se utilizará Event Sourcing ni bases de datos separadas por defecto.

---

## 3. Arquitectura de despliegue: empezar modular, distribuir cuando sea necesario

### 3.1. Recomendación inicial

Para iniciar el desarrollo se recomienda un **monolito modular**: una aplicación Spring Boot desplegable como una unidad, organizada internamente en módulos de negocio con límites claros.

Esto permite:

- Desarrollar y desplegar con menor complejidad operativa.
- Mantener transacciones locales cuando el caso de uso lo requiera.
- Evitar la latencia y los fallos de red entre módulos.
- Definir límites de dominio antes de asumir el coste de los microservicios.
- Extraer módulos a servicios independientes si aparecen razones reales.

No se deben crear microservicios únicamente porque existan diferentes entidades, roles o funcionalidades.

### 3.2. Cuándo separar un módulo como microservicio

Evaluar la extracción cuando exista una necesidad demostrable, por ejemplo:

- Escalado independiente por una carga significativamente diferente.
- Requisitos de disponibilidad o despliegue independientes.
- Equipos responsables con autonomía real.
- Aislamiento de seguridad o cumplimiento.
- Ciclos de cambio muy diferentes.
- Necesidad de tecnologías o almacenamiento diferentes, justificada.

Antes de extraer un servicio, definir propiedad de datos, contrato de API/eventos, estrategia de consistencia, observabilidad, reintentos, idempotencia y gestión de fallos.

### 3.3. Límites de módulos

Los módulos deben representar capacidades del negocio (*bounded contexts*), no tablas ni capas técnicas. Los límites definitivos se validarán durante el análisis funcional.

Posibles áreas a evaluar para un LMS:

- Identidad y acceso.
- Gestión académica.
- Catálogo y cursos.
- Aprendizaje y contenidos.
- Evaluaciones y entregas.
- Seguimiento y progreso.
- Comunicación y notificaciones.
- Archivos y recursos.

Esta lista es una hipótesis de organización, no una decisión de que cada área sea un microservicio.

---

## 4. Estructura del proyecto

### 4.1. Organización por funcionalidad

Usar **package by feature**. Evitar una estructura global que concentre todos los controladores, servicios y repositorios en paquetes separados.

Ejemplo ilustrativo:

```text
com.company.lms
├── LmsApplication.java
│
├── shared
│   ├── domain
│   └── infrastructure
│
├── course
│   ├── domain
│   │   ├── model
│   │   ├── repository
│   │   ├── service
│   │   ├── event
│   │   └── exception
│   │
│   ├── application
│   │   ├── command
│   │   ├── query
│   │   ├── port
│   │   ├── dto
│   │   └── mapper
│   │
│   ├── infrastructure
│   │   ├── persistence
│   │   │   ├── entity
│   │   │   ├── repository
│   │   │   └── mapper
│   │   └── integration
│   │
│   └── presentation
│       └── rest
│           ├── controller
│           ├── request
│           └── response
│
├── enrollment
│   └── ...
│
└── config
```

La estructura puede ajustarse al tamaño del módulo. No crear paquetes vacíos ni subpaquetes que no aporten claridad.

### 4.2. Responsabilidad de cada capa

| Capa | Responsabilidad | Puede conocer |
|---|---|---|
| `domain` | Entidades de dominio, agregados, value objects, reglas y eventos | Java y otros elementos puros del dominio |
| `application` | Casos de uso, coordinación, puertos, comandos y consultas | Domain |
| `infrastructure` | Persistencia, mensajería, servicios externos y adaptadores | Application y Domain |
| `presentation` | HTTP, controladores, request/response y traducción de errores | Application |

Regla de dependencias:

```text
Presentation ──────> Application ──────> Domain
Infrastructure ────> Application / Domain
Domain ────────────> No depende de capas externas
```

Las interfaces (puertos) se ubican en la capa que necesita la capacidad. Por ejemplo, una interfaz de repositorio de agregados puede pertenecer a Domain; un puerto para enviar correo puede pertenecer a Application. La implementación concreta vive en Infrastructure.

### 4.3. Convención de paquetes

- Usar nombres en minúsculas.
- Evitar abreviaciones ambiguas.
- No usar nombres genéricos como `misc`, `utils` o `common` para acumular funcionalidades sin relación.
- `shared` debe contener únicamente elementos realmente compartidos y estables.
- No permitir que un módulo acceda directamente a las clases internas de otro módulo.

---

## 5. Convenciones de nomenclatura

### 5.1. Java

| Elemento | Convención | Ejemplo |
|---|---|---|
| Clase / interfaz | `PascalCase` | `CourseRepository` |
| Método | `camelCase`, verbo + intención | `publishCourse()` |
| Variable | `camelCase` | `courseId` |
| Constante | `UPPER_SNAKE_CASE` | `MAX_TITLE_LENGTH` |
| Paquete | minúsculas | `course.application.command` |
| Enum | `PascalCase`; valores en mayúsculas | `CourseStatus.PUBLISHED` |
| Test | nombre de clase + `Test` | `CourseTest` |

### 5.2. Sufijos y nombres por responsabilidad

| Tipo | Convención | Ejemplo |
|---|---|---|
| Aggregate Root / entidad | Nombre del concepto | `Course` |
| Value Object | Nombre del concepto | `CourseId`, `CourseTitle` |
| Repositorio de dominio | `XRepository` | `CourseRepository` |
| Adaptador de repositorio | `XRepositoryAdapter` | `CourseRepositoryAdapter` |
| Repositorio Spring Data | `SpringDataXRepository` o nombre específico | `SpringDataCourseRepository` |
| Caso de uso / handler | Verbo + sustantivo + `Handler` | `PublishCourseHandler` |
| Command | Verbo + sustantivo + `Command` | `PublishCourseCommand` |
| Query | `Get` / `Find` + concepto + `Query` | `GetCourseByIdQuery` |
| Controller | Recurso + `Controller` | `CourseController` |
| Request | Acción/recurso + `Request` | `CreateCourseRequest` |
| Response | Recurso + `Response` | `CourseResponse` |
| Proyección de lectura | Concepto + `View` / `Projection` | `CourseSummaryView` |
| Mapper | Concepto + `Mapper` | `CourseMapper` |
| Evento de dominio | Hecho ocurrido en pasado | `CoursePublished` |
| Excepción | Concepto + condición + `Exception` | `CourseNotFoundException` |
| Configuración | Tecnología/área + `Config` | `SecurityConfig` |

No agregar `Impl` por costumbre. Preferir nombres que indiquen el rol concreto, como `CourseRepositoryAdapter` o `S3FileStorageAdapter`.

### 5.3. Nombres de métodos

Preferir nombres que expresen intención del negocio:

```java
enrollStudent()
publishCourse()
closeEnrollment()
calculateFinalGrade()
```

Evitar nombres centrados en detalles técnicos:

```java
saveStudentCourse()
updateStatus()
processData()
doAction()
```

Usar `is`, `has` o `can` para métodos booleanos cuando corresponda: `isPublished()`, `hasAvailableSeats()`, `canEnroll()`.

---

## 6. DDD: criterios de modelado

### 6.1. Lenguaje ubicuo

El código, las pruebas y la documentación deben usar los términos del negocio acordados con las personas responsables del producto.

No introducir sinónimos arbitrarios para el mismo concepto. Si el negocio distingue `Course`, `LearningPath` y `Classroom`, no tratarlos como una sola entidad por comodidad técnica.

### 6.2. Entidades y Value Objects

- Una **Entity** tiene identidad y ciclo de vida.
- Un **Value Object** se define por sus valores, idealmente es inmutable y no tiene identidad propia.
- Evitar crear entidades para simples estructuras de datos.
- Encapsular invariantes y evitar setters públicos indiscriminados.

Ejemplo conceptual:

```java
public record CourseId(UUID value) {
    public CourseId {
        Objects.requireNonNull(value);
    }
}
```

```java
public class Course {
    private final CourseId id;
    private CourseTitle title;
    private CourseStatus status;

    public void publish() {
        if (status != CourseStatus.DRAFT) {
            throw new InvalidCourseStateException();
        }
        this.status = CourseStatus.PUBLISHED;
    }
}
```

El ejemplo es ilustrativo: las reglas reales deben salir del dominio.

### 6.3. Aggregate Roots y límites transaccionales

- Identificar agregados según invariantes que deben mantenerse juntas.
- Modificar un agregado a través de su Aggregate Root.
- Un agregado no debe convertirse en un grafo enorme de objetos relacionados.
- Las referencias entre agregados suelen hacerse mediante identificadores.
- Una transacción normalmente modifica un agregado principal; si una operación afecta varios agregados, analizar consistencia eventual, eventos o un proceso de aplicación explícito.
- No asumir que toda relación JPA debe ser una relación navegable en el dominio.

### 6.4. Domain Services y Application Services

- **Domain Service:** regla de negocio que no pertenece naturalmente a una entidad o value object.
- **Application Service / Handler:** coordina el caso de uso, carga agregados, invoca comportamiento de dominio y gestiona puertos/transacciones.
- No poner reglas de negocio en controladores, mappers ni repositorios.

### 6.5. Domain Events

Los eventos de dominio representan hechos que ya sucedieron, con nombres en pasado: `CoursePublished`, `StudentEnrolled`.

Usarlos cuando un hecho del dominio deba ser comunicado a otros componentes. No convertir cada método en un evento ni usar eventos para reemplazar llamadas simples dentro del mismo caso de uso.

Si se publica un mensaje externo y se necesita garantizar que no se pierda respecto a la transacción de base de datos, evaluar el patrón **Transactional Outbox**.

---

## 7. Repository Pattern y persistencia

### 7.1. Criterio de uso

Distinguir:

1. **Repository de dominio:** abstracción orientada a recuperar y persistir agregados.
2. **Spring Data Repository:** mecanismo técnico de acceso a datos.
3. **Query/Read Repository:** acceso optimizado a proyecciones para consultas.

No son conceptos intercambiables.

### 7.2. Ejemplo

Interfaz de dominio:

```java
public interface CourseRepository {
    Optional<Course> findById(CourseId id);
    void save(Course course);
    boolean existsByTitle(CourseTitle title);
}
```

Adaptador de infraestructura:

```java
@Repository
public class CourseRepositoryAdapter implements CourseRepository {

    private final SpringDataCourseRepository jpaRepository;
    private final CoursePersistenceMapper mapper;

    public CourseRepositoryAdapter(
            SpringDataCourseRepository jpaRepository,
            CoursePersistenceMapper mapper) {
        this.jpaRepository = jpaRepository;
        this.mapper = mapper;
    }

    @Override
    public Optional<Course> findById(CourseId id) {
        return jpaRepository.findById(id.value())
                .map(mapper::toDomain);
    }

    @Override
    public void save(Course course) {
        jpaRepository.save(mapper.toEntity(course));
    }
}
```

Repositorio técnico:

```java
public interface SpringDataCourseRepository
        extends JpaRepository<CourseJpaEntity, UUID> {
}
```

El mapeo de dominio a persistencia debe respetar las invariantes y el ciclo de vida del agregado.

### 7.3. Reglas

- Definir repositorios de dominio principalmente para Aggregate Roots.
- No crear un repositorio por cada tabla o entidad interna.
- No extender `JpaRepository` desde el dominio.
- No exponer `Page<Entity>` ni entidades JPA en la API.
- Evitar repositorios genéricos universales si ocultan las operaciones reales del negocio.
- No usar el repositorio para alojar reglas de negocio.
- Para lecturas complejas, utilizar consultas específicas y proyecciones.

### 7.4. Persistencia y migraciones

Base recomendada: PostgreSQL, salvo que un ADR justifique otra alternativa.

- Usar Flyway o Liquibase como mecanismo versionado de migraciones; elegir uno y mantenerlo.
- No depender de `ddl-auto=update` en entornos compartidos o producción.
- Definir restricciones e índices en la base de datos además de validar en la aplicación.
- Usar claves foráneas cuando la propiedad y los límites de datos lo permitan.
- Definir estrategia de auditoría cuando el negocio lo requiera.
- Guardar fechas de negocio con tipos adecuados y una política consistente de zona horaria; normalmente persistir instantes en UTC.
- Usar `BigDecimal` para valores monetarios, nunca `float` o `double`.

---

## 8. CQRS: separación de escritura y lectura

### 8.1. Qué significa en este proyecto

CQRS separa el modelo/proceso que modifica el estado del modelo/proceso que consulta información. No implica obligatoriamente:

- Dos bases de datos.
- Microservicios separados.
- Event Sourcing.
- RabbitMQ para cada operación.
- Una arquitectura distribuida.

**Decisión inicial:** CQRS lógico dentro del mismo servicio y, por defecto, sobre la misma base de datos.

### 8.2. Commands

Un Command expresa una intención de cambio:

- `CreateCourseCommand`
- `PublishCourseCommand`
- `EnrollStudentCommand`
- `SubmitAssignmentCommand`

Características:

- Puede producir cambios de estado.
- Ejecuta las reglas del dominio.
- Normalmente se procesa en una transacción.
- Devuelve un identificador o resultado necesario para continuar, no necesariamente la entidad completa.

### 8.3. Queries

Una Query expresa una intención de lectura:

- `GetCourseByIdQuery`
- `SearchCoursesQuery`
- `GetStudentProgressQuery`
- `GetCourseStatisticsQuery`

Características:

- No modifica el estado del negocio.
- Puede devolver DTOs o proyecciones diseñadas para la pantalla o el consumidor.
- Puede utilizar SQL/JPQL optimizado sin reconstruir agregados completos, siempre que no se use para modificar el dominio.

### 8.4. Flujo de referencia

```text
ESCRITURA
HTTP Request
    -> Controller
    -> Command
    -> Command Handler / Use Case
    -> Aggregate Root
    -> Domain Repository (port)
    -> Persistence Adapter
    -> PostgreSQL

LECTURA
HTTP Request
    -> Controller
    -> Query
    -> Query Handler
    -> Read Repository / Query Adapter
    -> Projection / DTO
    -> HTTP Response
```

### 8.5. Cuándo aplicar CQRS

Aplicarlo cuando:

- Las necesidades de lectura y escritura sean diferentes.
- Las consultas requieran proyecciones específicas.
- Existan listados, reportes o paneles con joins y agregaciones complejas.
- Se quiera evitar cargar agregados completos para mostrar información resumida.

No aplicarlo cuando una operación CRUD sencilla se resuelve claramente sin separar componentes. La separación debe aportar claridad, rendimiento o evolución independiente.

### 8.6. Consistencia

Si lectura y escritura usan la misma base de datos y la misma transacción, normalmente se puede leer el cambio inmediatamente después del commit.

Si en el futuro se introducen proyecciones asíncronas, réplicas o bases separadas, documentar la consistencia eventual, los retrasos posibles, la reconstrucción de proyecciones y la recuperación ante fallos.

---

## 9. Patrones de diseño: catálogo y criterios

Los patrones son herramientas, no requisitos. Elegirlos según el problema concreto.

| Patrón | Usarlo cuando | Ejemplo posible en LMS |
|---|---|---|
| Repository | Se necesita abstraer persistencia de agregados | `CourseRepository` |
| Factory | La creación del objeto tiene reglas o pasos relevantes | `CourseFactory` |
| Strategy | Existen algoritmos intercambiables | `GradingStrategy` |
| Specification | Hay reglas de selección/validación combinables | Elegibilidad para inscripción |
| Adapter | Se integra una tecnología o proveedor externo | `S3StorageAdapter` |
| Domain Events / Observer | Otros componentes reaccionan a un hecho del negocio | `StudentEnrolled` |
| Decorator | Se agrega comportamiento alrededor de un componente | Métricas o auditoría de un handler |
| Chain of Responsibility | Varias validaciones o procesadores se ejecutan en secuencia | Validaciones de inscripción |
| Builder | Construcción compleja de objetos, especialmente en tests | Fixtures de cursos |
| State | El comportamiento cambia según estados válidos | Ciclo de vida de una evaluación |

### Reglas para elegir

- **Strategy:** preferirla a condicionales extensos cuando las variantes son reales y estables.
- **Factory:** no crear una fábrica si un constructor o método estático simple es suficiente.
- **Specification:** usarla cuando las reglas sean reutilizables/componibles; no convertir cada `if` en una clase.
- **Adapter:** usarla en límites con infraestructura o proveedores externos.
- **Events:** evitar acoplar módulos mediante llamadas directas cuando el hecho de negocio deba notificarse; no usar eventos para ocultar flujos difíciles de seguir.
- **Chain of Responsibility:** útil cuando la cadena de pasos es variable o extensible; para tres validaciones fijas puede bastar un método claro.
- **Builder:** especialmente útil para fixtures de pruebas; no es obligatorio en cada clase.

Evitar patrones cosméticos, jerarquías innecesarias y abstracciones que no aporten una ventaja verificable.

---

## 10. API REST y presentación

### 10.1. Controladores

Los controladores deben ser delgados:

- Recibir y validar el contrato HTTP.
- Convertir Request a Command/Query.
- Invocar el caso de uso.
- Convertir el resultado a Response.
- Definir el código HTTP apropiado.

No deben contener reglas de negocio, consultas JPA complejas ni transacciones extensas.

### 10.2. Convenciones REST

- Usar sustantivos para recursos: `/courses`, `/students`.
- Usar métodos HTTP según semántica: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.
- Versionar la API cuando se requiera compatibilidad: `/api/v1/...`.
- Usar paginación y filtros para colecciones potencialmente grandes.
- Definir contratos y errores consistentes.
- No incluir verbos en cada ruta si la acción se representa correctamente mediante HTTP; para acciones de dominio específicas, acordar una convención consistente.

### 10.3. DTOs y mappers

Mantener separados:

- `Request`: contrato de entrada HTTP.
- `Command`: intención de escritura.
- `Query`: intención de lectura.
- Modelo de dominio: reglas y comportamiento.
- Entidad JPA: persistencia.
- `Response`: contrato de salida.
- Projection/View: lectura optimizada.

MapStruct puede utilizarse para conversiones repetitivas. Los mappers no deben contener lógica de negocio ni decidir si una operación está permitida.

### 10.4. Validación

- Validar formato, obligatoriedad y límites de entrada en Presentation mediante Jakarta Bean Validation.
- Validar invariantes del negocio dentro del dominio.
- Validar autorización en el servidor para cada operación protegida.
- No confiar en que el frontend haya validado los datos.

---

## 11. Transacciones, errores e idempotencia

### 11.1. Transacciones

- Definir la frontera transaccional en el caso de uso/handler de escritura.
- Usar `@Transactional` de forma explícita y con alcance pequeño.
- Usar `readOnly = true` en consultas cuando sea apropiado para la tecnología utilizada.
- No mantener transacciones abiertas mientras se realizan llamadas HTTP, se envían correos o se espera a otros servicios.
- Recordar las limitaciones de los proxies de Spring: la auto-invocación de métodos no activa por sí sola el comportamiento transaccional esperado.
- Definir qué sucede si una operación abarca varios agregados o sistemas.

### 11.2. Manejo de errores

- Usar excepciones de dominio para condiciones del negocio.
- Traducirlas a respuestas HTTP en un manejador central (`@RestControllerAdvice`).
- No devolver trazas, SQL, secretos ni detalles internos al cliente.
- Utilizar un formato consistente, preferentemente `ProblemDetail` (RFC 9457).
- Registrar el error con un identificador de correlación para diagnóstico.

Ejemplo de respuesta:

```json
{
  "type": "about:blank",
  "title": "Course not found",
  "status": 404,
  "detail": "The requested course does not exist."
}
```

### 11.3. Idempotencia

Para operaciones que pueden repetirse por reintentos de clientes o mensajería (por ejemplo, pagos, inscripciones o recepción de webhooks), definir una estrategia de idempotencia. No asumir que un mensaje o una petición llegará exactamente una vez.

---

## 12. Seguridad

La seguridad debe ser transversal.

- Utilizar Spring Security.
- Aplicar autenticación y autorización en el backend.
- Definir roles y permisos según necesidades del negocio; no confiar únicamente en roles visibles en el frontend.
- Evaluar autorización por recurso y contexto, no solo por endpoint.
- Almacenar contraseñas mediante algoritmos de hash adecuados, nunca cifrado reversible ni texto plano.
- Gestionar secretos mediante variables/secret managers; nunca versionarlos.
- Validar tamaño, tipo y permisos de archivos subidos.
- Limitar peticiones y proteger endpoints sensibles.
- Configurar CORS de forma explícita.
- Usar HTTPS en entornos desplegados.
- No registrar tokens, contraseñas ni información personal innecesaria.
- Mantener dependencias actualizadas y escanear vulnerabilidades.
- Aplicar el principio de mínimo privilegio a usuarios de base de datos y servicios.

La autorización de un estudiante, profesor o administrador debe verificarse en el servidor según la relación real con el curso, actividad o recurso.

---

## 13. Rendimiento y escalabilidad

No optimizar por intuición. Medir, identificar el cuello de botella y corregirlo.

### 13.1. Persistencia y consultas

- Evitar el problema N+1.
- Evitar `FetchType.EAGER` como solución general.
- Elegir `LAZY` y estrategias de carga explícitas según el caso.
- Usar DTO projections para lecturas específicas.
- Paginar listados grandes.
- Crear índices a partir de consultas y mediciones reales.
- Seleccionar solo las columnas necesarias.
- Evitar cargar colecciones completas cuando solo se necesita un conteo o resumen.
- Revisar planes de ejecución de consultas críticas.

### 13.2. Caché

Usar caché únicamente cuando exista una necesidad demostrada.

Antes de incorporar Redis o una caché distribuida, definir:

- Qué dato se almacena.
- Tiempo de vida.
- Clave y alcance.
- Estrategia de invalidación.
- Comportamiento ante datos obsoletos.
- Qué sucede si la caché no está disponible.

La caché no debe convertirse en la fuente de verdad del negocio.

### 13.3. Procesamiento asíncrono

Usar procesamiento asíncrono para trabajos que no necesitan bloquear la respuesta HTTP, por ejemplo:

- Envío de notificaciones.
- Procesamiento de archivos.
- Generación de reportes.
- Procesos masivos.
- Integraciones externas.

RabbitMQ puede ser una opción para mensajería entre componentes o servicios cuando exista una necesidad real. Definir reintentos, dead-letter queues, idempotencia, observabilidad y versionado de mensajes.

---

## 14. Pruebas y calidad

### 14.1. Tipos de pruebas

| Tipo | Qué verifica | Herramientas posibles |
|---|---|---|
| Unitarias | Reglas de dominio y lógica aislada | JUnit 5, AssertJ |
| Aplicación | Orquestación de casos de uso | JUnit 5, Mockito |
| Integración | Persistencia, HTTP y adaptadores reales | Spring Boot Test, Testcontainers |
| Contrato | Compatibilidad entre consumidores y proveedores | Herramienta según integración |
| Arquitectura | Límites y dependencias entre paquetes | ArchUnit, Spring Modulith |
| Seguridad | Autenticación, autorización y accesos indebidos | Spring Security Test |

### 14.2. Reglas

- Probar reglas de negocio sin levantar todo Spring cuando sea posible.
- Usar mocks para dependencias externas en pruebas unitarias, no para simular toda la aplicación.
- Usar Testcontainers para verificar integración con PostgreSQL u otras dependencias reales.
- Probar escenarios exitosos, errores y límites.
- No depender del orden de ejecución de pruebas.
- Mantener datos de prueba legibles y reproducibles.
- Las pruebas deben validar comportamiento, no detalles internos irrelevantes.

### 14.3. Calidad automática

Incorporar al pipeline:

- Compilación.
- Pruebas unitarias e integración.
- Análisis estático.
- Análisis de dependencias y vulnerabilidades.
- Verificación de arquitectura.
- Cobertura como indicador, no como objetivo aislado.

SonarQube/SonarCloud y Semgrep pueden complementar el análisis. Deben configurarse para evitar ruido y establecer políticas de revisión.

---

## 15. Stack tecnológico de referencia

La selección final de versiones debe hacerse al iniciar el repositorio, comprobando compatibilidad y soporte oficial.

| Área | Opción de referencia | Criterio |
|---|---|---|
| Lenguaje | Java LTS soportado por la versión elegida de Spring Boot | Compatibilidad y soporte |
| Framework | Spring Boot | Plataforma principal |
| Construcción | Maven o Gradle | Elegir uno y estandarizar |
| API | Spring MVC / REST | API HTTP |
| Validación | Jakarta Bean Validation | Contratos de entrada |
| Seguridad | Spring Security | Autenticación y autorización |
| Persistencia | Spring Data JPA + Hibernate | Persistencia transaccional |
| Base de datos | PostgreSQL | Persistencia relacional |
| Migraciones | Flyway o Liquibase | Esquema versionado |
| Mapeo | MapStruct | Mapeo entre modelos |
| Documentación API | OpenAPI | Contratos HTTP |
| Pruebas | JUnit 5, AssertJ, Mockito | Pruebas automatizadas |
| Integración | Testcontainers | Dependencias reales en tests |
| Arquitectura | ArchUnit y/o Spring Modulith | Límites modulares |
| Mensajería | RabbitMQ, si se justifica | Comunicación asíncrona |
| Caché | Redis, si se justifica | Caché distribuida |
| Archivos | Almacenamiento compatible con S3, por ejemplo MinIO | Recursos y adjuntos |
| Observabilidad | Actuator, Micrometer y backend de métricas/logs | Salud y diagnóstico |

No incorporar todas las dependencias desde el primer commit. Agregar cada componente cuando el proyecto lo necesite.

---

## 16. Observabilidad y operación

- Usar logs estructurados y niveles apropiados.
- Incluir identificadores de correlación para seguir peticiones y procesos.
- Exponer health checks mediante Spring Boot Actuator con endpoints protegidos.
- Medir latencia, tasa de errores y saturación.
- Evitar registrar información sensible.
- Propagar contexto de trazas en llamadas entre servicios cuando corresponda.
- Definir alertas sobre indicadores accionables.
- Separar configuración por ambiente.
- Mantener imágenes de contenedor reproducibles y ejecutar procesos con usuario no privilegiado cuando sea posible.

---

## 17. Configuración y gestión de dependencias

- Mantener configuración externa al código.
- Separar perfiles locales, pruebas y despliegue.
- No almacenar credenciales en `application.yml` versionado.
- Fijar versiones mediante el mecanismo de gestión de dependencias del proyecto.
- Revisar compatibilidad antes de actualizar Spring Boot, Java o librerías principales.
- Evitar dependencias duplicadas o que resuelvan el mismo problema.
- Documentar dependencias de infraestructura y cómo ejecutar el entorno local.
- Usar Docker Compose para facilitar el entorno de desarrollo cuando sea conveniente.

---

## 18. Documentación y decisiones arquitectónicas

### 18.1. Documentación mínima por módulo

Cada módulo debe documentar:

- Responsabilidad y alcance.
- Términos del dominio.
- Aggregate Roots y sus invariantes.
- Casos de uso principales.
- Contratos de entrada y salida.
- Dependencias con otros módulos.
- Eventos que publica o consume.
- Consideraciones de seguridad y consistencia.

### 18.2. ADR (Architecture Decision Records)

Registrar decisiones importantes, por ejemplo:

- Por qué se eligió PostgreSQL.
- Por qué se mantiene un monolito modular o se extrae un servicio.
- Por qué se utiliza CQRS en un módulo.
- Cómo se almacenan archivos.
- Cómo se maneja la autenticación.
- Cómo se garantiza la publicación de eventos.

Formato recomendado:

```text
docs/
└── architecture/
    ├── adr/
    │   ├── ADR-001-modular-monolith.md
    │   ├── ADR-002-database-postgresql.md
    │   └── ADR-003-cqrs-policy.md
    └── diagrams/
```

Cada ADR debe contener: estado, contexto, alternativas, decisión, consecuencias y fecha.

---

## 19. Reglas que no deben negociarse

1. El dominio no depende de Spring, JPA, HTTP ni infraestructura.
2. Los controladores no contienen reglas de negocio.
3. No se exponen entidades JPA ni agregados directamente por la API.
4. Las reglas de negocio viven en el dominio.
5. Los casos de uso coordinan las operaciones.
6. Los repositorios de dominio representan persistencia de agregados, no CRUD universal de tablas.
7. Las consultas complejas pueden usar modelos de lectura específicos.
8. CQRS no obliga a separar bases de datos ni servicios.
9. Los módulos no acceden a las clases internas de otros módulos.
10. No se crean microservicios sin una justificación operativa o de negocio.
11. Las migraciones de base de datos se versionan.
12. Las operaciones sensibles verifican autorización en el backend.
13. Los errores tienen un contrato consistente y no filtran detalles internos.
14. Las decisiones arquitectónicas relevantes se documentan en ADR.
15. Las reglas de arquitectura críticas se verifican automáticamente.

---

## 20. Checklist para revisar un módulo o funcionalidad

### Diseño

- [ ] ¿La funcionalidad pertenece a un módulo de negocio definido?
- [ ] ¿Se entiende el lenguaje del dominio?
- [ ] ¿Están identificadas las invariantes?
- [ ] ¿Los límites de los agregados son razonables?
- [ ] ¿Se evita acoplar módulos mediante clases internas?

### Implementación

- [ ] ¿El controlador solo adapta HTTP?
- [ ] ¿Existe un caso de uso claro?
- [ ] ¿Las reglas están en el dominio?
- [ ] ¿Las dependencias apuntan hacia el interior?
- [ ] ¿Se separan Request, Command, Domain, JPA y Response?
- [ ] ¿Los patrones utilizados resuelven una necesidad real?

### Datos y rendimiento

- [ ] ¿La transacción tiene un alcance definido?
- [ ] ¿Las consultas cargan solo los datos necesarios?
- [ ] ¿Se evita N+1?
- [ ] ¿Hay paginación donde corresponde?
- [ ] ¿Los cambios de esquema tienen migración?
- [ ] ¿Se definió consistencia e idempotencia cuando aplica?

### Seguridad y calidad

- [ ] ¿Se verifica autorización en backend?
- [ ] ¿Se validan entradas y reglas de negocio?
- [ ] ¿Se evitan secretos e información sensible en logs?
- [ ] ¿Hay pruebas unitarias y de integración adecuadas?
- [ ] ¿Se verifican los límites arquitectónicos?
- [ ] ¿Se documentaron las decisiones relevantes?

---

## 21. Decisiones pendientes antes de iniciar el desarrollo

Este estándar fija una dirección, pero todavía deben resolverse mediante análisis y ADR:

1. Versión concreta de Java y Spring Boot, según soporte vigente.
2. Maven o Gradle.
3. Límites definitivos de los bounded contexts.
4. Monolito modular inicial y criterios de extracción.
5. Modelo de identidad, roles, permisos y alcance por curso.
6. Estrategia de archivos y almacenamiento.
7. Necesidades reales de mensajería y procesos asíncronos.
8. Consultas de lectura que justifiquen proyecciones CQRS.
9. Requisitos de auditoría, retención y trazabilidad.
10. Requisitos no funcionales: disponibilidad, concurrencia, tiempos de respuesta y recuperación.

No decidir estas cuestiones por moda tecnológica. Deben derivarse de requisitos funcionales, no funcionales y restricciones reales.

---

## 22. Referencias oficiales

- Spring Boot: https://docs.spring.io/spring-boot/
- Spring Modulith: https://spring.io/projects/spring-modulith
- Spring Data JPA: https://docs.spring.io/spring-data/jpa/reference/
- Spring Security: https://docs.spring.io/spring-security/reference/
- Hibernate ORM: https://hibernate.org/orm/documentation/
- PostgreSQL: https://www.postgresql.org/docs/
- ArchUnit: https://www.archunit.org/userguide/html/000_Index.html
- MapStruct: https://mapstruct.org/documentation/stable/reference/html/
- Testcontainers: https://testcontainers.com/
- OpenAPI Specification: https://spec.openapis.org/oas/latest.html
- RFC 9457 — Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457

---

**Criterio rector:** construir un backend modular, testeable y seguro, donde el dominio dirija el diseño. Utilizar Spring Boot y sus herramientas para resolver necesidades técnicas, no para definir las reglas del negocio. La arquitectura debe permitir que la plataforma crezca sin obligarnos a asumir desde el inicio la complejidad de una arquitectura distribuida.
