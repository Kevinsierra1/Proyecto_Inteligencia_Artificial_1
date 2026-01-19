AgendaBot — Documentación Técnica
=================================

> **Especificación completa del sistema basada en requerimientos funcionales**

Tabla de Contenidos
-------------------

1. Resumen Ejecutivo
2. Principios de Diseño Conversacional
3. Modelo de Datos
4. Arquitectura de Estados
5. Mensajes del Sistema
6. Navegación y Menús
7. Flujo de Agendamiento
8. Automatizaciones
9. Seguridad y Permisos
10. Plan de Pruebas

* * *

1. Resumen Ejecutivo

--------------------

**Artículo 1 | Descripción General**

AgendaBot es un asistente conversacional implementado en Telegram que permite a los usuarios gestionar citas, tareas y automatizaciones mediante una interfaz de menús numéricos.

### Stack Tecnológico

| Componente       | Tecnología            | Versión | Propósito                              |
| ---------------- | --------------------- | ------- | -------------------------------------- |
| **Interfaz**     | Telegram Bot API      | Latest  | Canal de comunicación con usuarios     |
| **Orquestador**  | n8n Community Edition | v2.3.4  | Motor de lógica de negocio y workflows |
| **Persistencia** | Google Sheets         | API v4  | Base de datos y almacenamiento         |

### Restricciones Técnicas

**Artículo 2 | Limitaciones del Sistema**

El sistema **NO utiliza**:

* ❌ n8n Cloud (solo Community Edition)
* ❌ APIs que requieran tarjeta de crédito
* ❌ Modelos de lenguaje entrenados
* ❌ Embeddings o vectorización
* ❌ RAG (Retrieval-Augmented Generation)
* ❌ Bases de datos tradicionales (SQL/NoSQL)

* * *

2. Principios de Diseño Conversacional

--------------------------------------

**Artículo 3 y 5 | Filosofía de Interacción**

### Reglas de Oro

1. **El usuario decide** → Todas las acciones se realizan eligiendo números
2. **El bot guía** → Explica contexto, opciones y consecuencias
3. **Claridad absoluta** → Opciones siempre visibles y numeradas
4. **Sin ambigüedad** → El bot nunca asume intención del usuario
5. **Siempre hay salida** → Opción para volver o cancelar en todo momento

### Anatomía de un Mensaje del Bot

Todos los mensajes del sistema siguen esta estructura:
    [1] Saludo contextual y cercano
    [2] Explicación breve del contexto actual
    [3] Opciones numeradas disponibles
    [4] Sugerencia de opción recomendada
    [5] Instrucción clara para continuar o salir

**Ejemplo:**
    ¡Hola María! 👋
    Estás en el menú de Agenda. Desde aquí puedes gestionar todas tus citas.
    1. Agendar una nueva cita
    2. Consultar tu agenda
    3. Reprogramar una cita
    4. Cancelar una cita
    5. Marcar una cita como completada
    6. Volver al menú principal

    💡 Opción recomendada: 1 (Agendar nueva cita)

    Escribe el número de tu elección o '6' para volver.

* * *

3. Modelo de Datos

------------------

**Artículo 4 | Estructura de Google Sheets**

### Diagrama de Hojas

    Google Sheets Document
    ├── CITAS              (Gestión de citas)
    ├── TAREAS             (Gestión de tareas)
    ├── HABITOS            (Tracking de hábitos)
    ├── LISTAS             (Listas personalizadas)
    ├── LISTA_ITEMS        (Items de listas)
    ├── USUARIOS           (Control de acceso)
    ├── REGISTROS          (Auditoría)
    └── SESIONES           (Estado conversacional)

### Esquemas de Datos

#### 3.1 Hoja: CITAS

**Propósito:** Almacenar todas las citas agendadas por los usuarios.

| Campo                | Tipo     | Descripción                   | Ejemplo                                    |
| -------------------- | -------- | ----------------------------- | ------------------------------------------ |
| `id_cita`            | String   | Identificador único           | `CITA-001`                                 |
| `fecha`              | Date     | Fecha de la cita (AAAA-MM-DD) | `2026-01-20`                               |
| `hora`               | Time     | Hora de la cita (HH:MM)       | `14:30`                                    |
| `nombre`             | String   | Nombre del cliente/persona    | `Juan Pérez`                               |
| `motivo`             | String   | Razón de la cita              | `Consulta inicial`                         |
| `canal`              | Enum     | Modalidad de atención         | `Presencial` \| `Virtual` \| `Llamada`     |
| `estado`             | Enum     | Estado actual                 | `pendiente` \| `completada` \| `cancelada` |
| `creado_por`         | String   | Telegram ID del creador       | `123456789`                                |
| `timestamp_creacion` | DateTime | Fecha/hora de creación        | `2026-01-16T10:30:00Z`                     |

#### 3.2 Hoja: TAREAS

**Propósito:** Gestionar tareas y pendientes de los usuarios.

| Campo            | Tipo   | Descripción             | Ejemplo                                      |
| ---------------- | ------ | ----------------------- | -------------------------------------------- |
| `id_tarea`       | String | Identificador único     | `TAREA-001`                                  |
| `titulo`         | String | Descripción de la tarea | `Revisar propuesta de cliente`               |
| `prioridad`      | Enum   | Nivel de prioridad      | `alta` \| `media` \| `baja`                  |
| `estado`         | Enum   | Estado actual           | `pendiente` \| `en_progreso` \| `completada` |
| `fecha_objetivo` | Date   | Fecha límite (opcional) | `2026-01-25`                                 |
| `creado_por`     | String | Telegram ID del creador | `123456789`                                  |

#### 3.3 Hoja: HABITOS

**Propósito:** Rastrear hábitos y rutinas (preparado para expansión futura).

| Campo               | Tipo   | Descripción                          |
| ------------------- | ------ | ------------------------------------ |
| `id_habito`         | String | Identificador único                  |
| `nombre`            | String | Nombre del hábito                    |
| `frecuencia`        | Enum   | `diario` \| `semanal` \| `mensual`   |
| `hora_recordatorio` | Time   | Hora preferida de recordatorio       |
| `estado`            | Enum   | `activo` \| `pausado` \| `archivado` |

#### 3.4 Hoja: LISTAS y LISTA_ITEMS

**Propósito:** Gestionar listas personalizadas (preparado para expansión futura).

**LISTAS:**

| Campo          | Tipo   | Descripción                                   |
| -------------- | ------ | --------------------------------------------- |
| `id_lista`     | String | Identificador único                           |
| `nombre_lista` | String | Título de la lista                            |
| `tipo`         | Enum   | `compras` \| `proyectos` \| `ideas` \| `otro` |
| `creado_por`   | String | Telegram ID del creador                       |

**LISTA_ITEMS:**

| Campo      | Tipo   | Descripción                 |
| ---------- | ------ | --------------------------- |
| `id_item`  | String | Identificador único         |
| `id_lista` | String | Referencia a LISTAS         |
| `item`     | String | Contenido del item          |
| `estado`   | Enum   | `pendiente` \| `completado` |

#### 3.5 Hoja: USUARIOS

**Propósito:** Control de acceso y gestión de permisos.

| Campo           | Tipo    | Descripción            | Ejemplo              |
| --------------- | ------- | ---------------------- | -------------------- |
| `telegram_user` | String  | ID de Telegram (único) | `123456789`          |
| `nombre`        | String  | Nombre del usuario     | `María García`       |
| `rol`           | Enum    | Nivel de acceso        | `admin` \| `usuario` |
| `permitido`     | Boolean | Acceso autorizado      | `TRUE` \| `FALSE`    |

#### 3.6 Hoja: REGISTROS

**Propósito:** Auditoría completa de interacciones con el bot.

| Campo            | Tipo     | Descripción               | Ejemplo                |
| ---------------- | -------- | ------------------------- | ---------------------- |
| `timestamp`      | DateTime | Momento de la interacción | `2026-01-16T10:30:00Z` |
| `telegram_user`  | String   | ID del usuario            | `123456789`            |
| `pantalla`       | String   | Contexto actual           | `WIZARD_CITA`          |
| `opcion_elegida` | String   | Input del usuario         | `1`                    |
| `resultado`      | String   | Resultado de la acción    | `Paso 1 completado`    |

#### 3.7 Hoja: SESIONES

**Propósito:** Mantener el estado conversacional de cada usuario (cerebro del bot).

| Campo                          | Tipo     | Descripción         | Ejemplo                                 |
| ------------------------------ | -------- | ------------------- | --------------------------------------- |
| `telegram_user`                | String   | ID del usuario (PK) | `123456789`                             |
| `pantalla_actual`              | Enum     | Menú/wizard activo  | `WIZARD_CITA`                           |
| `paso_actual`                  | String   | Paso del wizard     | `"3"`                                   |
| `datos_parciales`              | JSON     | Datos temporales    | `{"fecha":"2026-01-20","hora":"14:30"}` |
| `timestamp_ultima_interaccion` | DateTime | Última actividad    | `2026-01-16T10:30:00Z`                  |

* * *

4. Arquitectura de Estados

--------------------------

**Requerimiento Técnico | Máquina de Estados Conversacional**

### Ciclo de Procesamiento de Mensajes

    graph TD
        A[Mensaje entrante de Telegram] --> B[1. Normalizar mensaje]
        B --> C[2. Validar permisos en USUARIOS]
        C --> D{Usuario permitido?}
        D -->|NO| E[Respuesta: Acceso denegado]
        D -->|SÍ| F[3. Consultar/Crear sesión en SESIONES]
        F --> G[4. Leer pantalla_actual y paso_actual]
        G --> H[5. Enrutar según contexto]
        H --> I{Tipo de pantalla}
        I -->|MENU_PRINCIPAL| J[Procesar menú principal]
        I -->|MENU_AGENDA| K[Procesar menú agenda]
        I -->|WIZARD_CITA| L[Procesar paso de wizard]
        I -->|MENU_TAREAS| M[Procesar menú tareas]
        J --> N[6. Actualizar SESIONES]
        K --> N
        L --> N
        M --> N
        N --> O[7. Registrar en REGISTROS]
        O --> P[8. Enviar respuesta a Telegram]
        E --> O

### Estados de Pantalla Disponibles

| Constante            | Descripción                  | Transiciones Permitidas            |
| -------------------- | ---------------------------- | ---------------------------------- |
| `MENU_PRINCIPAL`     | Menú raíz del sistema        | → Cualquier menú/wizard            |
| `MENU_AGENDA`        | Menú de gestión de citas     | → WIZARD_CITA, MENU_PRINCIPAL      |
| `WIZARD_CITA`        | Flujo guiado de agendamiento | → MENU_AGENDA (cancelar/completar) |
| `MENU_TAREAS`        | Menú de gestión de tareas    | → WIZARD_TAREA, MENU_PRINCIPAL     |
| `WIZARD_TAREA`       | Flujo de creación de tarea   | → MENU_TAREAS                      |
| `MENU_RECORDATORIOS` | Gestión de recordatorios     | → MENU_PRINCIPAL                   |
| `MENU_HABITOS`       | Gestión de hábitos           | → MENU_PRINCIPAL                   |
| `MENU_LISTAS`        | Gestión de listas            | → MENU_PRINCIPAL                   |
| `MENU_INFORMES`      | Visualización de reportes    | → MENU_PRINCIPAL                   |
| `MENU_CONFIG`        | Configuración de usuario     | → MENU_PRINCIPAL                   |
| `MENU_ADMIN`         | Panel administrativo         | → MENU_PRINCIPAL (solo admin)      |

### Campos Críticos en SESIONES

    {
      "telegram_user": "123456789",
      "pantalla_actual": "WIZARD_CITA",
      "paso_actual": "3",
      "datos_parciales": {
        "fecha": "2026-01-20",
        "hora": "14:30",
        "nombre": "Juan Pérez"
        // ... se acumulan mientras avanza el wizard
      },
      "timestamp_ultima_interaccion": "2026-01-16T10:30:00Z"
    }

* * *

5. Mensajes del Sistema

-----------------------

### 5.1 Mensaje de Bienvenida

**Artículo 6 | Condiciones de Activación**

Este mensaje se envía cuando:

* ✅ El usuario escribe por primera vez
* ✅ No existe sesión activa en SESIONES
* ✅ El usuario escribe `0` en el Menú Principal (Ayuda)
* ✅ El usuario escribe `hola`, `menu` o `/start`

**Contenido del Mensaje:**
    ¡Bienvenido/a a AgendaBot! 👋
    Soy tu asistente personal para organizar tu día a día. 
    Puedo ayudarte a gestionar:
    📅 MENÚ PRINCIPAL

    0. Ayuda (mostrar este mensaje)
    1. Agenda (gestionar citas)
    2. Tareas (crear y seguir pendientes)
    3. Recordatorios (programar alertas)
    4. Hábitos (seguimiento de rutinas)
    5. Listas (crear listas personalizadas)
    6. Informes (ver estadísticas)
    7. Configuración (ajustar preferencias)
    8. Administrador (panel de control)

    💡 Opción recomendada: 1 (Agenda)

    📌 Consejo rápido: Escribe solo el número de la opción que deseas. 
    Por ejemplo, si quieres agendar una cita, escribe '1'.

    ¿Qué te gustaría hacer?

### 5.2 Mensaje de Opción Inválida

**Artículo 7 | Manejo Global de Errores**

Este mensaje se muestra cuando el usuario ingresa:

* ❌ Un número fuera del rango de opciones disponibles
* ❌ Texto no numérico cuando se espera un número
* ❌ Formato inválido en campos específicos

**Plantilla del Mensaje:**
    ❌ Ups, esa opción no existe en este menú.
    📍 Estás en: {NOMBRE_PANTALLA_ACTUAL}
    🔢 Opciones válidas: {RANGO_MINIMO} - {RANGO_MAXIMO}
    {LISTA_DE_OPCIONES_DISPONIBLES}

    Por favor, elige una opción válida escribiendo su número.

**Ejemplo Real:**
    ❌ Ups, esa opción no existe en este menú.
    📍 Estás en: Menú de Agenda
    🔢 Opciones válidas: 1 - 6
    1. Agendar una nueva cita
    2. Consultar tu agenda
    3. Reprogramar una cita
    4. Cancelar una cita
    5. Marcar una cita como completada
    6. Volver al menú principal

    Por favor, elige una opción válida escribiendo su número.

* * *

6. Navegación y Menús

---------------------

### 6.1 Menú Principal

**Artículo 8 | Pantalla Raíz**

**Configuración:**

* **Pantalla:** `MENU_PRINCIPAL`
* **Opciones:** 0 - 8
* **Sugerencia:** Opción 1 (Agenda)
* **Comportamiento:** Hub central para acceder a todas las funcionalidades

**Estructura:**

| Opción | Etiqueta      | Pantalla Destino           | Disponibilidad   |
| ------ | ------------- | -------------------------- | ---------------- |
| 0      | Ayuda         | `MENU_PRINCIPAL` (recarga) | Todos            |
| 1      | Agenda        | `MENU_AGENDA`              | Todos            |
| 2      | Tareas        | `MENU_TAREAS`              | Todos            |
| 3      | Recordatorios | `MENU_RECORDATORIOS`       | Todos            |
| 4      | Hábitos       | `MENU_HABITOS`             | Todos            |
| 5      | Listas        | `MENU_LISTAS`              | Todos            |
| 6      | Informes      | `MENU_INFORMES`            | Todos            |
| 7      | Configuración | `MENU_CONFIG`              | Todos            |
| 8      | Administrador | `MENU_ADMIN`               | Solo `rol=admin` |

### 6.2 Menú Agenda

**Artículo 9 | Gestión de Citas**

**Configuración:**

* **Pantalla:** `MENU_AGENDA`
* **Opciones:** 1 - 6
* **Sugerencia:** Opción 1 (Agendar nueva cita)

**Mensaje Completo:**
    📅 MENÚ DE AGENDA
    Gestiona todas tus citas desde aquí:
    1. Agendar una nueva cita
    2. Consultar tu agenda
    3. Reprogramar una cita
    4. Cancelar una cita
    5. Marcar una cita como completada
    6. Volver al menú principal

    💡 Opción recomendada: 1 (Agendar nueva cita)

    Escribe el número de tu elección.

**Flujo de Opciones:**

| Opción | Acción                         | Siguiente Pantalla        | Estado         |
| ------ | ------------------------------ | ------------------------- | -------------- |
| 1      | Iniciar wizard de agendamiento | `WIZARD_CITA` (paso 1)    | ✅ Implementado |
| 2      | Listar citas del usuario       | `MENU_AGENDA` (con lista) | ✅ Implementado |
| 6      | Regresar                       | `MENU_PRINCIPAL`          | ✅ Implementado |

* * *

7. Flujo de Agendamiento

------------------------

**Artículo 10 | Wizard de Nueva Cita**

### Configuración General

* **Pantalla:** `WIZARD_CITA`
* **Pasos totales:** 6
* **Comando de cancelación:** `9` (disponible en pasos 1-5)
* **Persistencia:** Los datos se acumulan en `SESIONES.datos_parciales`

### Diagrama de Flujo

    graph TD
        A[MENU_AGENDA: Opción 1] --> B[WIZARD_CITA - Paso 1: Fecha]
        B -->|Input válido| C[WIZARD_CITA - Paso 2: Hora]
        B -->|Input = 9| Z[Cancelar → MENU_AGENDA]
        C -->|Input válido| D[WIZARD_CITA - Paso 3: Nombre]
        C -->|Input = 9| Z
        D -->|Input válido| E[WIZARD_CITA - Paso 4: Motivo]
        D -->|Input = 9| Z
        E -->|Input válido| F[WIZARD_CITA - Paso 5: Canal]
        E -->|Input = 9| Z
        F -->|Input válido| G[WIZARD_CITA - Paso 6: Confirmación]
        F -->|Input = 9| Z
        G -->|Opción 1| H[✅ Guardar en CITAS]
        G -->|Opción 2| B
        G -->|Opción 3| Z
        H --> I[Mensaje de éxito → MENU_AGENDA]

### Desglose de Pasos

#### Paso 1/6 — Fecha

**Objetivo:** Capturar la fecha de la cita
    📅 AGENDAR NUEVA CITA - Paso 1 de 6
    Por favor, ingresa la FECHA de tu cita.
    📌 Formato requerido: AAAA-MM-DD
    📌 Ejemplo: 2026-01-20

    ❌ Escribe '9' para cancelar y volver al menú de agenda.

    ¿Qué fecha necesitas?

**Validaciones:**

1. ✅ Formato correcto: `AAAA-MM-DD`
2. ✅ Fecha válida (no 30 de febrero, etc.)
3. ✅ No permitir fechas en el pasado (**Artículo 12**)

**Mensajes de Error:**
    ❌ Formato inválido
    La fecha debe estar en formato AAAA-MM-DD.
    Ejemplo correcto: 2026-01-20
    Por favor, intenta de nuevo.


    ❌ Fecha en el pasado

    No puedes agendar citas en fechas pasadas.
    La fecha debe ser HOY o posterior.

    Fecha actual: 2026-01-16

    Por favor, ingresa una fecha válida.

#### Paso 2/6 — Hora

**Objetivo:** Capturar la hora de la cita
    🕐 AGENDAR NUEVA CITA - Paso 2 de 6
    Por favor, ingresa la HORA de tu cita.
    📌 Formato requerido: HH:MM (formato 24 horas)
    📌 Ejemplo: 14:30 (2:30 PM)

    Fecha seleccionada: {FECHA_INGRESADA}

    ❌ Escribe '9' para cancelar y volver al menú de agenda.

    ¿A qué hora será?

**Validaciones:**

1. ✅ Formato correcto: `HH:MM`
2. ✅ Hora válida (00:00 - 23:59)
3. ✅ No permitir hora en el pasado si la fecha es hoy

**Mensaje de Error:**
    ❌ Formato inválido
    La hora debe estar en formato HH:MM (24 horas).
    Ejemplos correctos: 
      • 09:00 (9 de la mañana)
      • 14:30 (2:30 de la tarde)
      • 18:45 (6:45 de la tarde)
    Por favor, intenta de nuevo.

#### Paso 3/6 — Nombre

**Objetivo:** Capturar nombre del cliente/persona
    👤 AGENDAR NUEVA CITA - Paso 3 de 6
    ¿Cuál es el NOMBRE de la persona para esta cita?
    📌 Ejemplo: Juan Pérez, María García, etc.

    Fecha: {FECHA}
    Hora: {HORA}

    ❌ Escribe '9' para cancelar y volver al menú de agenda.

    ¿Con quién es la cita?

**Validaciones:**

1. ✅ No vacío
2. ✅ Longitud mínima: 2 caracteres

#### Paso 4/6 — Motivo

**Objetivo:** Capturar el motivo/asunto de la cita
    📝 AGENDAR NUEVA CITA - Paso 4 de 6
    ¿Cuál es el MOTIVO de esta cita?
    📌 Ejemplo: Consulta inicial, Revisión mensual, etc.

    Fecha: {FECHA}
    Hora: {HORA}
    Con: {NOMBRE}

    ❌ Escribe '9' para cancelar y volver al menú de agenda.

    ¿De qué se trata?

**Validaciones:**

1. ✅ No vacío
2. ✅ Longitud mínima: 3 caracteres

#### Paso 5/6 — Canal

**Objetivo:** Seleccionar modalidad de la cita
    📡 AGENDAR NUEVA CITA - Paso 5 de 6
    ¿Cómo será esta cita?
    1. Presencial (en persona)
    2. Virtual (videollamada)
    3. Llamada (teléfono)

    Fecha: {FECHA}
    Hora: {HORA}
    Con: {NOMBRE}
    Motivo: {MOTIVO}

    ❌ Escribe '9' para cancelar y volver al menú de agenda.

    Elige el canal (1, 2 o 3):

**Validaciones:**

1. ✅ Opción válida: 1, 2 o 3

**Mapeo de Valores:**

* `1` → `Presencial`
* `2` → `Virtual`
* `3` → `Llamada`

#### Paso 6/6 — Confirmación

**Objetivo:** Revisar y confirmar antes de guardar
    ✅ AGENDAR NUEVA CITA - Paso 6 de 6: CONFIRMACIÓN
    Por favor, revisa los datos de tu cita:
    📅 Fecha: {FECHA}
    🕐 Hora: {HORA}
    👤 Con: {NOMBRE}
    📝 Motivo: {MOTIVO}
    📡 Canal: {CANAL}

    ¿Todo está correcto?

    1. ✅ Confirmar y guardar
    2. ✏️ Editar información
    3. ❌ Cancelar y volver

    💡 Opción recomendada: 1 (Confirmar)

    Elige tu opción (1, 2 o 3):

**Acciones por Opción:**

| Opción | Acción              | Efecto                                                               |
| ------ | ------------------- | -------------------------------------------------------------------- |
| 1      | Confirmar y guardar | Valida conflictos → Guarda en CITAS → Mensaje de éxito               |
| 2      | Editar              | Reinicia wizard (paso 1) manteniendo `pantalla_actual = WIZARD_CITA` |
| 3      | Cancelar            | Limpia sesión → Regresa a `MENU_AGENDA`                              |

### Reglas de Negocio Críticas

**Artículo 12 | Validaciones Obligatorias**

#### Regla 1: No permitir fechas pasadas

    -- Pseudocódigo de validación
    IF fecha_ingresada < fecha_actual THEN
      RECHAZAR con mensaje de error
      MANTENER en paso 1
    END IF

#### Regla 2: Evitar doble reserva

**Proceso:**

1. Antes de guardar (después de confirmación)
2. Consultar CITAS filtrando:
   * `creado_por = usuario_actual`
   * `fecha = fecha_ingresada`
   * `hora = hora_ingresada`
   * `estado != "cancelada"`
3. Si existe registro: **RECHAZAR**

**Mensaje de Conflicto:**
    ⚠️ CONFLICTO DE HORARIO
    Ya tienes una cita agendada para:
    📅 {FECHA} a las 🕐 {HORA}
    Cita existente:
    👤 Con: {NOMBRE_EXISTENTE}
    📝 Motivo: {MOTIVO_EXISTENTE}

    ¿Qué deseas hacer?

    1. Cambiar la hora de la nueva cita
    2. Cambiar la fecha de la nueva cita
    3. Cancelar el agendamiento

    Elige tu opción (1, 2 o 3):

#### Regla 3: Confirmación obligatoria

❌ **NUNCA** guardar directamente después del paso 5  
✅ **SIEMPRE** mostrar resumen y esperar confirmación explícita (opción `1`)

### Mensaje de Éxito

**Artículo 10 | Confirmación de Creación**
    🎉 ¡CITA AGENDADA EXITOSAMENTE!
    Tu cita ha sido guardada con el ID: CITA-{NUMERO}
    📋 RESUMEN:
    📅 Fecha: {FECHA}
    🕐 Hora: {HORA}
    👤 Con: {NOMBRE}
    📝 Motivo: {MOTIVO}
    📡 Canal: {CANAL}

    ✅ Recibirás un recordatorio automático.

    ¿Qué deseas hacer ahora?

    1. Agendar otra cita
    2. Consultar tu agenda
    3. Volver al menú principal

    💡 Opción recomendada: 2 (Consultar agenda)

**Generación del ID:**

* Formato: `CITA-{contador}`
* Método: Timestamp + contador interno en n8n
* Ejemplo: `CITA-001`, `CITA-002`, etc.

* * *

8. Automatizaciones

-------------------

**Artículo 11 | Flujos Automatizados Obligatorios**

### 8.1 Componentes del Workflow

El workflow de n8n debe incluir estos módulos:

| #   | Componente               | Función                                     | Trigger                    |
| --- | ------------------------ | ------------------------------------------- | -------------------------- |
| 1   | **Enrutador Principal**  | Distribuir mensajes según `pantalla_actual` | Mensaje de Telegram        |
| 2   | **Mago de Agendamiento** | Procesar wizard completo de 6 pasos         | Opción 1 en MENU_AGENDA    |
| 3   | **Flujo de Tareas**      | Alta y listado de tareas                    | Opción 2 en MENU_PRINCIPAL |
| 4   | **Resumen Diario**       | Enviar reporte automático                   | Cron (programado)          |
| 5   | **Logger Universal**     | Registrar todas las interacciones           | Cada mensaje procesado     |

### 8.2 Enrutador Principal

**Lógica de Decisión:**
    // Pseudocódigo del enrutador
    switch(sesion.pantalla_actual) {
      case "MENU_PRINCIPAL":
        return procesarMenuPrincipal(input);
      case "MENU_AGENDA":
        return procesarMenuAgenda(input);
      case "WIZARD_C