<div align="center">

<img src="./docs/design/image-21.png" alt="TECHCUP FÚTBOL Logo" width="220"/>

# ⚽ TECHCUP FÚTBOL

### *"Tu torneo, tu estadio, tus reglas."*

**Plataforma digital de gestión para el torneo semestral de fútbol de la Escuela Colombiana de Ingeniería (ECI)**

---

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=Jira&logoColor=white)

[![Figma Mockups](https://img.shields.io/badge/Ver_Mockups-Figma-F24E1E?style=flat-square&logo=figma)](https://www.figma.com/make/wZnY6r0oYU309jDTJmjvGY/Mockup-Zeus-Codensa?fullscreen=1)
[![Jira Board](https://img.shields.io/badge/Tablero-Jira-0052CC?style=flat-square&logo=jira)](https://mail-team-q7lj9.atlassian.net/jira/software/projects/PZC/boards/168/backlog)
[![Manual de Identidad](https://img.shields.io/badge/Manual_de_Identidad-Visual-84CC16?style=flat-square)](./docs/design/manual_identidad.md)

</div>

---

## 1. Equipo del Proyecto

| Rol | Integrante      |
|---|-----------------|
|  **Líder Técnico** | Nicolas Sanchez |
|  **Ingeniería de Back-end — Arquitectura** | Stiven Rardo    |
|  **Ingeniería de Back-end — DevOps** | Maria Jose      |
|  **Ingeniería de Front-end** | Andres Pineda   |
|  **Ingeniería de Front-end + QA** | Fabian Andrade  |

---

## 2. Contexto del Proyecto

Los programas de **Ingeniería de Sistemas, Inteligencia Artificial, Ciberseguridad y Estadística** de la ECI realizan cada semestre un torneo interno de fútbol. El modelo de organización previo se sustentaba en canales manuales —mensajería instantánea, formularios en papel y hojas de cálculo— generando retrasos operativos, inconsistencias en los datos y una trazabilidad prácticamente nula.

**TECHCUP FÚTBOL** resuelve este problema centralizando en una única aplicación web el ciclo de vida completo del torneo: desde el registro de participantes y la validación de pagos, hasta la programación de partidos, la gestión táctica de alineaciones y la visualización en tiempo real de resultados, tabla de posiciones, llaves eliminatorias y estadísticas individuales. El resultado es un torneo más ágil, transparente y de alto rendimiento para toda la comunidad ECI.

---

## 3. Identidad Visual

La plataforma opera bajo un esquema **Light Mode** con el **Verde Lima Vibrante (`#84CC16`)** como color de acento principal, evocando energía deportiva y tecnológica. La tipografía geométrica de la familia **Inter** garantiza legibilidad y modernidad en todos los contextos. Los esquemas de botones redondeados y la iconografía personalizada se rigen por el manual de identidad oficial.

> 📐 Consulta el [Manual de Identidad Visual completo](./docs/design/manual_identidad.md) y los activos en `docs/design/` para las especificaciones de color, logotipos y componentes.

---

## 4. Diseño e Interfaces (Figma)

El prototipo interactivo de alta fidelidad cubre los flujos completos para los tres perfiles de usuario: **Organizador, Capitán y Jugador**.

<div align="center">

[![Ver en Figma](./docs/design/Figgma.png)](https://www.figma.com/make/wZnY6r0oYU309jDTJmjvGY/Mockup-Zeus-Codensa?fullscreen=1)

**[→ Abrir prototipo interactivo en Figma](https://www.figma.com/make/wZnY6r0oYU309jDTJmjvGY/Mockup-Zeus-Codensa?fullscreen=1)**

</div>

---

## 5. Roles de Usuario

La plataforma distingue tres perfiles con navegación, permisos y vistas diferenciadas. En esta iteración se refinó visualmente la identidad de cada rol dentro de la interfaz: el indicador de rol activo aparece en la barra de navegación superior de forma persistente, eliminando ambigüedad sobre el contexto de operación en cada sesión.

| Rol | Acceso | Módulos principales |
|---|---|---|
| 🏆 **Organizador** | Panel de control administrativo | Panel, Torneos, Partidos, Tabla, Equipos |
| 🛡️ **Capitán** | Gestión de equipo y táctica | Panel Principal, Perfil, Alineación, Pagos, Torneo |
| ⚽ **Jugador** | Consulta y participación | Perfil de Jugador, Torneo, Estadísticas |

---

## 6. Módulos de la Aplicación

### Módulo 1 — Autenticación y Registro

Gestiona el acceso de todos los perfiles de usuario: estudiantes, graduados, docentes, personal administrativo y familiares, aplicando reglas de validación diferenciadas por tipo de correo y rol asignado.

**Onboarding Dinámico:** La pantalla de inicio de sesión presenta un **collage dinámico de participantes** como fondo inmersivo, con *overlays* oscuros graduales y efectos de **desenfoque (`blur`)** sobre las imágenes de fondo. Esta jerarquía visual dirige la atención al formulario de autenticación sin sacrificar la identidad gráfica del torneo. El selector de **Tipo de Usuario** permite cambiar el rol desde el propio formulario de login, reforzando la distinción de perfiles desde el primer contacto.

> 🔧 **Corrección:** Se solucionó el bug que impedía el envío del formulario de registro en ciertos navegadores cuando el campo "Tipo de Usuario" quedaba en su valor por defecto.


![img_1.png](img_1.png)
![img_3.png](img_3.png)
---

### Módulo 2 — Perfil de Jugador

Permite crear y mantener el perfil deportivo del participante: posición en cancha, número de dorsal, fotografía de perfil y estado de disponibilidad.

**Estadísticas de Temporada en tiempo real:** El perfil ahora expone un panel de **Estadísticas de Temporada** con tarjetas de métricas individuales (partidos jugados, goles, asistencias, tarjetas) que incluyen deltas comparativos respecto a la jornada anterior (`+2 esta jornada`, `+1 último partido`). Cada métrica muestra su variación con indicadores visuales de tendencia.

**Selección de Dorsal interactiva:** Se incorporó un selector de dorsal visual donde los números ya ocupados por compañeros de equipo se muestran en gris deshabilitado, previniendo conflictos de asignación sin necesidad de validación en backend.

**Gestión de *Empty States*:** Para jugadores sin equipo asignado, el perfil presenta **llamadas a la acción contextuales** con instrucciones claras sobre cómo solicitar ingreso, eliminando la fricción durante el proceso de incorporación.

> 🔧 **Corrección:** Se activaron los botones de edición de perfil que permanecían en estado `disabled` de forma incorrecta tras la carga inicial de datos.

![img_2.png](img_2.png)
---

### Módulo 3 — Panel Principal (Dashboard)

Vista central de resumen del torneo activo, accesible para Capitanes y Jugadores autenticados.

**Implementación actual:** El dashboard consolida la **Tabla de Posiciones** de la fase de grupos con métricas completas (PJ, G, E, P, DG, PTS) y el bloque de **Próximos Partidos** con fecha, hora y cancha asignada. El estado del torneo se comunica mediante un badge persistente (`EN CURSO`) en la esquina superior derecha.

> 🔧 **Corrección:** Se resolvieron los errores de renderizado que causaban que la tabla de posiciones apareciera vacía en la primera carga para usuarios con sesión reciente.

<div align="center"><img src="docs/design/Partidos%20y%20resultados.png" alt="Panel Principal - Resumen del Torneo" width="760"/></div>

---

### Módulo 4 — Equipos

Vista de directorio de todos los equipos participantes en el torneo activo, disponible para el rol de Organizador.

**Tarjetas de equipo enriquecidas:** Cada equipo se presenta en una **card** con escudo, nombre, capitán asignado, posición en tabla (`#1`, `#2`...) y métricas de rendimiento (puntos, victorias, jugadores). El indicador de **Rendimiento** clasifica al equipo cualitativamente (`Excelente`, `Regular`, `Bajo`) con color semántico.

**Búsqueda global:** La barra de búsqueda en tiempo real filtra equipos por nombre sin recarga de página, parte del sistema de **filtros globales** ahora completamente operativo.

> 🔧 **Corrección:** El botón `Ver Equipo` en cada card ahora abre correctamente el detalle mediante **Floating Card** sin redirección de página completa. Previamente redirigía a una ruta no implementada.

![img_4.png](img_4.png)
---

### Módulo 5 — Portal de Pagos

Permite cargar comprobantes de pago vía Nequi, consultar el estado de verificación y revisar el historial de envíos recientes.

**Flujo de verificación guiado:** El portal presenta en paralelo el formulario de carga (drag & drop de imagen JPG/PNG) y un panel de **Proceso de Verificación** con los tres pasos requeridos, el monto de inscripción y el número de Nequi oficial del torneo. El tiempo de revisión garantizado es de 24 horas.

> 🔧 **Corrección:** El botón `Enviar Verificación` ahora implementa correctamente los estados `loading` y `disabled` durante el procesamiento, con mensaje de confirmación en tiempo real. Anteriormente el botón permanecía activo permitiendo envíos duplicados.

![img_5.png](img_5.png)
---

### Módulo 6 — Panel del Organizador

Vista administrativa exclusiva para el rol de Organizador. Centraliza la gestión operativa del torneo activo.

**KPIs operativos:** Cuatro tarjetas de métricas en tiempo real: Torneos Activos, Equipos Inscritos, Partidos Programados y Pagos Pendientes, ofreciendo visibilidad inmediata del estado general.

**Gestión de tareas prioritarias:** El panel lateral de **Tareas Pendientes** lista las acciones urgentes del organizador con etiquetas de prioridad (`Alta`, `Media`) y botones de resolución directa (`Marcar como completada`).

> 🔧 **Correcciones críticas:** Se activaron funcionalmente **todos los controles del Panel del Organizador** que permanecían bloqueados o sin *binding* de datos en la iteración anterior:
> - Botón `+ Crear Torneo`: ahora abre el formulario de creación con estados `loading`/`disabled` y confirmación al guardar.
> - Botón `Configurar` por torneo: vinculado correctamente a la vista de configuración.
> - Botón `Ver Detalles`: despliega el detalle del torneo mediante Floating Card sin redirección.
> - Sistema de **filtros globales** (por fecha, estado, categoría): habilitado en su totalidad.

<div align="center"><img src="docs/design/Organizador.png" alt="Panel del Organizador" width="760"/></div>

---

### Módulo 7 — Alineaciones Tácticas

Permite al capitán construir la alineación para cada partido: seleccionar titulares, elegir formación y posicionar jugadores en el campo de forma visual e interactiva.

**Creador de Alineación rediseñado — Fútbol 7:** El visualizador fue completamente **refactorizado** hacia un modelo de campo con perspectiva realista y soporte nativo para **formaciones de 7 jugadores**. Las formaciones disponibles (`3-2-1`, `2-3-1`, `2-2-2`, `1-3-2`) se seleccionan con un solo clic desde la barra superior, actualizando dinámicamente las posiciones base en el campo.

**Mecánica drag & drop intuitiva:** Los jugadores se arrastran desde el panel **Banca / Plantilla** (lateral derecho) hacia sus posiciones en el campo. Cada ficha de jugador identifica visualmente su posición mediante código de color (🟡 POR, 🔵 DEF, 🟢 MED, 🔴 DEL) y número de dorsal. El contador de jugadores posicionados (`0/7`) actualiza en tiempo real.

**Leyenda de posiciones y acciones rápidas:** La barra de leyenda y los botones `Restablecer` y `Guardar Formación` completan el flujo táctico sin salir de la vista.

> 🔧 **Corrección:** El botón `Guardar Formación` ahora persiste correctamente el estado de la alineación y muestra confirmación. Anteriormente el guardado fallaba silenciosamente sin retroalimentación al usuario.

![img_6.png](img_6.png)
---

### Módulo 8 — Tabla de Posiciones y Goleadores

Calcula automáticamente la clasificación general de la fase de grupos y expone el ranking de máximos goleadores del torneo.

**Vista dual:** La pantalla combina la **Clasificación General** completa (PJ, G, E, P, GF, GC, DG, PTS) con las medallas de posición para el podio (🥇🥈🥉), y el panel lateral de **Goleadores** con nombre, equipo y conteo de goles por jugador.

**Selector de torneo:** Un desplegable en la esquina superior derecha permite cambiar el torneo en consulta sin abandonar la vista, parte del sistema de filtros globales activado en esta iteración.

> 🔧 **Corrección:** Los indicadores de equipo en forma de punto verde (●) para los líderes del torneo ahora se renderizan correctamente en todos los estados de la tabla.

<div align="center"><img src="docs/design/Llaves.png" alt="Tabla de Posiciones y Goleadores" width="760"/></div>

---

### Módulo 9 — Fase Eliminatoria (Llaves)

Genera y visualiza el cuadro de llaves eliminatorias desde cuartos de final hasta la gran final, con actualización automática tras cada resultado registrado.

**Bracket progresivo:** Las llaves se presentan en un flujo horizontal **Cuartos de Final → Semifinales → Final**, donde cada cruce muestra equipos, marcador final (`FIN`) o estado pendiente (`Por definir`), hora y fecha del encuentro. Los resultados clasificados progresan automáticamente al cruce siguiente.

**Indicadores de estado por partido:** Cada tarjeta de encuentro distingue entre partidos finalizados (marcador numérico), programados (hora/fecha) y por definir, manteniendo claridad visual en todas las fases simultáneamente.

<div align="center"><img src="docs/design/Estadisticas.png" alt="Fase Eliminatoria - Llaves" width="760"/></div>

---

## 7. Últimas Actualizaciones de UX/UI

Esta sección consolida las mejoras implementadas en la fase de **prototipado de alta fidelidad, corrección de errores y optimización de experiencia**:

### Mejoras de Experiencia e Interfaz

| Área | Mejora | Impacto |
|---|---|---|
| **Onboarding** | Login con collage dinámico, overlays y blur | Mayor engagement en primer contacto |
| **Roles** | Indicador de rol activo persistente en navbar | Elimina ambigüedad de contexto de usuario |
| **Iconografía** | Revisión y mejora de iconos en módulos de navegación y tarjetas | Mayor coherencia visual y legibilidad |
| **Navegación** | Floating Cards + Bottom Sheets en vistas de Detalle | Elimina redirecciones, preserva contexto |
| **Interactividad** | Estados `loading` / `disabled` en acciones críticas | Previene duplicados, mejora feedback |
| **Empty States** | Mensajes guía para jugadores sin equipo | Reduce fricción en onboarding deportivo |
| **Perfil** | Panel de estadísticas con deltas por jornada | Visibilidad individual en tiempo real |
| **Alineaciones** | Drag & drop intuitivo con formaciones de 7 y código de color por posición | Flujo táctico completo y sin fricción |

### Correcciones Críticas (QA)

| Módulo | Bug corregido |
|---|---|
| **Registro** | Formulario no enviable con "Tipo de Usuario" en valor por defecto |
| **Perfil de Jugador** | Botones de edición bloqueados incorrectamente en carga inicial |
| **Panel Principal** | Tabla de posiciones vacía en primera carga con sesión activa |
| **Equipos** | Botón `Ver Equipo` redirigía a ruta no implementada |
| **Portal de Pagos** | Botón `Enviar Verificación` permitía envíos duplicados |
| **Alineaciones** | `Guardar Formación` fallaba silenciosamente sin confirmación |
| **Panel Organizador** | Todos los controles del panel sin binding de datos ni funcionalidad |
| **Filtros Globales** | Sistema de filtros (fecha, estado, categoría) completamente inoperativo |

---

<div align="center">

**TECHCUP FÚTBOL** · Escuela Colombiana de Ingeniería Julio Garavito · Proyecto Zeus-Codensa


</div>