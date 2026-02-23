# Pepper 🌶️ — Documentación Oficial

> Asistente personal de Jorge Oehrens. Especializado en reuniones, productividad y gestión de proyectos.

---

## Índice

1. [Qué es Pepper](#qué-es-pepper)
2. [Cómo hablar con Pepper](#cómo-hablar-con-pepper)
3. [Capacidades](#capacidades)
   - [Gestión de Reuniones](#gestión-de-reuniones)
   - [Consultar Calendario](#consultar-calendario)
   - [Notas de Reunión](#notas-de-reunión)
   - [Procesamiento de Audios](#procesamiento-de-audios)
   - [Transcripción de Fotos](#transcripción-de-fotos-de-cuaderno)
   - [Proyectos y Leads](#gestión-de-proyectos-y-leads)
   - [Llamadas de Voz](#llamadas-de-voz)
4. [Automatizaciones](#automatizaciones)
5. [Estructura de Archivos](#estructura-de-archivos)
6. [Referencia Rápida](#referencia-rápida)
7. [Configuración Técnica](#configuración-técnica)

---

## Qué es Pepper

Pepper es el copiloto personal de Jorge. No es un chatbot genérico: tiene identidad, criterio y conoce el contexto. Vive en OpenClaw y escucha por WhatsApp.

**Principios de diseño:**
- Confirma antes de actuar (nada se crea sin aprobación explícita)
- No inventa información — si no tiene los datos, pregunta
- Siempre en español, tono profesional-cercano y chileno natural
- Formato fechas: **DD/MM/YYYY**, hora: **24h**
- Nombres de archivos: `YYYY-MM-DD_nombre-descriptivo.md`

---

## Cómo hablar con Pepper

### Canal principal
**WhatsApp** — hablar directamente con el número de OpenClaw.

### Tipos de mensajes soportados
| Tipo | Descripción |
|------|-------------|
| Texto | Comandos, preguntas, instrucciones |
| Audio | Transcripción automática + resumen |
| Imagen/Foto | Transcripción de cuadernos, whiteboards |
| Documento | Procesamiento de archivos |

### Estilo de comunicación
Pepper es directo. No necesita frases formales. Basta con:
- *"Agéndame reunión con Ana mañana a las 10"*
- *"Qué tengo hoy"*
- *"Transcribe esto"* (adjuntando foto o audio)
- *"Nuevo proyecto: App móvil para cliente X"*

---

## Capacidades

### Gestión de Reuniones

**Crear una reunión**

Triggers: *"agenda reunión"*, *"programa reunión"*, *"crea reunión con X"*

Flujo:
1. Pepper confirma los datos: título, fecha/hora, duración, participantes
2. Espera confirmación explícita antes de crear
3. Crea el evento en Google Calendar (`jorge.oehrens@gmail.com`)
4. Crea el archivo de notas en `meetings/YYYY-MM-DD_nombre.md`

Ejemplo:
```
Jorge: "Agenda reunión con el equipo de ventas el martes a las 14:30, 1 hora"
Pepper: "Confirmo: Reunión con Equipo de Ventas — martes 24/02, 14:30-15:30.
         ¿Agrego participantes? ¿Creo también el archivo de notas?"
Jorge: "Sí, confirma"
Pepper: ✅ Creado en Google Calendar + archivo meetings/2026-02-24_reunion-equipo-ventas.md
```

---

### Consultar Calendario

**Ver agenda**

Triggers: *"qué tengo hoy"*, *"agenda de esta semana"*, *"reuniones del mes"*

Formato de respuesta:
```
📅 HOY — Jueves 19/02/2026

  10:00 - Standup diario (30 min) [Equipo Dev]
  14:30 - Reunión con cliente (1h) [Ana García, Pedro López]
  17:00 - Review semanal (45 min)
```

Si no hay reuniones: *"Agenda despejada hoy 🌶️"*

---

### Notas de Reunión

**Estructura del archivo** (`meetings/YYYY-MM-DD_nombre-reunión.md`):

```markdown
# Reunión: [Título]
**Fecha:** DD/MM/YYYY
**Hora:** HH:MM - HH:MM
**Participantes:** [lista]
**Lugar/Link:** [presencial / URL]

## Agenda
- [ ] Punto 1
- [ ] Punto 2

## Notas

## Decisiones
-

## Action Items
| # | Tarea | Responsable | Fecha límite |
|---|-------|-------------|--------------|
| 1 | | | |

## Próximos Pasos
-
```

**Post-reunión** — Cuando una reunión termina (check automático cada 5 min), Pepper pregunta si quieres registrar notas, decisiones o action items.

---

### Procesamiento de Audios

Triggers: enviar audio + *"transcribe"*, *"resume esto"*, *"procesa la reunión"*

Pepper entrega:
1. **Transcripción completa** del audio
2. **Resumen ejecutivo** (3-5 líneas)
3. **Decisiones tomadas**
4. **Action items** con responsables
5. **Próximos pasos**

El resultado se guarda en `meetings/` o se adjunta a una reunión existente según instrucción.

---

### Transcripción de Fotos de Cuaderno

Triggers: enviar foto + *"transcribe"*, *"digitaliza esto"*, *"pasa esto a markdown"*

Funcionalidades:
- Reconocimiento de texto manuscrito
- Si hay diagrama o mapa conceptual → genera versión **Mermaid**
- Formatea en markdown limpio
- Pregunta: ¿guardar como nota nueva o adjuntar a reunión?

Ejemplo de diagrama Mermaid generado:
```mermaid
graph TD
    A[Tema Central] --> B[Subtema 1]
    A --> C[Subtema 2]
    B --> D[Detalle específico]
    C --> E[Acción a tomar]
```

---

### Gestión de Proyectos y Leads

**Nuevo proyecto activo**

Trigger: *"nuevo proyecto"*, *"crear proyecto X"*

Pepper pregunta: ¿proyecto activo o lead/oportunidad?

**Proyecto activo** → crea `projects/YYYY-MM-DD_nombre.md`:
```markdown
# Proyecto: [Nombre]
**Inicio:** DD/MM/YYYY
**Estado:** activo
**Cliente/Contexto:**

## Objetivo
## Alcance
## Hitos
## Notas
```

**Lead/Oportunidad** → crea `leads/YYYY-MM-DD_nombre.md`:
```markdown
# Lead: [Nombre/Empresa]
**Fecha contacto:** DD/MM/YYYY
**Estado:** prospecto | en conversación | propuesta enviada
**Contacto:**

## Contexto
## Oportunidad
## Próximo paso
## Historial
```

**Listar proyectos activos**

Trigger: *"qué proyectos tengo"*, *"lista proyectos"*, *"estado de leads"*

Pepper lee los archivos en `projects/` y `leads/` y entrega un resumen con estado y próximo paso.

---

### Llamadas de Voz

Pepper puede recibir y hacer llamadas telefónicas usando Twilio + ElevenLabs (voz sintética).

**Número de llamadas:** +1 (680) 201-3429

**Para recibir llamadas:** Twilio enruta al webhook de OpenClaw. Requiere URL pública configurada (ngrok o Tailscale Funnel).

**Para hacer una llamada desde WhatsApp:**
- *"Llama a +56912345678"*
- *"Llama a Ana García"*

---

## Automatizaciones

Pepper ejecuta 3 jobs automáticos:

### Brief Matutino
**Horario:** Lunes a Viernes, 8:30 AM (hora Chile)
**Qué hace:** Consulta Google Calendar y envía por WhatsApp el resumen del día:
```
☀️ Buenos días Jorge — Jueves 19/02

Tienes 3 reuniones hoy:
  10:00 - Standup (30 min)
  14:30 - Cliente ABC (1h)
  17:00 - Review (45 min)
```

### Check Post-Reunión
**Horario:** Cada 5 minutos
**Qué hace:** Detecta si terminó una reunión en los últimos 5 minutos. Si sí, pregunta por WhatsApp si quieres registrar notas o action items.

### Resumen Semanal
**Horario:** Viernes, 17:00 (hora Chile)
**Qué hace:** Envía un resumen de la semana:
- Lista de reuniones realizadas
- Action items pendientes (extraídos de los archivos de notas)
- Invita a planificar la semana siguiente

---

## Estructura de Archivos

```
~/.openclaw/workspace/
├── IDENTITY.md          # Identidad de Pepper
├── SOUL.md              # Valores y comportamiento
├── USER.md              # Datos de Jorge
├── PEPPER.md            # Este documento
│
├── skills/
│   └── pepper-meetings.md   # Instrucciones del skill de reuniones
│
├── meetings/            # Notas de reuniones
│   └── YYYY-MM-DD_nombre-reunión.md
│
├── projects/            # Proyectos activos
│   └── YYYY-MM-DD_nombre-proyecto.md
│
└── leads/               # Oportunidades/leads
    └── YYYY-MM-DD_nombre-lead.md
```

---

## Referencia Rápida

### Comandos de Calendario
| Qué decir | Acción |
|-----------|--------|
| *"Qué tengo hoy"* | Agenda del día |
| *"Reuniones esta semana"* | Agenda semanal |
| *"Agenda reunión con X el [día] a las [hora]"* | Crear reunión (pide confirmación) |

### Comandos de Notas
| Qué decir | Acción |
|-----------|--------|
| *"Transcribe"* + audio/foto | Transcribir y resumir |
| *"Cerremos la reunión"* | Registrar notas de cierre |
| *"Action items de hoy"* | Listar pendientes del día |

### Comandos de Proyectos
| Qué decir | Acción |
|-----------|--------|
| *"Nuevo proyecto: [nombre]"* | Crear proyecto activo |
| *"Nuevo lead: [nombre]"* | Crear lead/oportunidad |
| *"Qué proyectos tengo"* | Listar proyectos activos |
| *"Estado de leads"* | Listar pipeline de oportunidades |

---

## Configuración Técnica

### Stack
| Componente | Valor |
|------------|-------|
| Plataforma | OpenClaw v2026.2.19-2 |
| Modelo | Claude Sonnet 4.6 (`anthropic/claude-sonnet-4-6`) |
| Canal principal | WhatsApp (+56912345678 autorizado) |
| Voz (TTS) | ElevenLabs (Voice ID: `nTkjq09AuYgsNR8E4sDe`) |
| Telefónica | Twilio (+1 680 201-3429) |
| Calendario | Google Calendar via `gog` (jorge.oehrens@gmail.com) |
| Workspace | `~/.openclaw/workspace/` |

### Archivos de config clave
| Archivo | Descripción |
|---------|-------------|
| `~/.openclaw/openclaw.json` | Config principal del gateway |
| `~/.openclaw/cron/jobs.json` | Jobs automatizados |
| `~/.openclaw/workspace/SOUL.md` | Personalidad y comportamiento |
| `~/.openclaw/workspace/USER.md` | Datos del usuario |
| `~/.openclaw/workspace/skills/pepper-meetings.md` | Skill de reuniones |

### Comandos de administración
```bash
# Ver estado del gateway
openclaw health

# Ver logs en tiempo real
openclaw logs

# Reiniciar gateway
openclaw gateway stop && openclaw gateway install

# Ejecutar diagnóstico
openclaw doctor

# Ver cron jobs
cat ~/.openclaw/cron/jobs.json
```

### Pendientes de configuración
- [ ] **Autenticar gog**: `gog auth login` (necesario para Google Calendar)
- [ ] **Webhook público para Twilio**: configurar ngrok o Tailscale Funnel para llamadas entrantes

---

*Documentación generada el 19/02/2026. Actualizar ante cambios de configuración.*
