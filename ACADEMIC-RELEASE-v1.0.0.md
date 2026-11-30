# PROSPECTOR Academic v1.0.0

Baseline de la demostración académica del 26 de noviembre de 2026. Cierre funcional del concepto, no certificación comercial, SLA ni release estable individual de todos los paquetes. No modifica runtime, dependencias, reglas de negocio ni infraestructura.

| Componente | Revisión de referencia | Versión interna |
| --- | --- | --- |
| [CLI](https://github.com/CarlosAM03/prospector-cli/commit/bd50cf7cbba76ccd75517d06037662dff4797b05) | `bd50cf7cbba76ccd75517d06037662dff4797b05` | 1.0.0 (release existente, antecedente; no dependencia runtime) |
| [Engine](https://github.com/CarlosAM03/prospector-engine/commit/68aca39b42a21ae8c0b54b6e6ca93840fdad27e5) | `68aca39b42a21ae8c0b54b6e6ca93840fdad27e5` | 0.1.0.dev0 (pin consumido por Service) |
| [Service](https://github.com/CarlosAM03/prospector-service/commit/f4a6292c296119a893dbec085c2d921a088edc20) | `f4a6292c296119a893dbec085c2d921a088edc20` | 1.0.0 |
| [Backend](https://github.com/CarlosAM03/saas-platform-backend/commit/590aaf0dda98fd42befc4f3ed432d028d23d3946) | `590aaf0dda98fd42befc4f3ed432d028d23d3946` | 0.0.1 |
| [Client](https://github.com/CarlosAM03/saas-platform-client/commit/c63cfa11af2ee406a96ce327827f1e76ff28989c) | `c63cfa11af2ee406a96ce327827f1e76ff28989c` | 0.2.0+2 |

Engine main 61ca0f0 y Service main 296ed07 son merges sin diferencias de archivos respecto a sus pins respectivos. CLI main f57ad29 incorpora gobierno/CI posterior a su tag estable. Service PR #6 integrado en 8a7a6f1 añade exclusivamente documentación. No sustituir los pins operativos por HEAD documental.

## Configuración académica
Flutter Web en Vercel (deployment dpl_GFXdH2XWs53prxLCCVfVHEv5Y4dV), NestJS en Render (dep-dc3sp2p7lnhs73enmg6g), PostgreSQL en Supabase, Brevo para onboarding; Service y Engine en Docker Desktop/WSL2 Windows, Nginx y túnel ngrok, SQLite durable para metadata y snapshots RAM volátiles. Cliente usa Batch habilitado y Backend como única autoridad comercial. No publicar secretos ni datos de tenants. [Runbook de recuperación](https://github.com/CarlosAM03/prospector-service/blob/8a7a6f1ec17235bfd65f02ff033c5160aba5e3c8/docs/deployment-windows-ngrok.md).

## Evidencia
CI de main verificado: CLI 39612933705; Engine 45713444312; Service 45739519574; Backend 45739358240; Client 45912095674. PR documental Service #6: 45927790335 PASS. Render y Vercel verificados en las revisiones indicadas. Telecom: 4 lotes admitidos, 10 consultas completadas, 220 incorporaciones procesadas, 3 omisiones, 10 ACK y purgas; no equivalen a maestros nuevos. Demostración Logística con dos consultas exitosa según reporte del propietario; no auditada independientemente aquí.

## Límites y pendientes explícitos
No facturación ni cobro por uso, alta disponibilidad o escalamiento horizontal acreditado. No ensayo físico de 25 lotes live ni lote de cinco consultas en la prueba final Telecom. 502 transitorio de reconciliación recuperado, causa raíz pendiente; detalle de lote rechazado puede dar 404. Respaldo local reportado, hashes y restauración en otro host pendientes de acreditar; scripts OPS conservados en respaldo privado. No incluye backup PostgreSQL de Platform. Aceptación académica no sustituye gates comerciales, seguridad independiente ni revisión de condiciones de uso de fuentes. Mantener PR históricos Backend #6 y Client #8 fuera de la línea Batch.

## Continuidad
No mover tags existentes. Cambios futuros en ramas separadas, con ADR y aceptación del propietario. El nombre Academic v1.0.0 designa este conjunto exacto, no modifica las versiones internas ni promete compatibilidad con otros commits.
