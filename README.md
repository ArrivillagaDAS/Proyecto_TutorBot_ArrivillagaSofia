# TutorBot - Sistema Automatizado de Gestión de Tutorías Académicas 🤖📚

¡Bienvenido al repositorio oficial de **TutorBot**! Este proyecto implementa una solución inteligente y automatizada para la coordinación de asesorías académicas, conectando eficientemente a estudiantes con tutores a través de una interfaz conversacional en Telegram, con lógica de negocio orquestada en n8n y persistencia de datos en Google Sheets.

---

## 👥 Integrantes del Proyecto
* **Angela Sofia de la Cruz Arrivillaga** - *Camper*

---

## 📝 Introducción
En el entorno educativo actual, la coordinación de asesorías académicas suele ser un proceso caótico y manual. Los estudiantes dependen de correos electrónicos o mensajes informales para encontrar un tutor, mientras que los tutores no tienen una agenda centralizada para gestionar su disponibilidad. Este proceso genera cruces de horarios, desatención de materias críticas y falta de trazabilidad.

**TutorBot** es una solución automatizada desarrollada en **n8n** que conecta a estudiantes con tutores mediante un motor de asignación inteligente. El sistema gestiona desde la solicitud inicial hasta la finalización de la asesoría, garantizando que cada materia cuente con el tutor adecuado en el horario disponible, optimizando así el recurso humano y mejorando el rendimiento académico.

---

## 🎯 Objetivos del Proyecto
- **Desarrollar** un sistema automatizado para la gestión de tutorías académicas que integre Telegram, Google Sheets y lógica avanzada de asignación.
- **Implementar** un motor de búsqueda que asocie automáticamente materia, tutor y horario libre.
- **Diseñar** una interfaz conversacional en Telegram para la autogestión del estudiante (Solicitar, consultar, cancelar).
- **Automatizar** el control de estados de la tutoría (*Solicitada, Asignada, Confirmada, Finalizada*).
- **Generar** reportes automáticos de actividad para la coordinación académica.
- **Validar** disponibilidad en tiempo real para evitar cruces de agenda o doble reserva.

---

## ⚙️ Descripción del Sistema & Módulos

El sistema está compuesto por tres grandes componentes interconectados:

### 1. Interfaz en Telegram
Punto de contacto único y amigable donde el usuario puede realizar las siguientes acciones de autogestión:
- Registrarse como estudiante.
- Seleccionar materias mediante menús numéricos o botones interactivos.
- Consultar el estado en tiempo real de sus solicitudes.
- Recibir recordatorios automáticos de sus citas programadas.

### 2. Motor de Automatización (n8n)
El núcleo del sistema y orquestador que procesa toda la lógica de negocio a través de flujos visuales:
- **Gestión de Sesiones:** Mantiene el estado del usuario para guiarlo paso a paso en flujos interactivos de varios pasos (Mecanismo *Wizard*).
- **Lógica de Asignación:** Realiza búsquedas inteligentes y filtros en la base de datos para emparejar materias con tutores con disponibilidad horaria coincidente.
- **Notificaciones:** Despacha alertas automatizadas al estudiante y al tutor en el instante en que se confirma un emparejamiento exitoso.

### 3. Modelo de Datos (Google Sheets)
Estructura relacional de la base de datos denominada `TutorBot_DB`. Cuenta con las siguientes hojas:

| Hoja | Campos / Columnas | Descripción |
| :--- | :--- | :--- |
| **TUTORES** | `id_tutor`, `nombre`, `especialidad_materias`, `estado` *(Activo/Inactivo)* | Almacena el perfil del tutor y sus áreas de conocimiento. |
| **DISPONIBILIDAD** | `id_dispo`, `id_tutor`, `dia_semana`, `hora_inicio`, `hora_fin`, `estado` *(Libre/Ocupado)* | Agenda de bloques horarios ofertados por los tutores. |
| **TUTORIAS** | `id_tutoria`, `id_estudiante`, `id_tutor`, `materia`, `fecha`, `hora`, `estado` | Registro histórico y de control de estado de las citas. |
| **SESSIONS** | `telegram_user`, `pantalla_actual`, `paso_actual`, `datos_parciales` | Guarda la máquina de estados del chat para el flujo guiado. |

---

## 🗺️ Flujos Guiados (Estrategia Wizard)

### Flujo "Solicitar Tutoría"
1. **Materia:** El bot despliega el listado de materias disponibles para el estudiante.
2. **Fecha:** El usuario ingresa la fecha requerida bajo el formato estándar (`YYYY-MM-DD`).
3. **Búsqueda:** El sistema n8n procesa la consulta y busca tutores disponibles que coincidan en fecha y materia.
4. **Confirmación:** El usuario visualiza y confirma el tutor y el horario sugerido por el bot.
5. **Notificación:** Se asienta el registro de la tutoría en estado **"Asignada"** y se envía un mensaje automático al tutor asignado.

---

## 📸 Documentación Gráfica del Flujo (n8n)

### Vista General del Workflow Completo
A continuación se muestra la estructura general de la automatización en n8n que conecta el Webhook de Telegram con la lógica de Sheets:

![Workflow de n8n] `docs/images/n8n_flow_general.png`)*

### Detalles de Módulos Específicos
#### Lógica del Motor de Asignación y Filtros
*(Coloca aquí la explicación o captura detallada del tramo de nodos que realiza el filtro en Google Sheets para emparejar tutor y alumno)*
![Motor de Asignación]

#### Gestión de Estados de Sesión (Wizard en Telegram)
*(Coloca aquí la captura de cómo gestionas las variables en la hoja SESSIONS para no perder el hilo conversacional del usuario)*
![Máquina de Estados de Sesión]

---

## 🚀 Instrucciones de Despliegue y Configuración

### 1. Requisitos Previos
- Cuenta en [n8n](https://n8n.io/) (Instancia local o en la nube).
- Una cuenta de Google con acceso a Google Drive y Google Sheets.
- Un bot de Telegram creado mediante [@BotFather](https://t.me/BotFather) (Guarda el `Telegram Bot Token`).

### 2. Configuración de la Base de Datos
1. Crea una hoja de cálculo en Google Sheets llamada `TutorBot_DB`.
2. Define las 4 pestañas obligatorias (`TUTORES`, `DISPONIBILIDAD`, `TUTORIAS`, `SESSIONS`) siguiendo exactamente los nombres de columnas detallados en la sección *Modelo de Datos*.
3. Asegúrate de compartir el acceso de edición a las credenciales de tu cuenta de n8n.

### 3. Importación del Flujo en n8n
1. Descarga el archivo adjunto `Proyecto_TutorBot_de_la_Cruz_Esteban.json` desde este repositorio.
2. Abre tu panel de n8n, crea un nuevo flujo, ve al menú de opciones de la esquina superior derecha y selecciona **"Import from File"** (Importar desde archivo).
3. Configura tus credenciales para los nodos de:
   - **Telegram Receiver / Sender** (Añade tu token de BotFather).
   - **Google Sheets** (Autentica mediante OAuth2 o Service Account).

---

## 🏆 Resultados Esperados
- **Reducción del 90%** en el tiempo invertido en la asignación tradicional de tutorías académicas.
- **Trazabilidad total:** Historial pormenorizado y auditable de quién solicitó, qué tutor atendió, cuándo ocurrió y el estado del cierre.
- **Escalabilidad:** Arquitectura liviana capaz de soportar la concurrencia de cientos de estudiantes y tutores en simultáneo sin saturación.
- **Experiencia de Usuario (UX) Optimizada:** Flujo conversacional intuitivo que reduce la fricción y elimina la necesidad de manuales de usuario complejos.

---

## 📁 Estructura del Entregable
El repositorio cumple con los lineamientos solicitados para la entrega formal:
- 📂 `Proyecto_TutorBot_de_la_Cruz_Esteban.json` -> Archivo con el flujo completo exportado de n8n listo para producción.
- 📂 `README.md` -> Este documento guía con la explicación del sistema.
- 📂 `docs/` -> Carpeta que aloja las imágenes y evidencias del funcionamiento del bot.