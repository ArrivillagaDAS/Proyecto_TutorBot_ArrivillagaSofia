# TutorBot - Sistema Automatizado de Gestión de Tutorías Académicas 🤖📚

¡Bienvenido al repositorio oficial de **TutorBot**! Este proyecto implementa una solución inteligente y automatizada para la coordinación de asesorías académicas, conectando eficientemente a estudiantes con tutores a través de una interfaz conversacional en Telegram, impulsada por un **Agente de Inteligencia Artificial (Google Gemini)** orquestado en n8n, con persistencia de datos en Google Sheets.

---

## 👥 Integrantes del Proyecto
* **Angela Sofia de la Cruz Arrivillaga** - *Camper*

---

## 📝 Introducción
En el entorno educativo actual, la coordinación de asesorías académicas suele ser un proceso caótico y manual. Los estudiantes dependen de correos electrónicos o mensajes informales para encontrar un tutor, mientras que los tutores no tienen una agenda centralizada para gestionar su disponibilidad. Este proceso genera cruces de horarios, desatención de materias críticas y falta de trazabilidad.

**TutorBot** es una solución automatizada desarrollada en **n8n** que conecta a estudiantes con tutores mediante un **Agente de IA conversacional**, capaz de entender lenguaje natural, mantener el contexto de la conversación y decidir por sí mismo qué herramienta (consulta o escritura en la base de datos) necesita usar en cada momento. El sistema gestiona desde el registro del estudiante hasta la finalización de la tutoría, garantizando que cada materia cuente con el tutor adecuado en el horario disponible.

---

## 🎯 Objetivos del Proyecto
- **Desarrollar** un sistema automatizado para la gestión de tutorías académicas que integre Telegram, Google Sheets y un Agente de IA.
- **Implementar** un agente conversacional que identifique automáticamente si quien escribe es un estudiante o un tutor, y actúe en consecuencia.
- **Diseñar** una interfaz conversacional en Telegram en lenguaje natural (sin menús numéricos rígidos) para la autogestión del estudiante (registrarse, agendar, consultar, cancelar) y del tutor (confirmar/rechazar tutorías).
- **Automatizar** el control de estados de la tutoría (*Pendiente, Confirmada, Rechazada, Cancelada*).
- **Enviar** notificaciones automáticas por Telegram a estudiantes y tutores ante cada cambio de estado.
- **Recordar** automáticamente a los estudiantes sus tutorías programadas mediante un flujo programado diario.
- **Validar** disponibilidad en tiempo real para evitar cruces de agenda o doble reserva.

---

## ⚙️ Descripción del Sistema & Módulos

El sistema está compuesto por tres flujos (workflows) independientes dentro del mismo archivo n8n:

### 1. Flujo Principal — Conversación con el Agente de IA
Es el corazón del bot. Se dispara cada vez que alguien (estudiante o tutor) escribe al bot de Telegram:
- **Telegram Trigger:** recibe el mensaje entrante.
- **Extraer Mensaje (Code):** limpia el payload de Telegram y deja solo lo necesario (`chatId`, `telegram_user`, `nombre_telegram`, `text`).
- **TutorBot Agent (AI Agent - LangChain):** el "cerebro" del sistema. Usa **Google Gemini** como modelo de lenguaje, tiene **memoria de conversación** por usuario (últimos 30 mensajes) y decide de forma autónoma qué herramienta llamar según el mensaje recibido y las instrucciones de su *system prompt*.
- **Enviar Respuesta:** manda la respuesta generada por el agente de vuelta al chat de Telegram correspondiente.

### 2. Flujo de Registro Web
Permite que un estudiante nuevo se registre desde una página web propia del proyecto:
- **`pagina_registroEstudiante/index.html`:** formulario de registro construido en HTML, CSS y JavaScript puros (sin frameworks), con los campos Nombre, Apellido, Correo (Gmail) y Teléfono. Al enviarse, hace un `fetch` en formato JSON hacia el webhook de n8n y muestra un mensaje de éxito o error directamente en la página.
- **Registro Web (Webhook):** recibe el `POST` con los datos del estudiante enviados desde `index.html`.
- **Generar Código de Acceso (Code):** crea un `id_estudiante` único y un código de acceso aleatorio de 6 caracteres.
- **Registrar Estudiante (Google Sheets):** guarda el nuevo estudiante en la hoja `ESTUDIANTES`.
- **Send a text message (Telegram):** le envía al estudiante su código de acceso por Telegram.
- **Responder Webhook:** devuelve una respuesta JSON de confirmación al formulario web.

> ⚠️ La URL del webhook (`N8N_WEBHOOK_URL`) está definida directamente en el `<script>` de `index.html`. Actualmente apunta a un túnel de pruebas de ngrok; antes de publicar la página hay que reemplazarla por la URL de producción del webhook en n8n.

### 3. Flujo de Recordatorios Automáticos
- **Recordatorio Diario (Schedule Trigger):** se ejecuta todos los días a una hora fija.
- **Leer Tutorías (Google Sheets):** lee la hoja `TUTORIAS`.
- **Enviar Recordatorio Estudiante (Telegram):** envía un recordatorio de la tutoría del día siguiente.

### 🧠 El Agente de IA y sus 14 herramientas
El `TutorBot Agent` no sigue un flujo lineal fijo: interpreta el mensaje del usuario y elige entre las siguientes herramientas conectadas para cumplir la solicitud:

| Herramienta | Qué hace |
| :--- | :--- |
| `Validar Codigo Estudiante` | Verifica el código de acceso de un estudiante y recupera su `id_estudiante`. |
| `Validar Tutor` | Detecta automáticamente si quien escribe es un tutor registrado. |
| `Listar Materias Tutores` | Devuelve tutores activos y las materias que imparten. |
| `Consultar Disponibilidad` | Devuelve los horarios libres de todos los tutores. |
| `Registrar Tutoria` | Crea una nueva tutoría en estado *Pendiente*. |
| `Marcar Horario Ocupado` | Marca un bloque de `DISPONIBILIDAD` como *Ocupado*. |
| `Consultar Mis Tutorias` | Devuelve las tutorías del estudiante que está escribiendo. |
| `Cancelar Tutoria` | Cambia el estado de una tutoría a *Cancelada*. |
| `Liberar Horario` | Vuelve a marcar un horario como *Libre*. |
| `Consultar Tutorias Pendientes Tutor` | Devuelve las tutorías pendientes de confirmación de un tutor. |
| `Confirmar Tutoria Tutor` | El tutor confirma una tutoría (estado → *Confirmada*). |
| `Rechazar Tutoria Tutor` | El tutor rechaza una tutoría (estado → *Rechazada*). |
| `Notificar Estudiante` | Envía un Telegram al estudiante avisando el resultado de su solicitud. |
| `Notificar Tutor` | Envía un Telegram al tutor avisando de una nueva tutoría pendiente. |

> 📄 El detalle completo de cada herramienta (qué campos requiere, en qué orden se usa y ejemplos) está en el documento de repaso **`TutorBot_Guia_de_Repaso.md`** incluido en este repositorio.

---

## 🗺️ Flujo Conversacional (guiado por el Agente, no por menús rígidos)

### Identificación
1. El agente revisa si quien escribe es un **tutor** (`Validar Tutor`, por `telegram_user`) o un **estudiante**.
2. Si es estudiante y aún no se ha identificado en la conversación, le pide su **código de acceso** y lo valida con `Validar Codigo Estudiante`.
3. Si el código no existe, le comparte el enlace de registro web.

### Estudiante — Menú principal
1. Agendar tutoría
2. Ver mis tutorías
3. Cancelar tutoría
4. Salir

**Agendar tutoría:** el agente lista materias disponibles (`Listar Materias Tutores`), pregunta la fecha deseada, cruza la disponibilidad (`Consultar Disponibilidad`) con la materia y el día calculado, presenta opciones, y al confirmar el estudiante crea el registro (`Registrar Tutoria` + `Marcar Horario Ocupado`). La tutoría queda en estado **Pendiente** hasta que el tutor la confirme.

**Ver mis tutorías / Cancelar tutoría:** usan `Consultar Mis Tutorias` (filtrado automáticamente por el `telegram_user` de quien escribe) y, en caso de cancelación, `Cancelar Tutoria` + `Liberar Horario`.

### Tutor
El tutor recibe aviso de nuevas tutorías pendientes (`Notificar Tutor`), puede consultarlas (`Consultar Tutorias Pendientes Tutor`) y confirmarlas o rechazarlas escribiendo `confirmar <id_tutoria>` / `rechazar <id_tutoria>`. Al confirmar o rechazar, el estudiante recibe una notificación automática (`Notificar Estudiante`).

---

## 📸 Documentación Gráfica del Flujo (n8n)

### Vista General del Workflow Completo
*(Agrega aquí una captura general del canvas de n8n mostrando los tres flujos: conversación con el agente, registro web y recordatorios)*
![Workflow de n8n]

### Detalles de Módulos Específicos
#### El Agente de IA y su bloque de herramientas
*(Captura del nodo `TutorBot Agent` junto con el modelo de Gemini, la memoria y las 14 herramientas conectadas)*
![Agente de IA y herramientas]

#### Flujo de Registro Web
*(Captura del webhook de registro, la generación de código de acceso y el envío por Telegram)*
![Flujo de Registro Web]

---

## ⚙️ Modelo de Datos (Google Sheets)

Estructura relacional de la base de datos denominada `TutorBot_DB`, con las siguientes hojas:

| Hoja | Campos / Columnas | Descripción |
| :--- | :--- | :--- |
| **ESTUDIANTES** | `codigo_acceso`, `id_estudiante`, `nombre`, `apellido`, `gmail`, `telefono` | Estudiantes registrados vía `pagina_registroEstudiante/index.html`, con su código de acceso al bot. |
| **TUTORES** | `telegram_tutor`, `id_tutor`, `nombre`, `especialidad_materias`, `estado` *(Activo/Inactivo)* | Perfil del tutor, sus materias y su chat de Telegram. |
| **DISPONIBILIDAD** | `id_dispo`, `id_tutor`, `dia_semana`, `hora_inicio`, `hora_fin`, `estado` *(Libre/Ocupado)* | Agenda de bloques horarios ofertados por los tutores. |
| **TUTORIAS** | `id_dispo`, `telegram_user`, `id_tutoria`, `id_estudiante`, `id_tutor`, `materia`, `fecha`, `hora`, `estado` *(Pendiente/Confirmada/Rechazada/Cancelada)* | Registro histórico y de control de estado de las citas. |
| **SESSIONS** | `telegram_user`, `pantalla_actual`, `paso_actual`, `datos_parciales` | Hoja heredada de una versión anterior del proyecto (mecanismo *wizard*). Se mantiene en la base de datos pero el flujo actual no la utiliza: el contexto de la conversación ahora lo maneja la memoria del Agente de IA (nodo *Simple Memory*, indexada por `telegram_user`). |

---

## 🚀 Instrucciones de Despliegue y Configuración

### 1. Requisitos Previos
- Cuenta en [n8n](https://n8n.io/) (instancia local o en la nube).
- Una cuenta de Google con acceso a Google Drive y Google Sheets.
- Un bot de Telegram creado mediante [@BotFather](https://t.me/BotFather) (guarda el `Telegram Bot Token`).
- Credenciales de **Google Gemini / Google AI Studio** para el modelo de lenguaje del agente.

### 2. Configuración de la Base de Datos
1. Crea una hoja de cálculo en Google Sheets llamada `TutorBot_DB`.
2. Define las 4 pestañas activas (`ESTUDIANTES`, `TUTORES`, `DISPONIBILIDAD`, `TUTORIAS`) siguiendo exactamente los nombres de columnas detallados en la sección *Modelo de Datos*. La pestaña `SESSIONS` es opcional/heredada y no es requerida por el flujo actual.
3. Asegúrate de compartir el acceso de edición con las credenciales de tu cuenta de n8n.

### 3. Importación del Flujo en n8n
1. Descarga el archivo `TutorBot_DB.json` con el flujo exportado de este repositorio.
2. Abre tu panel de n8n, crea un nuevo flujo, ve al menú de opciones de la esquina superior derecha y selecciona **"Import from File"** (Importar desde archivo).
3. Configura tus credenciales para los nodos de:
   - **Telegram** (Trigger y envío de mensajes: añade tu token de BotFather).
   - **Google Sheets** (autentica mediante OAuth2 o Service Account).
   - **Google Gemini Chat Model** (añade tu API key de Google AI Studio).
4. Activa el webhook de **Registro Web** en n8n y copia su URL de producción en la constante `N8N_WEBHOOK_URL` dentro de `pagina_registroEstudiante/index.html`.
5. Publica o abre `pagina_registroEstudiante/index.html` para habilitar el registro de nuevos estudiantes.

---

## 🏆 Resultados Esperados
- **Reducción del 90%** en el tiempo invertido en la asignación tradicional de tutorías académicas.
- **Conversación natural:** el estudiante y el tutor interactúan en lenguaje libre, sin necesidad de recordar comandos ni números de menú.
- **Trazabilidad total:** historial pormenorizado y auditable de quién solicitó, qué tutor atendió, cuándo ocurrió y el estado del cierre.
- **Escalabilidad:** arquitectura liviana capaz de soportar la concurrencia de cientos de estudiantes y tutores en simultáneo sin saturación.
- **Experiencia de Usuario (UX) Optimizada:** flujo conversacional intuitivo impulsado por IA que reduce la fricción y elimina la necesidad de manuales de usuario complejos.

---

## 📁 Estructura del Entregable
El repositorio cumple con los lineamientos solicitados para la entrega formal:

```
Proyecto_TutorBot_ArrivillagaSofia/
├── pagina_registroEstudiante/
│   └── index.html        -> Formulario web de registro de estudiantes (HTML + CSS + JS embebido)
├── README.md              -> Este documento guía con la explicación del sistema
└── TutorBot_DB.json       -> Archivo con el flujo completo exportado de n8n, listo para producción
```