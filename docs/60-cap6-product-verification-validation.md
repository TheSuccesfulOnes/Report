# Capítulo VI: Product Verification & Validation

Este capítulo reúne pruebas del backend y de la aplicación web, escenarios de aceptación vinculados con las historias del Capítulo III y capturas de la interfaz móvil. El backend usa Java 21, Spring Boot 3.5.5, JUnit 5, Mockito y Cucumber; la aplicación web usa React, TypeScript, Vitest y Playwright.

## 6.1. Testing Suites & Validation

La corrida integral realizada para esta revisión ejecutó el backend con Temurin Java 21 y Maven 3.9.11 el 08/11/2026. El proceso terminó correctamente con **967 pruebas, 0 fallas, 0 errores y 0 omitidas**. Los otros registros que figuran en la tabla corresponden a ejecuciones anteriores y se conservan como tales, sin sumarlos ni presentarlos como el resultado actual.

| Producto/evidencia | Fuente | Resultado que declara |
| :--- | :--- | :--- |
| Backend, corrida integral de esta revisión | Maven 3.9.11; Temurin Java 21; copia local conectada | 967 pruebas; 0 fallas, 0 errores y 0 omitidas; BUILD SUCCESS (08/11/2026). |
| Backend, ejecución documentada anterior | Backend-SafeSpace/TESTING.md | 960 casos en 60 suites; 488 unitarios y 472 de integración local; 0 fallas, errores u omitidos. |
| Backend, inventario JSON anterior | src/test/resources/validation-inventory.json | 966 casos en 60 suites; 0 fallas, errores u omitidos. |
| Backend, captura anterior de GitHub Actions | backend-ci-summary.png | 958 pruebas aprobadas en una ejecución identificada en la captura como 06/10/2026. |
| Frontend web, pruebas unitarias e integración local | Frontend-Web-SafeSpace/TESTING.md | 494 casos aprobados: 489 Vitest y 5 casos Node conservados. |
| Frontend web, ejecución local de Vitest | `npm run test:validation`, copia conectada | 489 pruebas aprobadas, 0 fallas; ejecución del 25/11/2026. |
| Frontend web, pruebas de sistema con Playwright | playwright-report-summary-current.png | 6 casos aprobados; 0 fallidos, inestables u omitidos. |
| Frontend web, capturas heurísticas automatizadas | `tests/e2e/heuristic-review.spec.ts` | 2 pruebas aprobadas en Chromium local; datos de API sintéticos, ejecución del 25/11/2026. |
| Integración continua del frontend | Frontend-Web-SafeSpace/.github/workflows/ci.yml; ejecución de GitHub Actions | `Frontend CI` se ejecutó al recibir un `push` en `master`; job `validate` exitoso en 1 min 14 s. GitHub reportó una advertencia no bloqueante por acciones que usan Node.js 20. |

La corrida integral del backend y las pruebas locales del frontend se documentan según sus fuentes y fechas. Los artefactos históricos del backend declaran 960, 966 y 958 casos, respectivamente; reflejan versiones o ejecuciones distintas del total actual. El frontend informa 494 casos en `TESTING.md`; las dos pruebas nuevas de captura heurística de Playwright pasaron localmente con respuestas de API sintéticas. Además, `Frontend CI` completó correctamente su job `validate` en GitHub Actions tras un `push` a `master`; la captura registra el resultado y una advertencia no bloqueante sobre el runtime Node.js 20 de algunas acciones.

![Ejecución exitosa de Frontend CI en GitHub Actions, con el job validate aprobado](../assets/images/cap7/evidence/frontend-ci-success.png)

![Ejecución previa del job de pruebas del backend en GitHub Actions: 958 pruebas aprobadas](../assets/images/cap6/backend-ci-summary.png)

### 6.1.1. Core Entities Unit Tests

Las suites unitarias se organizan por entidad y comportamiento. Cada caso indica qué comprueba y muestra el resultado de su ejecución.

#### Registro e inicio de sesión — AuthServiceTest (US01–US02)

Ubicación: `src/test/java/com/experimentos/backend/authentication/application/AuthServiceTest.java`.

Verifica el registro de empleados, la codificación de contraseñas y el rechazo de contraseñas no coincidentes, débiles o de credenciales inválidas. La corrida integral de esta revisión registró **12 pruebas aprobadas, 0 fallas y 0 errores** en esta suite. La captura individual que acompaña el ejemplo corresponde a una ejecución anterior de 11 pruebas.

![Ejecución anterior de AuthServiceTest: 11 pruebas aprobadas](../assets/images/cap6/unit-tests/auth-service-test.png)

#### Registro diario y resumen de ánimo — MoodServiceTest (US06–US07)

Ubicación: `src/test/java/com/experimentos/backend/mood/application/MoodServiceTest.java`.

Comprueba el registro diario único, el rechazo de registros duplicados y el cálculo del resumen anónimo según la fecha de negocio. La ejecución individual terminó con **4 pruebas aprobadas, 0 fallas y 0 errores**.

![Ejecución de MoodServiceTest: 4 pruebas aprobadas](../assets/images/cap6/unit-tests/mood-service-test.png)

#### Consulta y respuesta a encuestas — SurveyServiceTest (US08–US09)

Ubicación: `src/test/java/com/experimentos/backend/survey/application/SurveyServiceTest.java`.

Comprueba el indicador de respuesta del usuario, la prevención de respuestas duplicadas y la publicación anónima de la respuesta como comentario raíz. La ejecución individual terminó con **3 pruebas aprobadas, 0 fallas y 0 errores**.

![Ejecución de SurveyServiceTest: 3 pruebas aprobadas](../assets/images/cap6/unit-tests/survey-service-test.png)

Fragmento representativo de la prueba que impide guardar una segunda respuesta:

```java
assertThatThrownBy(
        () -> service().answer(10L, new SurveyDtos.AnswerRequest("A second answer")))
    .isInstanceOf(IllegalArgumentException.class)
    .hasMessage("Survey has already been answered");
verify(answers, never()).save(any());
verify(comments, never()).save(any());
```

Fuente: `src/test/java/com/experimentos/backend/survey/application/SurveyServiceTest.java`.

#### Privacidad de reportes anónimos — ReportServiceTest (US17–US18)

Ubicación: `src/test/java/com/experimentos/backend/report/application/ReportServiceTest.java`.

Comprueba que la respuesta de la API omita el nombre del remitente cuando el reporte está marcado como anónimo. La prueba también conserva una referencia interna a la cuenta del empleado; por ello verifica el ocultamiento del nombre en la respuesta, pero no el anonimato de los datos almacenados. Esta diferencia se describe en el hallazgo SEC-01 de 6.2.1.2. La ejecución individual terminó con **1 prueba aprobada, 0 fallas y 0 errores**.

![Ejecución de ReportServiceTest: 1 prueba aprobada](../assets/images/cap6/unit-tests/report-service-test.png)

Fragmento representativo de las aserciones de privacidad y propiedad del reporte:

```java
assertThat(created.reporterDisplayName()).isNull();
assertThat(ReflectionTestUtils.getField(saved, "user")).isSameAs(employee);
```

Fuente: `src/test/java/com/experimentos/backend/report/application/ReportServiceTest.java`.

**Resultado de las cuatro suites en la corrida integral actual: 20 pruebas aprobadas, 0 fallas y 0 errores.** Las capturas individuales se conservan como ejemplos de ejecución; en `AuthServiceTest` la imagen corresponde a una corrida previa con 11 casos.

### 6.1.2. Core Integration Tests

Las pruebas de integración componen módulos en un entorno local para comprobar su comunicación. El inventario del backend clasifica **472 ejecuciones como integración local**. Las suites de esta sección son una muestra representativa de seguridad HTTP, validación de solicitudes, servicios, persistencia y adaptadores externos. Cuando una suite mezcla unitarias e integración, se indica el desglose del inventario; la captura corresponde a la ejecución completa de esa clase.

#### Seguridad de controladores y rutas protegidas

Estas cinco suites usan `MockMvc` y la cadena real de Spring Security/JWT para probar acceso HTTP, roles permitidos, tokens ausentes o inválidos, cuentas deshabilitadas/eliminadas y ausencia de sesión de servidor. Los servicios y el repositorio de usuarios son dobles locales; no se consulta infraestructura desplegada. Cada suite contiene 20 escenarios; juntas aportan **100 casos de integración**.

| Suite | Ruta protegida | Qué comprueba |
| :--- | :--- | :--- |
| `ActivityControllerSecurityTest` | `/api/v1/activities/managed` | Acceso autorizado a actividades administradas y rechazo de identidades/tokens no válidos. |
| `MoodControllerSecurityTest` | `/api/v1/mood/summary` | Protección del resumen de ánimo frente a roles, cuentas y tokens no autorizados. |
| `AiChatControllerSecurityTest` | `/api/v1/ai/conversations` | Control de autenticación y autorización del endpoint de conversaciones. |
| `SurveyControllerSecurityTest` | `/api/v1/surveys/managed` | Control de acceso a la consulta administrativa de encuestas. |
| `ReportControllerSecurityTest` | `/api/v1/reports` | Protección de la consulta de reportes y validación de la identidad vigente. |

Ubicación de las clases: `src/test/java/com/experimentos/backend/validation/`.

![ActivityControllerSecurityTest: 20 pruebas aprobadas](../assets/images/cap6/integration-tests/activity-controller-security-test.png)

![MoodControllerSecurityTest: 20 pruebas aprobadas](../assets/images/cap6/integration-tests/mood-controller-security-test.png)

![AiChatControllerSecurityTest: 20 pruebas aprobadas](../assets/images/cap6/integration-tests/ai-chat-controller-security-test.png)

![SurveyControllerSecurityTest: 20 pruebas aprobadas](../assets/images/cap6/integration-tests/survey-controller-security-test.png)

![ReportControllerSecurityTest: 20 pruebas aprobadas](../assets/images/cap6/integration-tests/report-controller-security-test.png)

#### Contrato HTTP y reglas del servicio de encuestas

`SurveyDtosValidationTest` prueba solicitudes de creación y respuesta a encuestas: campos obligatorios, valores en blanco, límites de longitud, tipos admitidos y payloads válidos. Combina validación/decodificación HTTP con validaciones unitarias; su desglose es **20 casos (10 unitarios y 10 de integración)**.

`SurveyServiceValidationTest` protege el ciclo de respuesta: encuesta inexistente, no publicada o cerrada, permisos, respuestas vacías/duplicadas, persistencia de respuesta y comentario anónimo, y compensación si falla una escritura. La suite contiene **20 casos (12 unitarios y 8 de integración HTTP)**.

Ambas clases están en `src/test/java/com/experimentos/backend/validation/`.

![SurveyDtosValidationTest: 20 pruebas aprobadas](../assets/images/cap6/integration-tests/survey-dtos-validation-test.png)

![SurveyServiceValidationTest: 20 pruebas aprobadas](../assets/images/cap6/integration-tests/survey-service-validation-test.png)

#### Persistencia Firestore y claves compuestas

`FirestoreValidationTest` verifica la traducción de entidades a documentos y su hidratación, la protección de hashes de contraseña en entidades relacionadas y el manejo de lecturas/escrituras fallidas. Usa Firestore simulado: **20 casos, 12 unitarios y 8 de integración local**; no conecta con una base desplegada.

`CompositeIdRepositoryTest` comprueba que los repositorios de votos de actividad y likes de comentarios usen el identificador compuesto correcto al eliminar documentos. Son **2 pruebas de integración local** con el SDK de Firestore simulado.

Ubicaciones: `src/test/java/com/experimentos/backend/validation/FirestoreValidationTest.java` y `src/test/java/com/experimentos/backend/shared/infrastructure/firebase/repositories/CompositeIdRepositoryTest.java`.

![FirestoreValidationTest: 20 pruebas aprobadas](../assets/images/cap6/integration-tests/firestore-validation-test.png)

![CompositeIdRepositoryTest: 2 pruebas aprobadas](../assets/images/cap6/integration-tests/composite-id-repository-test.png)

#### Adaptador HTTP del proveedor de IA

`GeminiAiAdapterValidationTest` verifica la solicitud REST del adaptador —URL, método, cabecera y contenido— y el tratamiento de respuestas vacías o malformadas, errores HTTP 429 y fallas de transporte. `MockRestServiceServer` intercepta las llamadas, por lo que no se contacta a Gemini. La suite mostrada contiene **20 casos (2 unitarios y 18 de integración local)**.

Ubicación: `src/test/java/com/experimentos/backend/validation/GeminiAiAdapterValidationTest.java`.

![GeminiAiAdapterValidationTest: 20 pruebas aprobadas; incluye escenarios unitarios y de integración](../assets/images/cap6/integration-tests/gemini-ai-adapter-validation-test.png)

Fragmento del contrato común: crea solicitudes HTTP con `MockMvc`, aplica la cadena de filtros de seguridad y comprueba la respuesta y el carácter stateless de la API.

```java
var result = MockMvcBuilders.webAppContextSetup(context)
        .addFilters(chain)
        .build()
        .perform(request)
        .andReturn();

assertThat(result.getResponse().getStatus()).isEqualTo(expected);
assertThat(result.getRequest().getSession(false)).isNull();
```

Fuente: `src/test/java/com/experimentos/backend/validation/ControllerSecurityContract.java`.

En conjunto, las suites de seguridad mostradas registran **100 pruebas aprobadas**. Las demás capturas muestran ejecuciones completas de suites mixtas o de integración local, con sus conteos separados arriba. Esta evidencia no se presenta como prueba end-to-end ni como conexión a servicios externos desplegados.

### 6.1.3. Core Behavior-Driven Development

Se implementó BDD con **Cucumber JVM 7.20.1**. Cuatro archivos `.feature` expresan criterios de aceptación ejecutables para flujos del producto: respuesta de encuestas, registro diario de ánimo, votación de actividades semanales y privacidad de reportes. Cada escenario se ejecuta como una prueba dinámica de JUnit 5 a través del controlador y el servicio correspondientes, usando `MockMvc` y repositorios simulados. Esto valida el comportamiento HTTP y de aplicación localmente; no se presenta como prueba end-to-end ni como conexión a Firestore.

La suite BDD contiene **8 escenarios y 33 pasos aprobados** en la ejecución documentada. Los pasos se encuentran en clases Java separadas por flujo bajo `src/test/java/com/experimentos/backend/validation/bdd/`; `CoreBehaviorBddTest.java` ejecuta los escenarios de `src/test/resources/features/`. Esta cifra describe los escenarios BDD y no resuelve la discrepancia de totales Maven registrada en la tabla inicial. Los archivos BDD aparecen como cambios locales sin confirmar en el repositorio conectado; su resultado no se atribuye a una ejecución del workflow remoto.

#### Respuesta a encuestas — `survey-answer.feature`

```gherkin
Feature: Answer a weekly wellbeing survey
  Employees can submit one response to an open survey.

  Scenario: An employee submits a response successfully
    Given a published weekly survey is available to an employee
    When the employee submits the response "The app feels clear"
    Then the API responds with HTTP status 200
    And the answer and its root comment are persisted

  Scenario: An employee cannot submit a duplicate response
    Given a published weekly survey is available to an employee
    And the employee has already answered this survey
    When the employee submits the response "The app feels clear"
    Then the API responds with HTTP status 400
    And no additional answer or comment is persisted
```

![Captura en IntelliJ del archivo survey-answer.feature y sus dos escenarios](../assets/images/cap6/bdd/bdd-feature-survey-answer.png)

#### Registro de ánimo diario — `mood-check-in.feature`

```gherkin
Feature: Daily mood check-in
  Employees can record how they feel once per business day.

  Scenario: An employee records today's mood
    Given the employee has not recorded a mood today
    When the employee submits the mood "GOOD"
    Then the mood API confirms the submission with HTTP status 200
    And the mood is stored for the current business date

  Scenario: An employee cannot submit a second mood on the same day
    Given the employee has already recorded a mood today
    When the employee submits the mood "VERY_GOOD"
    Then the mood API confirms the submission with HTTP status 400
    And no mood entry is saved
```

![Captura en IntelliJ del archivo mood-check-in.feature y sus dos escenarios](../assets/images/cap6/bdd/bdd-feature-mood-check-in.png)

#### Votación de actividades — `activity-voting.feature`

```gherkin
Feature: Vote on a weekly team activity
  Employees can select an option and change their vote while the activity is open.

  Scenario: An employee votes for an open activity option
    Given an employee has not voted on the open activity
    When the employee votes for "Yoga"
    Then the activity vote is accepted with HTTP status 200
    And the selected activity option is persisted

  Scenario: An employee can replace their activity vote
    Given an employee has already selected "Yoga" on the open activity
    When the employee votes for "Walk"
    Then the activity vote is accepted with HTTP status 200
    And the previous vote is replaced by the selected option
```

![Captura en IntelliJ del archivo activity-voting.feature y sus dos escenarios](../assets/images/cap6/bdd/bdd-feature-activity-voting.png)

#### Privacidad de reportes — `report-privacy.feature`

```gherkin
Feature: Protect identity when submitting a workplace report
  Employees may choose whether their identity is disclosed in a report.

  Scenario: An anonymous report hides the reporter's identity
    Given the employee chooses to submit the report anonymously
    When the employee submits a workplace report
    Then the report API confirms creation with HTTP status 200
    And the response does not disclose the reporter's identity

  Scenario: An identified report shows the reporter's name
    Given the employee chooses to submit the report with their identity
    When the employee submits a workplace report
    Then the report API confirms creation with HTTP status 200
    And the response includes the reporter's display name
```

![Captura en IntelliJ del archivo report-privacy.feature y sus dos escenarios](../assets/images/cap6/bdd/bdd-feature-report-privacy.png)

| Feature | Escenarios | Qué valida |
| :--- | ---: | :--- |
| `survey-answer.feature` | 2 | Envío válido y rechazo de respuesta duplicada; persiste respuesta y comentario raíz. |
| `mood-check-in.feature` | 2 | Registro del ánimo del día y rechazo de un segundo registro diario. |
| `activity-voting.feature` | 2 | Voto por una opción abierta y reemplazo del voto anterior. |
| `report-privacy.feature` | 2 | Creación de reportes anónimos e identificados y exposición de identidad según elección. |

En conjunto, los escenarios cubren resultados aceptados y rechazados, persistencia esperada y reglas de privacidad. Las capturas ubicadas junto a cada feature documentan los archivos Gherkin en el IDE; sus paneles inferiores muestran una ejecución previa de solo dos escenarios de encuestas y no se toman como evidencia de la suite ampliada.

#### Evidencia de ejecución

La ejecución de `CoreBehaviorBddTest` muestra los **8 escenarios aprobados** de las cuatro features.

![Ejecución en IntelliJ de CoreBehaviorBddTest: ocho escenarios aprobados](../assets/images/cap6/bdd/bdd-core-behavior-execution.png)

### 6.1.4. Core System Tests

#### Pruebas de sistema web con Playwright

Se ejecutaron seis recorridos de usuario en Chromium. Cada caso parte de una historia de usuario y verifica el flujo en la interfaz, la respuesta visible y la solicitud enviada a la API. La suite está en `Frontend-Web-SafeSpace/tests/e2e/core-system.spec.ts` y se ejecutó con `npm run test:e2e -- --workers=1`.

##### US06 — Registro diario de estado de ánimo

**User story.** Como usuario autenticado, quiero registrar mi estado de ánimo del día, para dejar constancia de mi percepción diaria de bienestar.

**Prueba ejecutada.** El empleado inicia sesión, selecciona “Muy bien” y la interfaz confirma el registro. La prueba verifica la solicitud `POST /api/v1/mood/today` con `mood: VERY_GOOD`.

**Resultado:** aprobada (1/1).

![Reporte de Playwright para US06: pasos de registro del ánimo aprobados](../assets/images/cap6/system-tests/playwright-us06-mood-result.png)

##### US07 — Resumen administrativo de estado de ánimo

**User story.** Como miembro de RR. HH. o administrador del sistema, quiero consultar la distribución diaria de estados de ánimo y la tasa de respuesta, para conocer el pulso general de los empleados.

**Prueba ejecutada.** Un usuario de RR. HH. inicia sesión y consulta un resumen con 8 respuestas, distribución de estados, 12 empleados activos y una tasa de respuesta del 67%; también se verifica la solicitud `GET /api/v1/mood/summary`. La interfaz muestra un 63% de respuestas positivas.

**Resultado:** aprobada (1/1).

![Reporte de Playwright para US07: consulta del resumen de ánimo de RR. HH. aprobada](../assets/images/cap6/system-tests/playwright-us07-hr-mood-summary-result.png)

##### US09 — Respuesta única a una encuesta

**User story.** Como usuario autenticado, quiero responder una encuesta publicada una sola vez, para aportar mi opinión sin duplicar mi participación.

**Prueba ejecutada.** El empleado responde una encuesta semanal publicada y la interfaz confirma “Respuesta registrada”. La prueba verifica `POST /api/v1/surveys/11/answers` y el texto enviado. Este escenario cubre el envío exitoso de una respuesta; no ejecuta un segundo envío para comprobar el rechazo de duplicados.

**Resultado:** aprobada (1/1).

![Reporte de Playwright para US09: pasos de respuesta a encuesta aprobados](../assets/images/cap6/system-tests/playwright-us09-survey-answer-result.png)

##### US10 — Gestión operativa de encuestas

**User story.** Como miembro de RR. HH. o administrador del sistema, quiero crear, consultar, publicar y cerrar encuestas, para administrar las preguntas de bienestar.

**Prueba ejecutada.** Un usuario de RR. HH. crea una encuesta semanal, verifica que aparezca como borrador y la publica; luego confirma el estado publicado. La prueba valida el payload enviado a `POST /api/v1/surveys` y la llamada a `POST /api/v1/surveys/44/publish`. Este caso cubre creación y publicación, pero no automatiza la consulta completa ni el cierre de una encuesta.

**Resultado:** aprobada (1/1).

![Reporte de Playwright para US10: creación y publicación de una encuesta por RR. HH. aprobadas](../assets/images/cap6/system-tests/playwright-us10-hr-survey-management-result.png)

##### US15 — Votación y cambio de voto

**User story.** Como usuario autenticado, quiero votar por una opción de una actividad abierta y poder cambiar mi voto, para participar en la decisión semanal.

**Prueba ejecutada.** El empleado elige una opción de una actividad abierta y la interfaz confirma el voto. La prueba verifica `POST /api/v1/activities/22/votes` con `option_id: 31`. Este escenario cubre el registro del voto inicial; no automatiza el cambio posterior de opción.

**Resultado:** aprobada (1/1).

![Reporte de Playwright para US15: pasos de votación aprobados](../assets/images/cap6/system-tests/playwright-us15-activity-vote-result.png)

##### US17 — Creación de reportes anónimos o identificados

**User story.** Como usuario autenticado, quiero enviar un reporte con categoría, título, descripción, prioridad y opción de anonimato, para comunicar una situación que requiere atención.

**Prueba ejecutada.** El empleado completa y envía un reporte anónimo. La interfaz confirma el envío; la prueba verifica que la opción anónima esté activa y que `POST /api/v1/reports` lleve `anonymous: true`. Este escenario cubre la variante anónima y no pretende validar la consulta de reportes propios (US18).

**Resultado:** aprobada (1/1).

![Reporte de Playwright para US17: pasos de envío anónimo aprobados](../assets/images/cap6/system-tests/playwright-us17-anonymous-report-result.png)

**Resultado de la ejecución.** Playwright reportó **6 pruebas aprobadas, 0 fallidas, 0 inestables y 0 omitidas**.

![Reporte de Playwright: seis pruebas aprobadas, ninguna fallida ni omitida](../assets/images/cap6/system-tests/playwright-report-summary-current.png)

**Alcance de las pruebas.** Durante estos recorridos, Playwright intercepta las solicitudes `/api/v1/` y utiliza respuestas definidas para cada escenario. Así se validan desde el navegador la navegación, los mensajes que ve el usuario y el método, endpoint y contenido de cada solicitud. La integración y las reglas de negocio del backend se comprueban por separado en las secciones 6.1.2 y 6.1.3. Estos seis casos cubren la aplicación web; las capturas móviles del Capítulo V documentan la interfaz móvil. La suite y su configuración están en el repositorio local del frontend; todavía no se han publicado en el remoto.

#### Evidencia visual complementaria del producto web, administrativo y móvil

La siguiente matriz relaciona escenarios de aceptación con capturas de las pantallas del producto. Las imágenes documentan el estado visual de cada pantalla; la ejecución automatizada queda registrada en los reportes de Playwright anteriores.

| Caso | Escenario de aceptación | Evidencia visual |
| :--- | :--- | :--- |
| SYS-01 | Crear cuenta e iniciar sesión | `../assets/images/cap5/web/frontend-web-register.png`; `frontend-web-login.png` |
| SYS-02 | Registrar el ánimo y consultar encuestas | `../assets/images/cap5/web/frontend-web-mood.png`; `frontend-web-surveys.png` |
| SYS-03 | Votar por una actividad semanal | `../assets/images/cap5/web/frontend-web-activities.png`; `../assets/images/cap5/mobile/mobile-activity-vote.png` |
| SYS-04 | Enviar y consultar un reporte desde la experiencia web | `../assets/images/cap5/web/frontend-web-report-form.png`; `frontend-web-my-reports.png` |
| SYS-05 | Revisar encuestas, comentarios, actividades y reportes en RR. HH. | `../assets/images/cap5/web/frontend-hr-management-surveys.png`; `frontend-hr-management-comments.png`; `frontend-hr-management-activities.png`; `frontend-hr-reports.png` |
| SYS-06 | Iniciar una conversación de orientación con IA | `../assets/images/cap5/web/frontend-web-ai-chat.png`; `../assets/images/cap5/mobile/mobile-ai-chat.png` |
| SYS-07 | Consultar perfil y preferencias de cuenta | `../assets/images/cap5/web/frontend-web-settings.png`; `../assets/images/cap5/mobile/mobile-profile.png`; `mobile-settings-es.png` |
| SYS-08 | Consultar la documentación OpenAPI de SafeSpace | `../assets/images/cap5/api/swagger-ui.png`; `../assets/images/cap5/api/auth-login.png` |

Los escenarios enlazan las historias del Capítulo III con las funciones mostradas en el Capítulo V. La suite automatizada aporta cobertura de reglas de negocio, mientras que las capturas sirven como evidencia complementaria de las interfaces.

## 6.2. Static Testing & Verification

Esta sección distingue las comprobaciones estáticas configuradas en los repositorios de los resultados ejecutados para esta revisión. Los comandos y resultados se indican por separado para no confundir disponibilidad de una herramienta con ejecución efectiva.

### 6.2.1. Static Code Analysis

#### 6.2.1.1. Coding Standards and Conventions

En el frontend web, `package.json` define los comandos `typecheck` (TypeScript), `lint` (oxlint) y `format:check` (Prettier) para revisar tipos, patrones de código y formato. En el backend se mantiene el workflow de Maven para ejecutar pruebas, pero en la configuración revisada no se identificó un analizador estático dedicado equivalente a Checkstyle, SpotBugs, PMD o Sonar. Las pruebas de Maven no se presentan como análisis estático.

| Componente | Herramienta o práctica identificada | Evidencia de configuración | Resultado de una corrida para este informe |
| :--- | :--- | :--- | :--- |
| Frontend web | TypeScript (`npm run typecheck`) | Script definido en `package.json` | Aprobado; sin errores de tipo. |
| Frontend web | oxlint (`npm run lint`) | Script definido en `package.json` | Aprobado; sin hallazgos de lint. |
| Frontend web | Prettier (`npm run format:check`) | Script definido en `package.json` | 37 archivos requieren ajuste de formato; no se modificaron durante esta revisión. |
| Backend | Apache Spotless 2.44.4 con Google Java Format AOSP 1.24.0 | Plugin configurado en `pom.xml` | `spotless:check` en Java 21: 172 archivos limpios; 1 archivo requiere ajuste de formato (`AuthServiceTest.java`). |

La corrida del backend se realizó sobre la copia local conectada al repositorio, con Java 21 y Maven 3.9.11. El control de Spotless detectó diferencias de formato de fin de línea en el archivo indicado; no se modificó durante esta revisión para conservar los cambios de trabajo existentes. La integración continua del backend ejecuta pruebas, pero el workflow no contiene una herramienta de análisis estático dedicada como SpotBugs, PMD o Sonar.

#### 6.2.1.2. Software Quality and Security

La revisión manual de seguridad examinó autenticación, autorización, configuración de secretos, CORS y el tratamiento de los reportes en el código del backend. No se encontró configurado un escáner SAST ni un análisis de dependencias con base de vulnerabilidades; por eso, esta revisión no certifica la ausencia de vulnerabilidades en bibliotecas transitivas.

| ID / severidad | Hallazgo y evidencia | Impacto y acción recomendada |
| :--- | :--- | :--- |
| SEC-01 / Alto | El modelo `Report` conserva una referencia al usuario incluso cuando `anonymous` es `true`. El adaptador de Firestore serializa un snapshot de la entidad relacionada; `ReportService` oculta `reporterDisplayName` en la respuesta HTTP, pero la identidad permanece asociada al documento almacenado. | La opción anónima oculta el nombre en la respuesta de la API, pero no elimina la asociación en Firestore. Revisar el modelo para que el almacenamiento no incluya identidad en reportes anónimos y añadir una prueba del documento persistido antes de describirlos como anónimos frente a quienes administran la base de datos. |
| SEC-02 / Medio | `application.yml` contiene una clave JWT conocida como valor de respaldo. Render declara `JWT_SECRET` generado para el servicio de producción, pero otros entornos podrían arrancar con la clave de desarrollo si no la reemplazan. | Mantener la clave local solo para desarrollo y exigir un secreto configurado fuera del perfil local; comprobar longitud y rotación en el proveedor. |

También se observaron controles favorables: contraseñas codificadas con BCrypt; API stateless con JWT; restricciones por rol en rutas administrativas y de orientación; lista explícita de orígenes CORS configurada por entorno; y la credencial de Firebase montada como secreto del servicio, no embebida en `render.yaml`. La presencia de estas medidas no sustituye el escaneo de dependencias ni las pruebas de privacidad del almacenamiento.

### 6.2.2. Reviews

La revisión por pares debe verificar la correspondencia entre el cambio, la historia de usuario y sus criterios de aceptación; legibilidad y mantenibilidad; pruebas pertinentes; autorización y privacidad; y efectos en la documentación o despliegue. La revisión se registra únicamente cuando exista una pull request o revisión verificable.

| Cambio o pull request | Revisor | Criterios revisados | Hallazgos y resolución | Evidencia |
| :--- | :--- | :--- | :--- | :--- |
| Revisión estática y manual del backend conectado | Revisión técnica para esta entrega | Formato, ejecución de pruebas, JWT, roles, CORS, variables de entorno y serialización de reportes | 967 pruebas aprobadas; Spotless encontró 1 archivo con formato por ajustar; se registraron SEC-01 y SEC-02 arriba. | `mvn -B test`; `mvn spotless:check`; código local y `render.yaml` |

No se atribuyen revisiones ni aprobaciones individuales sin su registro correspondiente.

## 6.3. Validation Interviews

[Ver el video App Validation en Microsoft 365](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312566_upc_edu_pe/IQBG46_EHSlnQI-gWpoO8nmgAcp7Ozqk08Vk8iUWj4oAul0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=2768ay).

Las entrevistas de validación buscan conocer cómo personas de los dos segmentos entienden SafeSpace y sus flujos. La sección 6.3.2 registra las seis entrevistas reales realizadas: tres empleados y tres profesionales de Recursos Humanos. Las preguntas de 6.3.1 funcionan como guía temática; las entrevistas se resumen a partir de las transcripciones recibidas y no se presentan como aplicación literal de esta guía. Los resultados de las demostraciones y tareas se integran con estas mismas seis personas, sin contar una segunda muestra.

### 6.3.1. Interview Design

#### Propósito y protocolo común

La guía se centra en la comprensión del anonimato y el envío de reportes para empleados, y en la lectura del resumen y el seguimiento para Recursos Humanos. También propone explorar facilidad, claridad, confianza y puntos de fricción en los flujos web o móviles. El protocolo y las preguntas que siguen son una guía para una próxima ronda; no describen literalmente el procedimiento aplicado en las seis entrevistas registradas en 6.3.2.

Antes de iniciar, el moderador explicará que se evalúa el producto, no a la persona; que puede omitir cualquier pregunta o detener la sesión; que se usarán cuentas y datos ficticios; y que no se deben compartir incidentes laborales reales ni información sensible. Las notas se identificarán con un código y se evitarán nombres de personas, empresas, correos y detalles que permitan reconocer un caso. La grabación de audio o video requerirá autorización separada y explícita; si no se obtiene, se tomarán notas sin grabar.

**Introducción sugerida:** «Gracias por participar. Queremos observar cómo se entienden algunas funciones de SafeSpace. No estamos evaluándote a ti; nos interesa saber qué resulta claro o confuso. Usaremos información ficticia. Puedes saltarte una pregunta o terminar cuando quieras. ¿Tienes alguna duda antes de empezar? ¿Aceptas participar? ¿Aceptas por separado que grabemos la sesión?»

Para una ronda de entrevistas con registro individual, el equipo definirá participantes, criterios de reclutamiento, modalidad y persona moderadora antes de convocar. Esta planificación no sustituye el resumen de las sesiones ya realizadas ni les atribuye preguntas que no quedaron registradas.

#### Segmento 1: empleados de una organización

**Preguntas de introducción**

1. Sin mencionar la empresa ni nombres, ¿qué tipo de trabajo realizas y qué herramientas digitales utilizas normalmente durante la jornada?
2. Cuando una organización quiere conocer cómo se sienten sus colaboradores, ¿qué medios suelen utilizarse? Puedes responder en términos generales.
3. ¿Qué esperarías que ocurra después de compartir una opinión o enviar un reporte a un canal interno?
4. ¿Qué información necesitarías para decidir si un canal digital es suficientemente privado y confiable?

**Tareas con cuenta y datos de prueba**

1. Registra un estado de ánimo del día y explica qué confirmación esperas ver.
2. Responde una encuesta publicada o participa en una actividad abierta.
3. Envía un reporte ficticio y elige la opción anónima. Antes de enviarlo, explica qué entiendes que verá Recursos Humanos y qué datos crees que quedarán asociados a tu cuenta.
4. Si el flujo está disponible, inicia una consulta de orientación con un ejemplo neutral y no personal.

**Preguntas posteriores y sondeos**

- ¿Qué te resultó más claro y qué tuviste que interpretar por tu cuenta?
- ¿En qué momento dudaste o buscaste ayuda? ¿Qué esperabas que pasara?
- Después de revisar la pantalla, ¿cómo explicarías con tus propias palabras qué significa «anónimo» en este flujo? ¿Qué señal te permitiría confiar más?
- ¿Qué confirmación o seguimiento esperarías luego de enviar el reporte?
- En una escala de 1 a 5, ¿qué tan fácil fue completar la tarea? ¿Qué explica tu calificación?
- En una escala de 1 a 5, ¿qué tanta confianza te dio el flujo respecto a la privacidad? ¿Qué cambiaría esa respuesta?
- ¿En qué contexto usarías esta función y qué podría impedirte usarla?

#### Segmento 2: profesionales de Recursos Humanos

**Preguntas de introducción**

1. Sin indicar el nombre de la organización, ¿qué responsabilidades generales tienes relacionadas con bienestar, clima laboral o comunicación interna?
2. ¿Qué tipos de información suelen revisar para decidir si es necesario dar seguimiento a una situación?
3. En términos generales, ¿cómo se organiza actualmente el seguimiento de comentarios, encuestas o reportes?
4. ¿Qué información considerarías necesaria para interpretar un indicador de participación o estado de ánimo?

**Tareas con cuenta y datos de prueba**

1. Revisa el resumen de ánimo y describe qué conclusiones permitirían y cuáles no permitirían esos datos.
2. Crea una encuesta de prueba en borrador y publícala si el entorno de validación lo permite.
3. Abre un reporte ficticio y cambia su estado siguiendo el flujo disponible.

**Preguntas posteriores y sondeos**

- ¿Qué decisión podrías tomar a partir del resumen y qué dato adicional necesitarías?
- ¿Cómo interpretas el periodo, el número de respuestas y la tasa de participación? ¿Qué ambigüedad encontraste?
- ¿Qué pasos o trabajo manual esperabas realizar antes de completar la tarea?
- ¿Qué controles de acceso o privacidad esperarías al consultar reportes y resúmenes?
- En una escala de 1 a 5, ¿qué tan fácil fue completar la tarea? ¿Qué explica tu calificación?
- En una escala de 1 a 5, ¿qué tan útil te resultó la información para decidir un siguiente paso? ¿Qué faltó?
- ¿Qué cambio sería más importante antes de utilizar esta vista en un proceso real?

**Cierre común:** «¿Qué no te pregunté y debería considerar? Si pudieras cambiar una sola cosa de lo que acabas de usar, ¿cuál sería?» Las respuestas de intención o utilidad percibida se reportarán como opinión declarada, no como adopción real ni mejora demostrada del proceso.

#### Registro de observación

Para cada tarea se anotará si se completó sin ayuda, con ayuda o no se completó; duración aproximada; errores, retrocesos y dudas observables; comentarios textuales anonimizados; y valoración del participante. Se registrará el dispositivo/plataforma (web o Android) y la versión usada. Las tareas deben realizarse con datos sintéticos y el moderador no debe sugerir una respuesta esperada.

### 6.3.2. Interview Records and Validation Session Summary

Las seis fichas siguientes corresponden a la muestra real de validación: E-01, E-02 y E-03 son empleados; RH-01, RH-02 y RH-03 son profesionales de Recursos Humanos. Se usan códigos junto con el nombre de pila para mantener un formato claro sin incluir apellidos. Se indican los entrevistadores del equipo según la asignación informada. Las fechas corresponden a las fechas comunicadas para cada segmento: empleados, 06/11/2026; Recursos Humanos, 05/11/2026. Las capturas muestran reuniones por videollamada; por ello, en estos registros la modalidad se consigna como remota. Los seis participantes autorizaron la publicación de su imagen y de su nombre de pila en este informe, según confirmó el equipo; con esa autorización se incluye una captura por entrevista. La guía de 6.3.1 es temática y no una transcripción literal de las preguntas efectivamente formuladas. Las fichas y hallazgos se presentan como síntesis parafraseadas.

#### Segmento 1: empleados de una organización

##### E-01 — Entrevista a Brayan, empleado

![Captura de la entrevista de validación de E-01, Brayan](../assets/images/cap6/validation-interviews/brayan.png)

**Captura de la videollamada con Brayan y demostración de SafeSpace.** La ficha resume su contexto de uso y las observaciones que expresó durante la sesión.

| Campo | Registro de la entrevista |
| :--- | :--- |
| Fecha y modalidad | 06/11/2026; entrevista remota con demostración de SafeSpace. |
| Entrevistador | José. |
| Contexto de uso | Trabaja en facturación electrónica y utiliza computadora, hojas de cálculo, documentos, archivos PDF y scripts. |
| Hallazgos | Considera monótonas las encuestas reducidas a preguntas simples de escala y espera que la opinión de los empleados se analice y se traduzca en mejoras. Encontró familiar comentar y responder comentarios. Valoró las actividades semanales para integrar al equipo, y propuso complementarlas con objetivos o tareas del trabajo. Sobre los reportes, valoró la elección entre anonimato e identificación, pero pidió explicar qué datos quedan asociados a la cuenta y quién puede verlos. También espera seguimiento y una vía para ampliar información o dialogar sobre soluciones. Solicitó claridad sobre privacidad en el chat de orientación. |
| Valoración registrada | La transcripción no conserva una cifra individual de facilidad o privacidad. |

##### E-02 — Entrevista a Eduardo, empleado

![Captura de la entrevista de validación de E-02, Eduardo](../assets/images/cap6/validation-interviews/eduardo.png)

**Captura de la videollamada con Eduardo durante la demostración de la aplicación.** El cuadro presenta los principales comentarios de la entrevista y distingue la calificación conjunta de una puntuación separada por dimensión.

| Campo | Registro de la entrevista |
| :--- | :--- |
| Fecha y modalidad | 06/11/2026; entrevista remota con demostración de SafeSpace. |
| Entrevistador | Alexther. |
| Contexto de uso | Trabaja con tareas operativas y herramientas digitales para registrar información de ventas y clientes. |
| Hallazgos | Le preocupa que los comentarios visibles para toda la organización se conviertan en motivo de burla o no reciban atención; sugirió limitar la audiencia y habilitar la denuncia de comentarios. Consideró creativas las actividades semanales, y propuso incluir tareas u objetivos laborales además de actividades recreativas. En reportes, planteó poder identificar anónimamente a la persona señalada sin revelar al reportante. Indicó que podría usar la aplicación en un contexto laboral o universitario. |
| Valoración registrada | Respondió 5/5 a una pregunta conjunta de facilidad y confianza, pero no separó ambas dimensiones. En su explicación se centró en el riesgo de filtración de datos. |

##### E-03 — Entrevista a Rodrigo, empleado

![Captura de la entrevista de validación de E-03, Rodrigo](../assets/images/cap6/validation-interviews/rodrigo.png)

**Captura entregada como evidencia de la sesión remota con Rodrigo.** La tabla recoge su valoración de facilidad y privacidad y sus dudas sobre el flujo de reportes.

| Campo | Registro de la entrevista |
| :--- | :--- |
| Fecha y modalidad | 06/11/2026; entrevista remota con demostración de cuatro flujos. |
| Entrevistador | Mauricio. |
| Contexto de uso | Trabaja como asistente de operaciones y usa principalmente una laptop; también puede responder encuestas breves desde el celular. |
| Hallazgos | Prefiere preguntas claras, breves y con explicación del uso de las respuestas. Reconoció las confirmaciones del registro del ánimo, la respuesta a una encuesta y el voto semanal; consideró más fácil el registro del ánimo. La etiqueta «Puesto de trabajo» le pareció ambigua. Pidió aclarar qué datos oculta el anonimato, cuáles se conservan y quién accede. Espera consultar un historial, recibir avisos de cambio de estado y conocer cómo se atendió el caso. Usaría la orientación para ordenar ideas; ante una urgencia o falta de seguimiento, buscaría contacto directo. |
| Valoración registrada | Facilidad: 5/5. Confianza en privacidad: 4/5. |

#### Segmento 2: profesionales de Recursos Humanos

##### RH-01 — Entrevista a Elizabeth, profesional de Recursos Humanos

![Captura de la entrevista de validación de RH-01, Elizabeth](../assets/images/cap6/validation-interviews/elizabeth.png)

**Captura de la videollamada con Elizabeth.** El cuadro sintetiza cómo recopilan y revisan actualmente la información de clima laboral y qué esperan de la herramienta.

| Campo | Registro de la entrevista |
| :--- | :--- |
| Fecha y modalidad | 05/11/2026; entrevista remota. |
| Entrevistador | Diego. |
| Contexto de trabajo | Su organización realiza una encuesta anual de compromiso y grupos focales trimestrales; utiliza SurveyMonkey y Microsoft Forms. |
| Hallazgos | La frecuencia anual dificulta observar la evolución del clima; la respuesta a un problema suele tomar entre tres y seis meses, según la gravedad. Las incomodidades se canalizan inicialmente mediante el jefe directo. Le interesan qué valoran los empleados, la rotación y el cansancio asociado a las actividades. Los resultados se revisan en reuniones con Excel o PowerPoint. Consideró útil un panel actualizado, y destacó anonimato, posibilidad de verificar quejas, identificar el área de origen y contar con sugerencias de resolución. |
| Valoración registrada | No se conserva una calificación numérica. Manifestó disposición a invertir si la herramienta ahorra tiempo, acelera la solución de problemas y mejora la comunicación. |

##### RH-02 — Entrevista a Diego, profesional de Recursos Humanos

![Captura de la entrevista de validación de RH-02, Diego](../assets/images/cap6/validation-interviews/diego.png)

**Captura de la entrevista de RR. HH. con el panel de SafeSpace compartido.** La ficha destaca la interpretación del resumen, la publicación de encuestas y el seguimiento de reportes.

| Campo | Registro de la entrevista |
| :--- | :--- |
| Fecha y modalidad | 05/11/2026; entrevista remota con revisión del resumen, publicación de una encuesta y actualización de un reporte. |
| Entrevistador | Milenko. |
| Contexto de trabajo | Coordina el clima laboral y atiende reportes de convivencia. |
| Hallazgos | Entendió la dirección general del ánimo, pero pidió mostrar el periodo y el total de personas para interpretar los datos. La creación de la encuesta le pareció clara; confundió guardar con publicar y no advirtió el segundo clic de confirmación. Para priorizar reportes pidió categoría, fecha y área, y recomendó restringir la identidad en casos sensibles. Añadió que reuniones con responsables de área y parte del seguimiento seguirían siendo manuales. Solicitó roles de acceso, registro de quién consulta los datos y política de retención. |
| Valoración registrada | Facilidad: 4/5. Utilidad del resumen: 4/5 inicialmente, ajustada a 3/5 por falta de contexto del periodo y de la población; se conserva la respuesta final. |

##### RH-03 — Entrevista a Jorge, profesional de Recursos Humanos

![Captura de la entrevista de validación de RH-03, Jorge](../assets/images/cap6/validation-interviews/jorge.png)

**Captura de la videollamada con Jorge.** El cuadro resume sus procesos de evaluación del clima y los indicadores que considera útiles para detectar cambios.

| Campo | Registro de la entrevista |
| :--- | :--- |
| Fecha y modalidad | 05/11/2026; entrevista remota. |
| Entrevistador | Diego. |
| Contexto de trabajo | Analista de gestión de talento y desempeño. Describió formularios de Google, correo corporativo y sesiones de retroalimentación cuyos registros se cargan manualmente. |
| Hallazgos | Las evaluaciones de clima suelen ser trimestrales o semestrales; el monitoreo semanal se orienta más a productividad. En operaciones, el ánimo puede cambiar de una semana a otra, y analizar causas y ejecutar un plan puede tomar días o semanas. Mencionó satisfacción, rotación, calidad y ausentismo como indicadores útiles. Consolida resultados con hojas de cálculo y tablas dinámicas. Consideró que un panel actualizado ayudaría a detectar señales antes y esperaría una experiencia sencilla, opiniones anónimas y un costo razonable frente al impacto de rotación y productividad. |
| Valoración registrada | No se conserva una calificación numérica. |

#### Síntesis de las seis entrevistas y contraste con el registro de tareas

Las seis entrevistas corresponden a las mismas personas incluidas en el resumen de tareas que el equipo había comunicado previamente; no se suman como una segunda muestra. El resumen previo indicaba que cada participante siguió el flujo de su segmento, que las sesiones duraron entre 10 y 15 minutos y que no se reportaron errores. También consignaba facilidad 5/5 para los seis. Al contrastarlo con las transcripciones, se observan diferencias: estas documentan instrucciones y demostraciones del entrevistador durante varios flujos, y las puntuaciones individuales conservadas no respaldan una calificación de facilidad 5/5 para las seis personas. Por ello, las puntuaciones se presentan únicamente en las fichas donde aparecen explícitamente y la finalización sin ayuda se conserva como dato agregado comunicado por el equipo, no como resultado verificable de cada transcripción.

| Segmento | Participantes reales (códigos) | Fecha comunicada | Dispositivo informado por el equipo | Flujos incluidos en el registro de tareas |
| :--- | :---: | :--- | :--- | :--- |
| Empleados | 3 (E-01–E-03) | 06/11/2026 | PC (3) | Encuestas, orientación digital, comentarios y reportes. |
| Recursos Humanos | 3 (RH-01–RH-03) | 05/11/2026 | Móvil (2) y PC (1) | Crear encuestas y actividades semanales, revisar análisis de ánimo y consultar reportes. |

Las capturas entregadas muestran videollamadas con pantalla compartida. Esto difiere del registro previo, que describía las sesiones como presenciales; para las entrevistas individuales se consigna modalidad remota de acuerdo con la evidencia visual. El equipo informó que se usó la última versión disponible, que cada participante tuvo una cuenta creada con su consentimiento y que la interacción duró aproximadamente 10–15 minutos. La transcripción de RH-02 contiene instrucciones concretas para navegar y publicar; otros registros también describen demostraciones guiadas. En consecuencia, no se calculan tasas de autonomía ni errores por participante a partir de estas transcripciones.

El equipo comunicó una impresión general positiva. Un empleado describió la aplicación como creativa y como algo esperado en las empresas; se conserva como paráfrasis. La evidencia individual también permitió identificar oportunidades específicas: explicar mejor anonimato y acceso a reportes, restringir la audiencia de comentarios, mostrar periodo y población junto a los indicadores, aclarar la confirmación de publicación y comunicar el seguimiento de casos. Las capturas se incorporan con la autorización de los participantes confirmada por el equipo.

### 6.3.3. Heuristic Evaluations

#### Formato de evaluación UX según el Anexo D

**UX Heuristics & Principles Evaluation — Usability, Inclusive Design, Information Architecture**

| Campo del formato | Registro |
| :--- | :--- |
| Carrera | Ingeniería de Software |
| Curso / NRC | Diseño de Experimentos de Ingeniería de Software / 9097 |
| Profesores auditores | No participaron en esta inspección; completar solo si el curso realiza una auditoría docente. |
| Grupo evaluador | Inspección preparada durante la elaboración del informe con Playwright y Chromium. No se atribuye a participantes, docente ni a una auditoría de intercambio; el equipo SafeSpace debe revisar y validar los hallazgos. |
| Clientes / segmentos | Empleados y profesionales de Recursos Humanos; la sesión automatizada emplea cuentas y respuestas sintéticas. |
| Sitio o aplicación evaluada | Frontend web de SafeSpace, copia local del repositorio conectado, renderizado en Chromium. La vista móvil es el sitio responsivo; no es la aplicación nativa Android. |
| Tareas incluidas | (1) abrir el resumen de ánimo de RR. HH.; (2) revisar Gestión y el formulario de nueva encuesta; (3) abrir en una ventana estrecha el Centro de encuestas y localizar el flujo Reportes. |
| Tareas excluidas | Enviar un reporte o encuesta real; verificar persistencia desde esta sesión; probar Android nativo; evaluar teclado/lector de pantalla; inspeccionar todas las pantallas y roles; validar el despliegue publicado. |
| Fecha y entorno | 25/11/2026; Playwright, Chromium, viewport de escritorio 1440×1000 y viewport web móvil 390×844; datos de API simulados. |

La inspección combina heurísticas de visibilidad y correspondencia entre sistema y mensaje, confianza, facilidad de encontrar funciones en la arquitectura de información y revisión visual del flujo en viewport móvil. Las capturas se generaron con Playwright; las respuestas de API y la identidad son sintéticas. No son grabaciones de sesiones con usuarios ni pruebas de accesibilidad automatizadas. La valoración heurística debe ser revisada por el equipo antes de declarar subsanados los hallazgos.

**Escala de severidad del Anexo D:** 1 = superficial y de baja frecuencia; 2 = menor, resolver en una próxima versión; 3 = mayor y de alta prioridad; 4 = muy grave e impide continuar el uso, corregir antes del lanzamiento.

##### Tabla resumen

| # | Problema | Escala de severidad | Heurística / principio violado |
| :---: | :--- | :---: | :--- |
| 1 | El flujo promete un reporte «seguro y confidencial», pero el almacenamiento conserva la referencia del empleado en los reportes marcados anónimos. | 3 | Usability: visibilidad del estado real y confianza / transparencia. |
| 2 | El resumen identifica una tendencia semanal, pero no muestra las fechas exactas del periodo ni define junto a la tasa quién integra el denominador. | 2 | Information Architecture: ¿es comprensible y utilizable la información en contexto? |
| 3 | El acceso a reportes se presenta como pestaña dentro del «Centro de encuestas», aunque comunica un canal sensible distinto de responder encuestas o votar actividades. | 2 | Information Architecture: ¿es fácil encontrar la función según la tarea del usuario? |

##### Descripción de problemas

**PROBLEMA #1: El texto de privacidad no coincide con la identidad que se conserva**

**Severidad:** 3.

**Heurística violada:** Usability — transparencia y correspondencia entre lo que comunica el sistema y lo que realmente hace.

**Problema:** en el formulario móvil web, el panel «Canal privado» afirma «Comparte una situación de forma segura y confidencial». Sin embargo, la revisión del modelo y del adaptador Firestore documentada en SEC-01 (6.2.1.2) encontró que un reporte con `anonymous=true` mantiene una referencia a la cuenta del empleado en el documento persistido. La API omite el nombre en la respuesta, pero eso no elimina la asociación almacenada. La interfaz, por tanto, puede llevar al empleado a interpretar que su identidad no queda vinculada.

![Vista móvil web del formulario de reportes; se muestra el mensaje de privacidad evaluado](../assets/images/cap6/heuristics/employee-report-mobile-viewport.png)

**Recomendación:** corregir la persistencia para que un reporte anónimo no conserve una referencia identificable, agregar una prueba que inspeccione el documento persistido y alinear el texto de privacidad con el comportamiento y la política real. Hasta entonces, no describir el flujo como anónimo frente a quienes tienen acceso a Firestore.

**PROBLEMA #2: El resumen no delimita el periodo de los indicadores**

**Severidad:** 2.

**Heurística violada:** Information Architecture — la información debe poder interpretarse en el contexto y ser utilizable.

**Problema:** el tablero muestra «Tendencia semanal de la plantilla», ocho respuestas, 12 empleados activos y una tasa de respuesta de 67 %, pero no presenta las fechas de inicio y fin de la semana ni define de forma visible la población que compone la tasa. RH-02 ya pidió el periodo y el total de personas para interpretar el panel (registro de entrevista en 6.3.2). La captura se ejecutó con valores sintéticos; no representa datos de una organización.

![Resumen de ánimo de Recursos Humanos usado en la inspección heurística](../assets/images/cap6/heuristics/hr-dashboard-desktop.png)

**Recomendación:** mostrar el rango exacto de fechas y definir «empleados activos» y «tasa de respuesta» mediante texto de ayuda o una etiqueta persistente; incluir la población/denominador usado para el cálculo.

**PROBLEMA #3: El canal sensible de reportes queda agrupado bajo encuestas**

**Severidad:** 2.

**Heurística violada:** Information Architecture — findability y agrupación según el modelo mental del usuario.

**Problema:** para llegar al formulario, el empleado abre «Encuestas», entra al «Centro de encuestas» y cambia a la pestaña «Reportes». La misma zona contiene respuestas a encuestas y actividades semanales. Por su sensibilidad y propósito, el canal puede no ser encontrado por una persona que busca comunicar un incidente y no una encuesta. La captura documenta la ubicación, no demuestra una tasa de abandono.

![Pestaña Reportes dentro del Centro de encuestas en viewport móvil](../assets/images/cap6/heuristics/employee-report-mobile-viewport.png)

**Recomendación:** ofrecer un acceso de primer nivel con el nombre «Reportar una situación», conservar las encuestas y actividades bajo su categoría y comprobar la encontrabilidad con una tarea moderada y una medida de éxito/tasa de localización.

**Alcance inclusivo revisado:** se comprobó que el menú del viewport móvil se puede abrir y que las opciones están rotuladas; los campos del formulario de RR. HH. también tienen etiquetas visibles. Son señales favorables de reconocimiento y navegación, no una auditoría de accesibilidad. Esta inspección no midió contraste, teclado, lector de pantalla, ampliación de texto ni Android nativo. Las evidencias visuales de formulario y navegación están en `../assets/images/cap6/heuristics/hr-survey-create-desktop.png` y `../assets/images/cap6/heuristics/employee-menu-mobile.png`.

**Capturas complementarias de Playwright:** estas vistas documentan las pantallas adicionales recorridas para comprobar la navegación de Recursos Humanos y la rotulación del formulario. Se usaron respuestas sintéticas; no se guardaron encuestas reales.

![Gestión de encuestas de Recursos Humanos revisada en escritorio](../assets/images/cap6/heuristics/hr-management-desktop.png)

![Formulario de creación de encuesta de Recursos Humanos con campos rotulados](../assets/images/cap6/heuristics/hr-survey-create-desktop.png)

![Menú del empleado abierto en viewport móvil web](../assets/images/cap6/heuristics/employee-menu-mobile.png)

## 6.4. UX Audits

De acuerdo con la aclaración del profesor, cada equipo debía evaluar su propio producto; no se requiere una auditoría externa recibida. Esta sección documenta la revisión de SafeSpace y consolida los hallazgos de la inspección heurística de 6.3.3. El recorrido de interfaz y las capturas se automatizaron con Playwright en un entorno local con datos sintéticos; por eso, la evidencia no representa una prueba con usuarios ni una auditoría de accesibilidad.

### 6.4.1. Auditoría propia de SafeSpace

#### 6.4.1.1. Información del producto auditado

| Campo | Registro |
| :--- | :--- |
| Equipo responsable | Equipo SafeSpace. La inspección documentada se preparó con apoyo de Playwright; no se asignan hallazgos a una persona individual sin una bitácora del equipo. |
| Producto y versión | Frontend web de SafeSpace, copia local usada para la revisión; las respuestas de API son sintéticas. |
| Plataformas incluidas | Vista web de escritorio y vista web responsiva en viewport móvil. No se evaluó la aplicación Android nativa. |

#### 6.4.1.2. Cronograma y método

| Campo | Registro |
| :--- | :--- |
| Fecha | 25/11/2026, fecha de ejecución de las capturas automatizadas. |
| Entorno | Playwright y Chromium; escritorio 1440×1000 y viewport móvil 390×844. |
| Duración | No se registró la duración total de la revisión. |
| Método | Recorrido de los flujos definidos en 6.3.3, inspección de claridad, coherencia del mensaje, contexto de métricas y encontrabilidad. Hallazgos calificados en escala 1–4 del Anexo D. |

#### 6.4.1.3. Flujos y hallazgos

| Flujo revisado | Resultado / hallazgo | Referencia |
| :--- | :--- |
| Empleado: localizar y revisar el flujo de reportes en viewport móvil | El canal está dentro del Centro de encuestas; además, el texto de confidencialidad no refleja que Firestore conserva una referencia de cuenta en reportes anónimos. Severidad 3 para privacidad y 2 para encontrabilidad. | Hallazgos 1 y 3 de 6.3.3; `employee-report-mobile-viewport.png`. |
| RR. HH.: revisar resumen semanal de ánimo | El periodo exacto y el denominador de la tasa no se explican junto a los indicadores. Severidad 2. | Hallazgo 2 de 6.3.3; `hr-dashboard-desktop.png`. |
| RR. HH.: revisar gestión y creación de encuesta | Se observaron etiquetas visibles y navegación disponible en las capturas; no se ejecutó una prueba de accesibilidad. | `hr-management-desktop.png`, `hr-survey-create-desktop.png`. |

### 6.4.2. Resumen de modificaciones para subsanar hallazgos

La auditoría recibida de otro equipo no aplica según la aclaración del profesor. Las acciones siguientes responden a los hallazgos de la evaluación propia; el estado distingue las recomendaciones del código ya modificado.

| Hallazgo | Decisión o acción acordada | Estado tras la revisión | Evidencia |
| :--- | :--- | :--- | :--- |
| La referencia de usuario persiste en reportes anónimos (SEC-01). | Corregir el modelo de persistencia y añadir una prueba que confirme que el documento anónimo no conserva identidad; alinear el texto de privacidad. | Pendiente de cambio en el producto y de verificación; este informe registra el riesgo. | 6.2.1.2 y hallazgo 1 de 6.3.3. |
| El resumen semanal no muestra periodo y denominador. | Mostrar rango de fechas y explicar la población y la tasa de respuesta. | Recomendación registrada; implementación y nueva evaluación no acreditadas. | Hallazgo 2 de 6.3.3. |
| El acceso a reportes puede ser difícil de encontrar. | Evaluar un acceso de primer nivel a “Reportar una situación” y medir éxito de localización. | Recomendación registrada; requiere implementación y validación con usuarios. | Hallazgo 3 de 6.3.3. |

\newpage
