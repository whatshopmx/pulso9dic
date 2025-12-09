{
  "version": "1.0.0",
  "generated_at": "2025-12-09T00:00:00Z",
  "description": "Sistema Operacional Unificado HORECA (Pulso HORECA) - Schema Completo",

  "schema": {
    "empresas_horeca": {
      "id": "text PRIMARY KEY",
      "nombre": "text NOT NULL",
      "rfc": "text UNIQUE",
      "tipo_negocio": "text",
      "direccion": "json",
      "contacto_principal": "json",
      "licencias_sanitarias": "array[text]",
      "certificaciones": "array[text]",
      "fecha_alta": "timestamp DEFAULT now()",
      "estatus": "text DEFAULT 'activo'",
      "plan": "text",
      "configuracion_regional": "json",
      "created_at": "timestamp DEFAULT now()",
      "updated_at": "timestamp DEFAULT now()"
    },

    "sucursales_horeca": {
      "id": "text PRIMARY KEY",
      "empresa_id": "text REFERENCES empresas_horeca(id)",
      "nombre": "text NOT NULL",
      "direccion": "json",
      "horarios_operacion": "json",
      "capacidad_personal": "int",
      "areas": "array[text]",
      "responsables": "array[json]",
      "configuracion_dispositivos": "json",
      "estatus": "text DEFAULT 'activo'",
      "created_at": "timestamp DEFAULT now()",
      "updated_at": "timestamp DEFAULT now()"
    },

    "empleados_horeca": {
      "id": "text PRIMARY KEY",
      "empresa_id": "text REFERENCES empresas_horeca(id)",
      "sucursal_id": "text REFERENCES sucursales_horeca(id)",
      "nombre": "text NOT NULL",
      "rol": "text NOT NULL",
      "turno": "text",
      "telefono": "text",
      "email": "text",
      "permisos": "array[text]",
      "estatus": "text DEFAULT 'activo'",
      "fecha_ingreso": "timestamp DEFAULT now()",
      "certificaciones": "array[json]",
      "created_at": "timestamp DEFAULT now()",
      "updated_at": "timestamp DEFAULT now()"
    },

    "inventarios_horeca": {
      "id": "text PRIMARY KEY",
      "empresa_id": "text REFERENCES empresas_horeca(id)",
      "sucursal_id": "text REFERENCES sucursales_horeca(id)",
      "producto": "text NOT NULL",
      "categoria": "text",
      "stock_actual": "numeric",
      "stock_minimo": "numeric",
      "punto_reorden": "numeric",
      "unidad": "text",
      "proveedor": "json",
      "ultima_actualizacion": "timestamp DEFAULT now()",
      "created_at": "timestamp DEFAULT now()",
      "updated_at": "timestamp DEFAULT now()"
    },

    "flow_templates": {
      "id": "text PRIMARY KEY",
      "nombre": "text NOT NULL",
      "descripcion": "text",
      "tipo": "text NOT NULL",
      "categoria": "text",
      "icon": "text",
      "duracion_estimada": "text",
      "frecuencia": "text",
      "cumplimiento_normativo": "array[text]",
      "tags": "array[text]",
      "version": "int DEFAULT 1",
      "activo": "boolean DEFAULT true",
      "requiere_ia": "boolean DEFAULT false",
      "ai_config": "json",
      "alert_config": "json",
      "pasos": "jsonb NOT NULL",
      "on_complete": "json",
      "roles_permitidos": "array[text]",
      "created_at": "timestamp DEFAULT now()",
      "updated_at": "timestamp DEFAULT now()"
    },

    "flow_instances": {
      "id": "text PRIMARY KEY",
      "flow_template_id": "text REFERENCES flow_templates(id)",
      "empresa_id": "text REFERENCES empresas_horeca(id)",
      "sucursal_id": "text REFERENCES sucursales_horeca(id)",
      "assigned_to": "array[text]",
      "status": "text DEFAULT 'pending'",
      "priority": "text DEFAULT 'medium'",
      "created_at": "timestamp DEFAULT now()",
      "started_at": "timestamp",
      "completed_at": "timestamp",
      "data": "jsonb",
      "ai_verifications": "jsonb",
      "alerts_generated": "jsonb",
      "completion_summary": "json",
      "updated_at": "timestamp DEFAULT now()"
    },

    "rules_engine": {
      "id": "text PRIMARY KEY",
      "empresa_id": "text REFERENCES empresas_horeca(id)",
      "type": "text NOT NULL",
      "flow_template_id": "text REFERENCES flow_templates(id)",
      "description": "text",
      "condition": "json",
      "trigger_time": "array[text]",
      "shift": "text",
      "trigger_event": "text",
      "assign_to": "array[text]",
      "active": "boolean DEFAULT true",
      "priority": "text DEFAULT 'medium'",
      "created_at": "timestamp DEFAULT now()",
      "updated_at": "timestamp DEFAULT now()"
    },

    "notification_channels": {
      "id": "text PRIMARY KEY",
      "empresa_id": "text REFERENCES empresas_horeca(id)",
      "sucursal_id": "text REFERENCES sucursales_horeca(id)",
      "whatsapp": "boolean DEFAULT false",
      "sms": "boolean DEFAULT false",
      "email": "boolean DEFAULT false",
      "push": "boolean DEFAULT false",
      "priority": "array[text]",
      "created_at": "timestamp DEFAULT now()",
      "updated_at": "timestamp DEFAULT now()"
    },

    "notification_templates": {
      "id": "text PRIMARY KEY",
      "type": "text NOT NULL",
      "title": "text NOT NULL",
      "content": "text NOT NULL",
      "placeholders": "array[text]",
      "channel": "text",
      "created_at": "timestamp DEFAULT now()",
      "updated_at": "timestamp DEFAULT now()"
    },

    "alerts": {
      "id": "text PRIMARY KEY",
      "empresa_id": "text REFERENCES empresas_horeca(id)",
      "sucursal_id": "text REFERENCES sucursales_horeca(id)",
      "flow_instance_id": "text REFERENCES flow_instances(id)",
      "type": "text NOT NULL",
      "priority": "text NOT NULL",
      "title": "text NOT NULL",
      "message": "text NOT NULL",
      "data": "json",
      "status": "text DEFAULT 'open'",
      "assigned_to": "array[text]",
      "resolved_at": "timestamp",
      "resolved_by": "text",
      "created_at": "timestamp DEFAULT now()",
      "updated_at": "timestamp DEFAULT now()"
    },

    "reports": {
      "id": "text PRIMARY KEY",
      "empresa_id": "text REFERENCES empresas_horeca(id)",
      "sucursal_id": "text REFERENCES sucursales_horeca(id)",
      "flow_instance_id": "text REFERENCES flow_instances(id)",
      "type": "text NOT NULL",
      "title": "text NOT NULL",
      "data": "jsonb NOT NULL",
      "generated_by": "text",
      "created_at": "timestamp DEFAULT now()"
    },

    "ai_verifications_log": {
      "id": "text PRIMARY KEY",
      "flow_instance_id": "text REFERENCES flow_instances(id)",
      "field_id": "text NOT NULL",
      "provider": "text",
      "verification_type": "text",
      "prompt": "text",
      "response": "json",
      "confidence": "numeric",
      "auto_filled": "boolean",
      "image_url": "text",
      "created_at": "timestamp DEFAULT now()"
    }
  },

  "flow_templates_data": [
    {
      "id": "tpl-apertura-restaurante-v1",
      "nombre": "🌅 Apertura de Turno - Restaurante",
      "descripcion": "Lista de verificación completa para abrir el restaurante de manera segura y eficiente, con validación de temperaturas por IA",
      "tipo": "APERTURA_CIERRE",
      "categoria": "OPERACIONES_DIARIAS",
      "icon": "🌅",
      "duracion_estimada": "18-22 min",
      "frecuencia": "Diario - Inicio de turno",
      "cumplimiento_normativo": ["NOM-251-SSA1-2009"],
      "tags": ["apertura", "diario", "seguridad", "equipos", "ia-verificacion"],
      "version": 1,
      "activo": true,
      "requiere_ia": true,
      "ai_config": {
        "provider": "hybrid",
        "fallbackProvider": "openai",
        "maxRetries": 2
      },
      "alert_config": {
        "onCriticalTemperature": {
          "priority": "CRITICA",
          "notifyRoles": ["SUPERVISOR", "ADMIN"],
          "channels": ["whatsapp", "dashboard"],
          "escalateAfterMinutes": 15
        }
      },
      "roles_permitidos": ["gerente", "supervisor", "encargado"],
      "pasos": [
        {
          "id": "apertura-rest-title",
          "type": "TitleField",
          "extraAttributes": {
            "title": "🌅 Apertura de Turno - Restaurante"
          }
        },
        {
          "id": "apertura-rest-intro",
          "type": "ParagraphField",
          "extraAttributes": {
            "text": "Complete cada paso de esta lista para garantizar una apertura segura del establecimiento. Las temperaturas serán verificadas automáticamente."
          }
        },
        {
          "id": "apertura-rest-timestamp",
          "type": "DateTimeField",
          "extraAttributes": {
            "label": "Fecha y Hora de Apertura",
            "required": true,
            "defaultValue": "now",
            "readonly": true
          }
        },
        {
          "id": "apertura-rest-separator-1",
          "type": "SeparatorField",
          "extraAttributes": {}
        },
        {
          "id": "apertura-rest-section-temp",
          "type": "SubTitleField",
          "extraAttributes": {
            "title": "1. ❄️ Verificación de Refrigeradores y Congeladores"
          }
        },
        {
          "id": "apertura-rest-foto-ref-principal",
          "type": "PhotoField",
          "extraAttributes": {
            "label": "📷 Foto del Termómetro - Refrigerador Principal",
            "helperText": "Asegúrese que se vea claramente la lectura del termómetro",
            "required": true,
            "maxSize": 5242880,
            "acceptedTypes": ["image/jpeg", "image/png"]
          },
          "aiVerification": {
            "enabled": true,
            "type": "OCR",
            "provider": "moondream",
            "prompt": "Lee el valor de temperatura mostrado en este termómetro. Responde SOLO con el número en formato decimal (ejemplo: 3.5). Si no puedes leer claramente, responde 'ILEGIBLE'.",
            "autoFillField": "apertura-rest-temp-ref-principal",
            "confidence_threshold": 0.85
          }
        },
        {
          "id": "apertura-rest-temp-ref-principal",
          "type": "NumberField",
          "extraAttributes": {
            "label": "Temperatura Refrigerador Principal (°C)",
            "helperText": "Rango permitido: 0-4°C. Verifique que coincida con la foto.",
            "required": true,
            "placeholder": "2",
            "suffix": "°C",
            "step": 0.1,
            "min": -10,
            "max": 20
          },
          "validation": {
            "type": "number",
            "min": -10,
            "max": 20,
            "rules": [
              {
                "condition": "value >= 0 && value <= 4",
                "result": "PASS",
                "message": "✅ Temperatura en rango óptimo"
              },
              {
                "condition": "value > 4 && value <= 7",
                "result": "WARNING",
                "message": "⚠️ Temperatura elevada - Verificar termostato",
                "action": "LOG_WARNING"
              },
              {
                "condition": "value > 7",
                "result": "CRITICAL",
                "message": "🚨 CRÍTICO: Temperatura fuera de control - Riesgo de contaminación",
                "action": "CREATE_ALERT",
                "alertConfig": {
                  "priority": "CRITICA",
                  "notifyImmediately": true,
                  "notifyRoles": ["SUPERVISOR", "ADMIN"]
                }
              },
              {
                "condition": "value < 0",
                "result": "WARNING",
                "message": "⚠️ Temperatura muy baja - Riesgo de congelamiento",
                "action": "LOG_WARNING"
              }
            ]
          }
        }
      ],
      "on_complete": {
        "generateReport": true,
        "sendSummaryTo": ["supervisor"],
        "scheduleNext": {
          "inDays": 1,
          "assignTo": "same_shift"
        }
      }
    }
  ],

  "rules_engine_data": [
    {
      "id": "rule-apertura-diaria",
      "empresa_id": "any",
      "type": "shift_based",
      "shift": "apertura",
      "flow_template_id": "tpl-apertura-restaurante-v1",
      "description": "Flujo de apertura automático al inicio de turno",
      "assign_to": ["gerente", "supervisor"],
      "active": true,
      "priority": "high"
    },
    {
      "id": "rule-control-temp-4h",
      "empresa_id": "any",
      "type": "time_based",
      "trigger_time": ["06:00", "10:00", "14:00", "18:00", "22:00"],
      "flow_template_id": "tpl-control-temperaturas-v1",
      "description": "Control de temperaturas cada 4 horas",
      "assign_to": ["cocinero", "encargado"],
      "active": true,
      "priority": "medium"
    },
    {
      "id": "rule-stock-bajo",
      "empresa_id": "any",
      "type": "event_based",
      "trigger_event": "stock_bajo",
      "condition": {
        "campo": "stock_actual",
        "operador": "<",
        "valor": "punto_reorden"
      },
      "flow_template_id": "tpl-recepcion-productos-frescos-v1",
      "description": "Generar flujo de compra cuando el inventario es bajo",
      "assign_to": ["compras", "gerente"],
      "active": true,
      "priority": "high"
    }
  ],

  "notification_templates_data": [
    {
      "id": "notif-flow-assigned",
      "type": "flow_assigned",
      "title": "Nuevo flujo asignado",
      "content": "Se te ha asignado el flujo: {{flow_name}} en la sucursal {{sucursal}}. Prioridad: {{priority}}",
      "placeholders": ["flow_name", "sucursal", "priority"],
      "channel": "whatsapp"
    },
    {
      "id": "notif-alerta-critica",
      "type": "alerta_sistema",
      "title": "🚨 Alerta Crítica",
      "content": "Se detectó una condición crítica: {{mensaje}}. Requiere atención inmediata en {{sucursal}}.",
      "placeholders": ["mensaje", "sucursal"],
      "channel": "whatsapp"
    },
    {
      "id": "notif-flow-completado",
      "type": "flow_completed",
      "title": "✅ Flujo Completado",
      "content": "El flujo {{flow_name}} ha sido completado por {{responsable}} en {{sucursal}}.",
      "placeholders": ["flow_name", "responsable", "sucursal"],
      "channel": "email"
    },
    {
      "id": "notif-temperatura-critica",
      "type": "temperatura_critica",
      "title": "🌡️ Temperatura Crítica Detectada",
      "content": "Temperatura fuera de rango: {{temperatura}}°C en {{equipo}}. Ubicación: {{sucursal}}. Acción inmediata requerida.",
      "placeholders": ["temperatura", "equipo", "sucursal"],
      "channel": "whatsapp"
    }
  ],

  "indices_recomendados": [
    "CREATE INDEX idx_flow_instances_empresa ON flow_instances(empresa_id);",
    "CREATE INDEX idx_flow_instances_sucursal ON flow_instances(sucursal_id);",
    "CREATE INDEX idx_flow_instances_status ON flow_instances(status);",
    "CREATE INDEX idx_flow_instances_created ON flow_instances(created_at);",
    "CREATE INDEX idx_alerts_empresa ON alerts(empresa_id);",
    "CREATE INDEX idx_alerts_status ON alerts(status);",
    "CREATE INDEX idx_alerts_priority ON alerts(priority);",
    "CREATE INDEX idx_inventarios_producto ON inventarios_horeca(producto);",
    "CREATE INDEX idx_inventarios_sucursal ON inventarios_horeca(sucursal_id);",
    "CREATE INDEX idx_rules_active ON rules_engine(active) WHERE active = true;",
    "CREATE INDEX idx_flow_templates_tipo ON flow_templates(tipo);",
    "CREATE INDEX idx_flow_templates_activo ON flow_templates(activo) WHERE activo = true;"
  ],

  "relationships": {
    "empresas_horeca": {
      "has_many": ["sucursales_horeca", "empleados_horeca", "inventarios_horeca", "flow_instances", "alerts"]
    },
    "sucursales_horeca": {
      "belongs_to": "empresas_horeca",
      "has_many": ["empleados_horeca", "inventarios_horeca", "flow_instances", "alerts"]
    },
    "flow_templates": {
      "has_many": ["flow_instances", "rules_engine"]
    },
    "flow_instances": {
      "belongs_to": ["flow_templates", "empresas_horeca", "sucursales_horeca"],
      "has_many": ["alerts", "reports", "ai_verifications_log"]
    }
  },

  "enums": {
    "flow_status": ["pending", "in_progress", "completed", "cancelled", "failed"],
    "alert_priority": ["baja", "media", "alta", "critica"],
    "alert_status": ["open", "in_progress", "resolved", "dismissed"],
    "flow_type": ["APERTURA_CIERRE", "CONTROL_CALIDAD", "RECEPCION_MERCANCIA", "LIMPIEZA", "INVENTARIO", "INSPECCION", "MANTENIMIENTO_CORRECTIVO"],
    "categoria": ["OPERACIONES_DIARIAS", "SEGURIDAD_ALIMENTARIA", "MANTENIMIENTO", "PRODUCCION_COMPLIANCE"],
    "rule_type": ["time_based", "shift_based", "event_based", "condition_based"],
    "ai_provider": ["moondream", "openai", "hybrid"]
  },

  "api_endpoints": {
    "flows": {
      "list_templates": "GET /api/flow-templates",
      "get_template": "GET /api/flow-templates/:id",
      "create_instance": "POST /api/flow-instances",
      "update_instance": "PATCH /api/flow-instances/:id",
      "complete_instance": "POST /api/flow-instances/:id/complete",
      "list_instances": "GET /api/flow-instances"
    },
    "rules": {
      "list": "GET /api/rules",
      "create": "POST /api/rules",
      "update": "PATCH /api/rules/:id",
      "delete": "DELETE /api/rules/:id"
    },
    "alerts": {
      "list": "GET /api/alerts",
      "get": "GET /api/alerts/:id",
      "resolve": "POST /api/alerts/:id/resolve",
      "dismiss": "POST /api/alerts/:id/dismiss"
    },
    "reports": {
      "generate": "POST /api/reports/generate",
      "list": "GET /api/reports",
      "get": "GET /api/reports/:id"
    }
  }
}PRD: Pulso HORECA - Sistema Operacional Multitenant
📋 Información del Documento
Versión: 1.0.0
Fecha: Diciembre 2025
Estado: Draft
Autor: Equipo Pulso HORECA

🎯 Resumen Ejecutivo
Pulso HORECA es una plataforma SaaS multitenant para gestión operacional de restaurantes, hoteles y cafeterías en México. El sistema digitaliza y automatiza SOPs (Standard Operating Procedures), controles de calidad, inspecciones sanitarias y reportes de cumplimiento normativo, con verificación inteligente mediante IA.
Propuesta de Valor

✅ Digitalización completa de procesos operativos HORECA
🤖 Verificación automática por IA (temperaturas, limpieza, calidad)
📊 Trazabilidad completa y reportes en tiempo real
🔔 Sistema de alertas críticas automáticas
📱 Notificaciones vía WhatsApp integradas
🏢 Arquitectura multitenant escalable


🏗️ Stack Tecnológico
Core Framework
yamlFrontend: Next.js 14+ (App Router)
UI Components: shadcn/ui + formcn
Autenticación: Stack Auth (Multitenant)
Base de Datos: PostgreSQL (Supabase/Neon)
ORM: Drizzle ORM
Styling: Tailwind CSS
Validación: Zod
Estado: Zustand / React Query
Integraciones Externas
yamlWhatsApp API: WAHA (WhatsApp HTTP API - NoWeb Engine)
AI Vision: Moondream2 (Docker) + OpenAI GPT-4 Vision (fallback)
File Storage: Supabase Storage / Cloudflare R2
Analytics: Vercel Analytics + PostHog
Infraestructura
yamlHosting: Vercel (Frontend) + Railway/Render (Backend services)
Database: Supabase / Neon PostgreSQL
Docker: Moondream2 container para procesamiento de imágenes
Queue: Inngest / BullMQ para jobs asíncronos
CDN: Cloudflare

👥 Usuarios y Roles
Roles del Sistema
1. Super Admin (Pulso HORECA)

Gestión de todas las empresas
Configuración del sistema
Análisis global
Soporte técnico

2. Admin Empresa

Gestión de sucursales
Configuración de templates y reglas
Gestión de empleados
Reportes ejecutivos

3. Gerente Sucursal

Supervisión de operaciones diarias
Revisión de flujos completados
Gestión de alertas
Reportes de sucursal

4. Supervisor

Asignación de tareas
Revisión de cumplimiento
Seguimiento de alertas
Control de calidad

5. Empleado Operativo

Ejecución de flujos (SOPs)
Captura de evidencias fotográficas
Registro de temperaturas
Reportes de incidencias


🗄️ Arquitectura de Base de Datos
Modelo Multitenant
typescript// Estrategia: Row-Level Security (RLS) en PostgreSQL
// Cada query se filtra automáticamente por empresa_id/sucursal_id

// Schema principal
empresas_horeca (tenant principal)
├── sucursales_horeca
├── empleados_horeca
├── inventarios_horeca
├── flow_templates (templates personalizados por empresa)
├── flow_instances (ejecuciones)
├── alerts
├── reports
├── rules_engine
├── notification_channels
└── ai_verifications_log
Políticas RLS Ejemplo
sql-- Empleados solo ven su empresa
CREATE POLICY "empleados_empresa_policy" ON empleados_horeca
  FOR SELECT
  USING (empresa_id = current_setting('app.current_empresa_id'));

-- Sucursales solo accesibles por empleados de la empresa
CREATE POLICY "sucursales_empresa_policy" ON sucursales_horeca
  FOR SELECT
  USING (empresa_id = current_setting('app.current_empresa_id'));

🎨 Arquitectura de la Aplicación
Estructura de Carpetas
pulso-horeca/
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   └── onboarding/
│   │   ├── (dashboard)/
│   │   │   ├── [empresaId]/
│   │   │   │   ├── dashboard/
│   │   │   │   ├── sucursales/
│   │   │   │   │   └── [sucursalId]/
│   │   │   │   │       ├── flujos/
│   │   │   │   │       ├── alertas/
│   │   │   │   │       ├── reportes/
│   │   │   │   │       └── inventario/
│   │   │   │   ├── templates/
│   │   │   │   ├── reglas/
│   │   │   │   ├── empleados/
│   │   │   │   └── configuracion/
│   │   │   └── super-admin/
│   │   ├── api/
│   │   │   ├── flows/
│   │   │   ├── ai-verification/
│   │   │   ├── whatsapp/
│   │   │   ├── alerts/
│   │   │   └── webhooks/
│   │   └── layout.tsx
│   ├── components/
│   │   ├── ui/ (shadcn)
│   │   ├── forms/ (formcn)
│   │   ├── flow-builder/
│   │   ├── flow-renderer/
│   │   ├── dashboard/
│   │   ├── alerts/
│   │   └── shared/
│   ├── lib/
│   │   ├── db/
│   │   │   ├── schema.ts (Drizzle schema)
│   │   │   ├── migrations/
│   │   │   └── queries/
│   │   ├── auth/
│   │   │   └── stack-auth.ts
│   │   ├── ai/
│   │   │   ├── moondream.ts
│   │   │   └── openai.ts
│   │   ├── whatsapp/
│   │   │   └── waha-client.ts
│   │   ├── validations/
│   │   │   └── schemas.ts (Zod)
│   │   └── utils.ts
│   ├── hooks/
│   │   ├── use-flows.ts
│   │   ├── use-alerts.ts
│   │   ├── use-tenant.ts
│   │   └── use-ai-verification.ts
│   ├── types/
│   │   ├── database.ts
│   │   ├── flows.ts
│   │   └── api.ts
│   └── config/
│       ├── site.ts
│       └── flow-fields.ts
├── docker/
│   └── docker-compose.yml (Moondream + WAHA)
├── drizzle/
│   └── migrations/
├── public/
└── package.json
