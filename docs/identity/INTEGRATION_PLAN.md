# Plan de integración

README confirma web Workers, Supabase opcional y motor URL a MP3 pendiente; CI y web/package.json presentes.

Evaluar administración y permisos editoriales, sin imponer cuentas a web informativa ni implementar motor pendiente. Dependencias: pilotos validados, ADR, revisión de privacidad y aprobación. Fases: auditoría de rutas y CI, análisis OIDC, preview, pruebas y revisión. Riesgos: regresión, permisos cruzados y caída del proveedor. Pruebas: comandos CI existentes, acceso público, roles, token ajeno/expirado, caída, móvil. Aceptación: evidencia reproducible y revisión. Rollback: desactivar integración, revertir PR, preservar datos. Sin despliegue.

RF-IAM-19/20: registrar gates, SHA, pruebas y resultados; no aceptar regresiones ni falsear checks. No se autoriza implementación en esta PR.
