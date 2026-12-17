# FutbolWebApp

Aplicación web de gestión deportiva desarrollada en **DataFlex (WebApp Drilldown)** conectada a una base de datos **MySQL / MariaDB**.

## Funcionalidades implementadas

### Sprint 1 — Estructura base y vistas principales
* **Dashboard** personalizado con acceso rápido a todas las entidades.
* **Data Dictionaries** y vistas **Select / Zoom** para la gestión completa (CRUD) de:
  * Ligas (`SelectLiga` / `ZoomLiga`)
  * Equipos (`SelectEquipo` / `ZoomEquipo`)
  * Jugadores (`SelectJugador` / `ZoomJugador`)
  * Entrenadores (`SelectEntrenador` / `ZoomEntrenador`)
  * Posiciones (`SelectPosicion` / `ZoomPosicion`)

### Sprint 2 — Navegación Drilldown y mejoras funcionales
* **Navegación relacional** configurada entre vistas (`nfFromMain`, `nfFromParent`, `nfFromChild` y `nfUndefined`).
* **Lista de equipos por liga** integrada directamente dentro de `ZoomLiga`.
* **Títulos dinámicos** en la cabecera y ruta de navegación (*breadcrumb*) para `ZoomJugador` (`Jugador: [Nombre Apellido]`) y `ZoomEntrenador` (`Entrenador: [Nombre Apellido]`) mediante `OnPostFind`.
* **Carga automática de posiciones** en `ZoomJugador` consultando la tabla intermedia `jugadorposicion`.
* **Arquitectura limpia de objetos web** usando `Register_Object` en lugar de inclusiones cruzadas `Use *.wo`, y `.gitignore` configurado para excluir binarios, cachés y sesiones locales de DataFlex.

### Sprint 4 — Control de datos y validaciones (DD1)
* **Protección de claves y campos en Data Dictionaries:**
  * Claves primarias protegidas mediante `Key_Field_State`.
  * Bloqueo de edición en campos `Nombre` (y `Apellido`) mediante `DD_NOPUT`.
  * Marcado de campos obligatorios (`DD_REQUIRED`) según las restricciones `NOT NULL` de la base de datos.
* **Desvinculación de entrenadores (`NULL`):** botón **Despedir** en `ZoomEntrenador` para dejar al entrenador sin equipo asignado.
* **Validación de nacionalidades:** integración de las 19 nacionalidades actuales en `CodeMast` / `CodeType` (`NAC`), enlazadas mediante desplegables `cWebCombo` en `ZoomEntrenador` y `ZoomJugador`.
* **Control de límite de equipos por liga (`MAXLIGAS`):** validación en `cequipoDataDictionary.dd` (`Validate_Save`) para impedir asignar o cambiar un equipo a una liga que ya ha alcanzado su máximo (`liga.EquiposMax`).

### Sprint 5 — Gestión de posiciones por jugador (`JugadorPosición`)
* **Vista de detalle (`ZoomJugador`):**
  * Botón **Editar Posiciones** con navegación *drilldown* hacia `SelectJugadorPosicion`.
  * Lista embebida (`cWebList`) debajo del botón mostrando las posiciones asignadas al jugador actual.
* **Vista de asignación múltiple (`SelectJugadorPosicion`):**
  * Doble lista (`Todas las posiciones` y `Posiciones del jugador`) cargadas mediante `OnManualLoadData` para evitar errores de caché al refrescar tras eliminar registros.
  * Botón **Añadir posición** con validación previa para impedir duplicados en la tabla intermedia `jugadorposicion`.
  * Botón **Borrar posición** para desvincular la posición seleccionada del jugador.
* **Integración en `WebApp.src`:** vista registrada en la aplicación y accesible únicamente desde `ZoomJugador` (oculta del menú lateral principal).

### Sprint 6 – Filtros avanzados (En progreso)
* **Filtros combinados en `SelectJugador` y `SelectEntrenador`:**
  * Desplegables `cWebCombo` de **Nacionalidad**, **Equipo** y **Liga** con carga mediante `OnFill` y recarga dinámica en `OnChange`.
  * Restricciones (`OnConstrain`) repartidas entre el Data Dictionary principal y `oequipo_DD` para evitar errores de filtrado en tablas relacionadas.
  * Refresco limpio de la lista mediante `AplicarFiltros` (`Rebuild_Constraints`, `Clear_All` y `MovetoFirstRow`) para evitar registros previos pegados en el búfer.
* **Pendiente:** carpetas `blanco` y `negro` junto con la vista `SubirFiles.wo` para subida de archivos `.pdf` (botón y áreas *drag & drop*).

## Estructura del proyecto
* `AppSrc/` — Vistas web (`.wo`) y punto de entrada (`WebApp.src`).
* `DDSrc/` — Data Dictionaries (`.dd`) y definiciones de tablas (`.fd`).
* `AppHtml/` — Recursos web, temas y hojas de estilo (`application.css`).
* `Data/` — Archivos de configuración de conexión y tablas locales de DataFlex.
