# Conclusiones

## Conclusiones y recomendaciones del Avance 2 (AV2)

### Conclusiones generales

El Avance 2 documenta SafeSpace como una solución web y móvil de bienestar laboral, respaldada por una Landing Page, aplicaciones web para empleados y Recursos Humanos, una aplicación Android y una API REST. Los capítulos de requisitos y diseño se conectan con las funciones implementadas y con las evidencias visuales incluidas en el informe.

La revisión del backend permitió precisar la configuración técnica: Java 21, Spring Boot 3.5.5 y Firebase Firestore como persistencia documental. El backend organiza sus datos en colecciones mediante adaptadores de repositorio; MySQL, JPA y Flyway no forman parte de la configuración de ejecución. Los repositorios y capturas muestran componentes publicados en Vercel y Render.

La corrida integral del backend ejecutada para esta revisión terminó con 967 pruebas aprobadas, sin fallas ni errores. El workflow Backend CI ejecuta Maven ante cambios dirigidos a `master`. En el frontend web, la corrida local del 25/11/2026 terminó con 489 pruebas Vitest aprobadas y dos recorridos Playwright de capturas heurísticas aprobados; TypeScript, oxlint y build aprobaron. La primera corrida remota de Frontend CI, tras un `push` a `master`, terminó con el job `validate` exitoso en 1 min 14 s. La captura registra una advertencia no bloqueante por el runtime Node.js 20 de `actions/checkout@v4` y `actions/setup-node@v4`; conviene actualizar esas acciones. Prettier identificó 37 archivos con formato por ajustar. Vercel publica automáticamente las aplicaciones web desde la rama Git conectada; no se acreditó que el despliegue dependa del resultado de la nueva CI. Render aloja la API y la captura revisada muestra una activación manual; Android se distribuye mediante APK.

La ronda formativa reunió a tres empleados y tres profesionales de Recursos Humanos, identificados por código en el informe. Sus transcripciones muestran una recepción inicial favorable y dudas sobre anonimato, seguimiento, indicadores y confirmación de publicación; no permiten afirmar que las seis personas completaron tareas sin ayuda. Una ronda To-Be posterior, realizada el 23/11/2026, reportó cuatro empleados y cuatro profesionales de RR. HH. con resultados cuantitativos descriptivos para QB-01–QB-08. Los ocho participantes probaron la versión Web en Windows y la aplicación Android. No se conoce si se superponen con la ronda formativa ni se registraron los modelos de dispositivo, el build o fichas completas por sesión. Los hallazgos orientan mejoras, pero no representan adopción ni resultados poblacionales.

La inspección estática y manual de seguridad confirmó uso de BCrypt, JWT stateless, restricciones por rol y orígenes CORS configurados por entorno. También identificó que los reportes marcados anónimos conservan la referencia de usuario en el documento de Firestore, aunque la respuesta de API omite el nombre del remitente, y que existe una clave JWT de respaldo conocida para desarrollo. Render genera una clave para producción. El repositorio no tiene configurado un escáner SAST ni análisis de dependencias contra una base de vulnerabilidades.

### Relación entre necesidades y solución

| Necesidad del usuario | Respuesta de SafeSpace | Evidencia documentada |
| :--- | :--- | :--- |
| Compartir experiencias laborales con control sobre la identidad mostrada. | Encuestas, comentarios y reportes con una opción de anonimato en la respuesta de la API. | Interfaces de empleado y hallazgo SEC-01: Firestore conserva una referencia al usuario en el reporte anónimo. |
| Dar seguimiento al bienestar individual y del equipo. | Registro de ánimo y vistas de resumen para Recursos Humanos. | Capturas web y móvil de bienestar y resumen administrativo. |
| Promover la participación del equipo. | Actividades semanales con opciones de votación y resultados. | Interfaces web y Android de actividades semanales. |
| Acceder a orientación general de manera privada. | Chat de asistencia con IA y aviso de alcance informativo. | Capturas de conversación web y Android. |

### Contraste con las hipótesis Lean UX

La tabla contrasta las cinco hipótesis Lean UX del Capítulo I (1.2.2.3), con la hipótesis nula (H0) definida en 8.2.1, frente a las seis entrevistas formativas y los resultados agregados de la ronda To-Be. Las muestras y métricas se mantienen identificadas por separado; son descriptivas y no demuestran ni descartan causalmente las hipótesis.

| Hipótesis | H0 | Evidencia formativa y To-Be | Lectura |
| :--- | :--- | :--- | :--- |
| H1. Un canal de reportes anónimos y con seguimiento aumentará la disposición a comunicar inquietudes. | El canal no modifica esa disposición. | La ronda formativa registró dudas sobre identidad y seguimiento. En la To-Be, 3/4 tuvieron resultado correcto en privacidad (75 %); SEC-01 confirma que Firestore conserva una referencia al usuario. | Sin respaldo suficiente sobre disposición real a reportar. Hay una brecha de privacidad que requiere corregir TB-06/TB-01; no se rechaza H0. |
| H2. Un dashboard consolidado permitirá a RR. HH. identificar patrones y priorizar acciones. | El dashboard no ayuda a identificar patrones ni a priorizar. | En la ronda formativa, RH-02 pidió periodo y población y valoró utilidad en 3/5. En la To-Be, 4/4 respondieron correctamente sobre periodo, denominador y distribución; se registraron dos errores antes de las respuestas correctas y una ayuda. | Comprensión final correcta en esta muestra; no se probó priorización de acciones ni se generaliza el resultado. |
| H3. La asistencia digital y los flujos guiados reducirán la fricción para iniciar un reporte. | No reducen la fricción. | E-03 valoró la orientación para ordenar ideas. En la To-Be, 2/4 clasificaron correctamente el alcance del asistente; no se midió el esfuerzo causal para iniciar un reporte. | No concluyente; revisar límites y derivación humana. |
| H4. Centralizar reportes y estados de atención aumentará la eficiencia del proceso de RR. HH. | Centralizar no mejora la eficiencia. | RH-02 señaló que parte del seguimiento seguiría siendo manual. En la To-Be se completaron 8/8 tareas sin ayuda (4/4 participantes completaron ambas; 0 intervenciones); las medianas fueron 148.5 s para la encuesta y 60.5 s para el reporte. | Resultado favorable de autonomía en la muestra; no demuestra eficiencia frente al proceso habitual porque falta una línea base comparable. |
| H5. Una plataforma simple, anónima y orientada al usuario aumentará la participación. | No aumenta la participación. | La recepción formativa fue favorable. En QB-05, 4/4 empleados completaron el reporte; 3/4 (75 %) lo hicieron sin ayuda y 1/4 con ayuda. La participación real no se midió. | Señal descriptiva de facilidad, insuficiente para inferir participación o rechazar H0. |

En relación con los resultados esperados para los usuarios (1.2.2.2), ambas rondas mantienen como prioridad aclarar el anonimato y corregir la referencia identificable que persiste en Firestore. La ronda To-Be, realizada el 23/11/2026 en Web/Windows y Android, reportó comprensión de privacidad de 3/4, lectura correcta de periodo, denominador y distribución de 4/4, y una diferencia descriptiva de 12.5 puntos porcentuales entre web y Android. Por el tamaño de la muestra y la falta de build, modelo de dispositivo y fichas completas por sesión, estos resultados no se generalizan; las tarjetas de experimento A–C aún no se han ejecutado como comparaciones controladas. La evaluación heurística de SafeSpace (6.3.3) se completó con capturas Playwright y datos sintéticos.

### Lecciones aprendidas

**Requisitos y diseño.** Vincular las historias de usuario, criterios de aceptación y pantallas permite mantener un hilo claro entre la necesidad, el comportamiento esperado y la solución presentada.

**Implementación.** Separar la Landing Page, las interfaces web, la aplicación Android y el backend facilita organizar los despliegues y documentar las responsabilidades de cada componente. El backend centraliza las reglas de negocio y conserva los datos en documentos y colecciones Firestore.

**Verificación.** Las pruebas unitarias de servicios permiten cubrir reglas de negocio con escenarios controlados. Los escenarios Given–When–Then y la matriz de aceptación complementan esta cobertura con el comportamiento que percibe el usuario.

**Entrega.** El backend cuenta con integración continua en GitHub Actions y la web con despliegue automático en Vercel. La publicación de la API en Render se registró como manual y Android se distribuye mediante APK. El equipo relacionó la lentitud de despliegues con los planes gratuitos; el Capítulo VIII propone medir cada etapa antes de tomar decisiones de costo o proveedor. La solicitud de publicar en Google Play quedó incorporada al backlog To-Be.

**Validación.** Las seis entrevistas dejaron observaciones útiles, pero no registraron por persona el dispositivo, el tiempo ni si hubo ayuda del entrevistador, por lo que no se pudo calcular la finalización sin ayuda. En las próximas rondas conviene llevar una hoja de observación por sesión, como propone 6.3.1.

### Recomendaciones para la evolución del producto

1. Corregir el modelo de persistencia para que los reportes anónimos no guarden una referencia identificable del usuario y añadir una prueba del documento almacenado (historia TB-06 del Capítulo VIII). Hasta entonces, la explicación del anonimato debe describir su comportamiento real (TB-01).
2. Mostrar el periodo y la población junto al resumen de ánimo (TB-04) y aclarar en la consola la diferencia entre guardar y publicar una encuesta.
3. Exigir una clave JWT fuerte fuera del perfil local y mantener los secretos en la configuración protegida del proveedor.
4. Mantener `Frontend CI` y actualizar las acciones para retirar la advertencia de Node.js 20; evaluar si Vercel debe publicar solo revisiones cuyo workflow haya terminado correctamente.
5. Usar las 15 mediciones de QB-02 (cinco por componente) para definir SLO de compilación, pruebas, despliegue y verificación, y contrastar el costo total con alternativas (historia TB-02). Si se necesita conocer latencia tras disponibilidad, medirla como indicador separado.
6. Preparar y validar la distribución de Android en Google Play, según la historia TB-03 del Capítulo VIII.
7. Mantener sincronizados el inventario de endpoints, las historias soportadas y la documentación OpenAPI con cada actualización del backend.
8. Ejecutar las tarjetas de experimento A–C con una hoja de observación por sesión y volver a puntuar el Question Backlog con sus resultados.

Estas recomendaciones plantean una ruta de mejora continua para las siguientes versiones y complementan las capacidades y artefactos presentados en este hito.

## Actualización para la revisión del informe (30/11/2026)

La evaluación heurística del Capítulo VI sigue el formato del Anexo D, utiliza severidad de 1 a 4 y adjunta capturas Playwright de pantallas web con datos sintéticos. Identifica tres hallazgos; el más importante es la discrepancia entre el texto de confidencialidad del formulario y la referencia de usuario que permanece en Firestore. La inspección no sustituye entrevistas moderadas ni certifica accesibilidad.

El Capítulo VIII contiene ocho preguntas cuantificables. La ronda To-Be se realizó el 23/11/2026: todos los participantes probaron Web en Windows y la aplicación Android. Se reportan resultados para QB-01–QB-08, incluida una diferencia descriptiva de éxito Web/Android de 12.5 puntos porcentuales. En QB-02, los 15 despliegues fueron exitosos (Backend 5/5, Web 5/5 y Android APK 5/5); se registraron tiempos medianos de build, pruebas, despliegue, verificación y duración total por componente. En QB-06, además de los tiempos de los cuatro empleados, se incorporaron tiempos pareados reales de cuatro profesionales de RR. HH. para ambas tareas y plataformas: el recorrido completo tuvo medianas de 210.5 s en Web y 170 s en Android (19.24 % menos en Android). En QB-03, 4/4 actualizaron el APK y el interés promedio en Play Store fue 4.75/5; la instalación inicial fue 3/4. En QB-04, los cuatro participantes respondieron correctamente los tres ítems; en QB-05, tres de cuatro completaron el reporte sin ayuda; y en QB-08 se completaron 8/8 tareas sin ayuda, con cero intervenciones y cuatro errores reales corregidos sin ayuda: se omitió un campo obligatorio, se intentó publicar una encuesta sin opciones, se eligió un tipo de pregunta incorrecto y se seleccionó un estado incorrecto para un reporte. El tamaño de cuatro personas por segmento es descriptivo y no permite generalizar.

El workflow CI del frontend está publicado en `master` y su primera ejecución remota terminó correctamente; la captura está incorporada en los capítulos VI y VII. El Capítulo VI documenta la evaluación del equipo sobre SafeSpace según la aclaración del profesor. La evidencia de distribución y prueba móvil sigue pendiente. Los enlaces de los videos figuran a continuación.

### Video App Validation

El enunciado pide documentar la evaluación de la aplicación mediante pruebas de usuario y la distribución de la aplicación móvil con Firebase App Distribution. El presente informe registra entrevistas formativas con interacción sobre los flujos y capturas automatizadas con Playwright para web; estas evidencias no acreditan una sesión de Firebase App Distribution ni sustituyen el video solicitado. Quedan pendientes la duración, el fotograma y la evidencia de la distribución y los dispositivos utilizados. [Ver el video App Validation en Microsoft 365](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312566_upc_edu_pe/IQBG46_EHSlnQI-gWpoO8nmgAcp7Ozqk08Vk8iUWj4oAul0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=2768ay).

### Video About-the-Team

La entrega final debe resumir el contenido del video del equipo e incluir secuencias con tiempos de inicio `hh:mm:ss`, un fotograma representativo y enlaces publicados. Quedan pendientes la duración, las secuencias con tiempos, el fotograma y el enlace de YouTube. [Ver el video About the Team en Microsoft 365](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202412316_upc_edu_pe/IQDDPyy_E3TSQZP9Ku4Q2rFqAbUTAkkGCSxRhIzP3zUmLFs?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=JK4MtI).

---

## Conclusiones del Trabajo Parcial (TB1)

### Conclusiones generales

El Trabajo Parcial consolida SafeSpace como una solución de bienestar laboral con verificación documentada y prácticas de integración continua. Para esta revisión, la suite del backend terminó con 967 pruebas aprobadas; además, se documentan escenarios BDD, seis pruebas de sistema Playwright para la aplicación web y el workflow `Backend CI` que ejecuta Maven ante cambios dirigidos a `master`.

La organización de las pruebas por bounded context (autenticación, bienestar, encuestas, actividades, reportes e IA) permite relacionar los escenarios de verificación con las historias de usuario y con las reglas de negocio implementadas en el backend. Los escenarios BDD (`survey-answer.feature`, `mood-check-in.feature`, `activity-voting.feature`, `report-privacy.feature`) expresan en lenguaje Gherkin los comportamientos esperados del producto y constituyen criterios ejecutables alineados con los requisitos del Capítulo III.

El backend ejecuta integración continua en GitHub Actions, se empaqueta con Docker y se aloja en Render; la publicación observada de Render fue manual y usa `/v3/api-docs` como health check. El frontend web y la consola administrativa están en Vercel, con publicación automática desde la rama Git conectada, según la confirmación del equipo.

### Relación necesidades–evidencia de calidad

| Necesidad | Verificación documentada en TB1 |
| :--- | :--- |
| Que el producto funcione conforme a los requisitos. | Suite de 960+ pruebas de backend; 6 pruebas de sistema Playwright; 8 escenarios BDD aprobados. |
| Que la respuesta de reportes respete la opción de identidad. | `ReportServiceTest` y `report-privacy.feature` verifican la respuesta de API; la inspección de Firestore encontró que el documento aún conserva la referencia de usuario en reportes anónimos (SEC-01). |
| Que las encuestas no acumulen respuestas duplicadas. | `SurveyServiceTest` y `SurveyServiceValidationTest` rechazan respuestas repetidas con `IllegalArgumentException`. |
| Que el producto esté disponible de forma reproducible. | CI con GitHub Actions; despliegue backend en Render; aplicaciones web en Vercel; APK Android distribuido. |

### Lecciones aprendidas del TB1

**Verificación.** Clasificar las pruebas por tipo (unitaria, integración local, BDD, sistema) y por bounded context facilita la revisión de la cobertura y permite identificar vacíos concretos: pruebas de sistema para la aplicación móvil y un smoke test post-despliegue para el backend.

**BDD.** Expresar criterios en Gherkin como pruebas dinámicas de JUnit 5 conecta el lenguaje del dominio con la ejecución automatizada, sin necesidad de infraestructura adicional para la corrida local.

**CI/CD.** El workflow del backend valida cambios con pruebas; Vercel publica automáticamente el frontend desde Git; Render publicó la API manualmente en la captura revisada. La lentitud reportada en los despliegues se atribuyó a servicios gratuitos y se incorporó al aprendizaje To-Be.

**Trazabilidad.** Mantener la correspondencia entre historias, bounded contexts, pruebas y evidencias visuales a lo largo del informe facilita la revisión externa y reduce el riesgo de presentar funcionalidades sin respaldo verificable.

### Recomendaciones para el Trabajo Final

1. Mantener una única corrida de referencia del backend y actualizar el inventario de pruebas con su resultado verificable.
2. Mantener `Frontend CI` en GitHub Actions, actualizar las acciones con advertencia de Node.js 20 y decidir si los checks aprobados deben ser requisito de publicación.
3. Añadir una prueba funcional posterior a la publicación de Render que valide un flujo esencial del backend.
4. Implementar el ajuste de privacidad de reportes anónimos y reforzar la configuración de la clave JWT.
5. Medir tiempos de despliegue y primer arranque, y utilizar la evidencia junto con la solicitud de Google Play para ordenar el backlog To-Be.

\newpage
