# OSOFT Premium

Sistema web para gestión de inventario, ventas, vendedores y paneles con IA.

## Contenido principal
- `osoft_premium.html`: Frontend completo (panel tenant, POS vendedores, IA, reportes).
- `lamdaosoft_vendedores_import.txt`: Backend AWS Lambda (API Gateway) para inventario, ventas, vendedores, boletas, IA, import/export.
- `osoft_api_fixed.yaml`: Especificación OpenAPI.

## Requisitos
- AWS Lambda + API Gateway (modo proxy) configurado para el backend.
- Bucket S3 configurado (por defecto `osoft-premium-data`).

## Variables de entorno (Lambda)
- `BUCKET_NAME` (opcional)
- `PREFIX` (opcional)
- `ALLOWED_ORIGINS` (opcional)
- `ADMIN_USER_KEY` (opcional)
- `TENANTS_INDEX_KEY` (opcional)
- `PRESIGN_EXPIRES` (opcional)

## Funcionalidades clave
- Inventario con imágenes (S3)
- Ventas con descuentos por línea y boletas HTML
- CRUD vendedores + KPIs por vendedor
- Dashboard con KPIs y análisis IA
- Import/Export CSV + Backup completo

## Uso
1) Subir/actualizar `lamdaosoft_vendedores_import.txt` en AWS Lambda.
2) Publicar `osoft_premium.html` en hosting web.
3) Configurar `state.apiBase` en el frontend si cambia el endpoint.

## Backup y limpieza
- `GET /tenant/export/all` genera un backup JSON.
- `POST /tenant/inventario/clean` elimina productos inactivos.

