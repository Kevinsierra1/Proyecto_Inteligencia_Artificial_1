AgendaBot
=========

Kevin Sierra 
Julian Santamaria

Bot conversacional de Telegram para organizar citas, tareas y recordatorios mediante menús numéricos intuitivos. Construido con n8n y Google Sheets como base de datos.
📋 Tabla de Contenidos

----------------------

* Características Principales
* Requisitos Previos
* Instalación y Configuración
* Uso del Bot
* Estructura de Datos
* Arquitectura Técnica
* Documentación Adicional

✨ Características Principales
-----------------------------

### Navegación Intuitiva

* **Menús numéricos**: el usuario selecciona opciones escribiendo números
* **Flujos guiados paso a paso**: wizard que acompaña al usuario en cada proceso
* **Navegación clara**: opciones siempre visibles con sugerencias recomendadas
* **Comandos de control**: volver atrás o cancelar en cualquier momento

### Gestión de Citas

Agenda completa con las siguientes funcionalidades:

* ✅ **Agendar nueva cita** - Proceso guiado en 6 pasos:
  
  1. Fecha (formato AAAA-MM-DD)
  2. Hora (formato HH:MM)
  3. Nombre del cliente/persona
  4. Motivo de la cita
  5. Canal (Presencial, Virtual o Llamada)
  6. Confirmación final (Confirmar, Editar o Cancelar)

* 📅 **Consultar agenda** - Visualizar todas las citas programadas

* 🔄 **Acciones futuras** - Reprogramar, cancelar y completar citas (en desarrollo)

**Validaciones incluidas:**

* Formato correcto de fecha y hora
* Prevención de citas en fechas pasadas
* Detección automática de conflictos de horario
* Confirmación obligatoria antes de guardar

### Gestión de Tareas

Sistema completo para administrar pendientes:

* ➕ **Crear tarea** - Alta rápida de nuevas tareas
* 📝 **Listar tareas pendientes** - Visualización de tareas activas
* ✏️ **Gestión de estado** - Control del ciclo de vida de cada tarea

### Automatización Inteligente

* 📨 **Resumen diario**: envío automático programado vía Telegram con:
  * Citas del día
  * Tareas pendientes

### Seguridad y Permisos

* 🔐 **Control de acceso** - Lista blanca de usuarios autorizados
* 👤 **Roles de usuario** - Soporte para permisos administrativos
* 🚫 **Bloqueo automático** - Respuesta de acceso denegado para usuarios no autorizados

### Calidad y Trazabilidad

* 🛡️ **Manejo de errores** - Validación de opciones inválidas con mensajes claros
* 📊 **Registro de actividad** - Logs automáticos de todas las interacciones:
  * Pantalla actual del usuario
  * Opción seleccionada
  * Resultado de la acción
  * Timestamp completo

🔧 Requisitos Previos
---------------------

* Cuenta de Telegram

📱 Uso del Bot
--------------

### Inicio

1. Abre Telegram y busca el bot
2. Envía `/start` o cualquier mensaje
3. El bot verificará tus permisos y mostrará el menú principal

### Navegación

* Escribe el **número** de la opción deseada
* Sigue las instrucciones paso a paso
* Usa las opciones de navegación (Volver, Cancelar) cuando lo necesites

### Ejemplo: Agendar una Cita

    Bot: ¿Qué deseas hacer?
         1. Agenda
         2. Tareas
         [Opción recomendada: 1]
    
    Tú: 1
    
    Bot: Menú de Agenda
         1. Agendar nueva cita
         2. Consultar agenda
         3. Volver
         [Opción recomendada: 1]
    
    Tú: 1
    
    Bot: Paso 1/6 - Fecha
         Ingresa la fecha (AAAA-MM-DD)
    
    Tú: 2026-01-20
    
    Bot: Paso 2/6 - Hora
         Ingresa la hora (HH:MM)
    
    Tú: 10:30
    
    [... continúa el proceso hasta confirmar]

📊 Estructura de Datos
----------------------

### Base de Datos (Google Sheets)

El sistema utiliza las siguientes hojas:

| Hoja            | Propósito                             | Estado   |
| --------------- | ------------------------------------- | -------- |
| **CITAS**       | Almacenamiento de citas agendadas     | ✅ Activa |
| **TAREAS**      | Gestión de tareas y pendientes        | ✅ Activa |
| **HABITOS**     | Seguimiento de hábitos                | ✅ Activa |
| **LISTAS**      | Organización de listas personalizadas | ✅ Activa |
| **LISTA_ITEMS** | Items individuales de listas          | ✅ Activa |
| **USUARIOS**    | Control de acceso y permisos          | ✅ Activa |
| **REGISTROS**   | Bitácora completa de actividad        | ✅ Activa |
| **SESIONES**    | Estado conversacional de cada usuario | ✅ Activa |

> 💡 **Nota importante**: La hoja **SESIONES** es el cerebro del bot. Almacena la pantalla actual, paso del wizard y datos temporales de cada usuario.

🏗️ Arquitectura Técnica
------------------------

### Flujo de Procesamiento

    graph TD
        A[Mensaje de Telegram] --> B{Verificar Permisos}
        B -->|No Autorizado| C[Respuesta: Acceso Denegado]
        B -->|Autorizado| D[Consultar Sesión Actual]
        D --> E{Determinar Contexto}
        E -->|Menú Principal| F[Procesar Opción Principal]
        E -->|Menú Agenda| G[Procesar Opción Agenda]
        E -->|Wizard Cita| H[Procesar Paso Actual]
        E -->|Menú Tareas| I[Procesar Opción Tareas]
        F --> J[Actualizar Sesión]
        G --> J
        H --> J
        I --> J
        J --> K[Registrar Log]
        K --> L[Enviar Respuesta]

### Componentes del Sistema

1. **Receptor de Telegram**: captura mensajes entrantes
2. **Verificador de Permisos**: valida acceso del usuario
3. **Gestor de Sesiones**: mantiene el estado conversacional
4. **Router de Menús**: dirige a la lógica correspondiente
5. **Validadores**: verifican formato y reglas de negocio
6. **Gestor de Datos**: interactúa con Google Sheets
7. **Logger**: registra todas las interacciones
8. **Programador**: ejecuta tareas automáticas (resumen diario)

### 

--------------------------

### Archivos del Proyecto

    AgendaBot/
    ├── README.md                              # Este archivo
    ├── documentos/
    │   └── Documentacion.md                      # Documentación técnica detallada
    ├── flujos_de_trabajo/
    │   └── AgendaBot_Workflow.json           # Workflow de n8n
    └──     

### Documentación Técnica

Para información detallada sobre:

* Reglas de negocio completas
* Especificaciones técnicas de cada módulo
* Diagramas de flujo detallados
* Casos de uso y validaciones

Consulta: AgendaBot.md

---------- 

**Desarrollado con usando n8n y Google Sheets**