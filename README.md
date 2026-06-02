# ALC Central de Comando

Primera versión funcional del CRM + BI + Automatización para revisar con datos mock.

## Qué incluye

- Dashboard ejecutivo para Dueña / Dirección.
- Dashboard de marketing con Meta vs Google, CPA, CPL, campañas y acciones recomendadas.
- Solapa de leads con trazabilidad por plataforma, campaña, adset/grupo, creativo/anuncio, keyword, conversación, cotización y emisión.
- Reportes separados de Meta Ads y Google Ads con filtros por campaña, adset/grupo, creativo/anuncio y keyword.
- Módulo de clientes actuales con cartera, pagos, renovaciones, riesgo y valor estimado.
- Métricas demográficas de clientes actuales: localidad, género, edad/rango y origen de adquisición.
- Ficha completa de cliente en modal al tocar una fila de la tabla.
- Solapa de bajas/anulaciones con motivos, prima perdida, estado de recuperación y acciones sugeridas.
- Módulo de siniestros con estados, montos, tipos y documentación pendiente.
- Panel de alertas accionables por prioridad, categoría, responsable y acción recomendada.
- Automatizaciones de WhatsApp activables/desactivables.
- Pantalla de integraciones con servicios mock `syncMetaAdsData()` y `syncGoogleAdsData()`.

## Variables de entorno previstas

Meta Marketing API:

```env
META_ACCESS_TOKEN=
META_AD_ACCOUNT_ID=
META_APP_ID=
META_APP_SECRET=
```

Google Ads API:

```env
GOOGLE_ADS_CUSTOMER_ID=
GOOGLE_ADS_DEVELOPER_TOKEN=
GOOGLE_ADS_CLIENT_ID=
GOOGLE_ADS_CLIENT_SECRET=
GOOGLE_ADS_REFRESH_TOKEN=
```

## Modelo de datos previsto

| Entidad | Uso |
| --- | --- |
| `ad_platform_snapshots` | Snapshots diarios de Meta y Google Ads. |
| `crm_leads` | Leads con origen, plataforma, campaña, adset/grupo, creativo/anuncio, keyword, estado, cotización y emisión. |
| `clients` | Clientes actuales, estado, canal, localidad, género, edad, valor y riesgo de baja. |
| `policies` | Pólizas emitidas, producto, compañía, prima y renovación. |
| `payments` | Pagos, vencimientos, mora y recuperaciones. |
| `cancellations` | Bajas/anulaciones, motivo, prima perdida, permanencia, responsable y acción de recuperación. |
| `claims` | Siniestros, documentación, montos, tiempos y resultado. |
| `automation_rules` | Reglas activables de WhatsApp y acciones automáticas. |
| `business_alerts` | Alertas accionables para dirección y equipos. |

## Próximos pasos técnicos

1. Separar el mock actual en servicios backend reales.
2. Persistir snapshots diarios en base de datos.
3. Agregar autenticación y roles:
   - Dueña / Dirección.
   - Marketing.
   - Comercial.
   - Atención al cliente.
   - Siniestros.
   - Admin.
4. Reemplazar los mocks por llamadas reales a Meta Marketing API y Google Ads API.
5. Programar cron diario para `syncMetaAdsData()` y `syncGoogleAdsData()`.
6. Conectar WhatsApp para flujos de bienvenida, pago, mora, renovación, cross selling y anulación.
