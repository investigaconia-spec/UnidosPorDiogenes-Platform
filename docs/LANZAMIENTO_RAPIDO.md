# Lanzamiento rápido — alcance propuesto
2026-11-27. Registro maestro v1.2 permanece intacto. Objetivo: no demorar la recaudación por integraciones o edición literaria.
## Investigación breve
- BidMosaic (https://www.bidmosaic.com/), Together (https://togetherpixel.com/) y People's Fundraising (https://donate.allia.org.uk/features/reveals): precedentes de participación visual colectiva. No prueban resultados para esta campaña.
- GoFundMe permite insertar botón de campañas ajenas: https://www.gofundme.com/c/donate-button-individuals . Herramientas de progreso y alertas para streaming en beta: https://support.gofundme.com/hc/en-us/articles/30297868605595-Amplify-your-GoFundMe-on-your-next-stream-Live-fundraising-tools . No equivalen a API contable; no extraer datos mediante interfaces no autorizadas.
- Vercel Hobby sujeto a condiciones: https://vercel.com/legal/terms y https://vercel.com/docs/limits/fair-use-guidelines . Existe información discrepante reciente sobre excepción de donaciones; verificar elegibilidad actual antes de producción, presupuestar alternativa de pago.
- Supabase Pro desde US$25/mes, respaldo diario 7 días: https://supabase.com/pricing . Complementar con respaldo independiente y restauración probada.
- Dominio preferido 10000corazones.org; alternativas unidospordiogenes.org, reto10000x200.com, 10000palabrasporlavida.org. Consultas RDAP no accesibles: disponibilidad y precio no confirmados; no comprar sin autorización.
## Entregables
A (8–16 horas orientativas): portal móvil, identidad, enlaces existentes, datos bancarios verificados, progreso únicamente con cifras conciliadas, administración segura, compartir; pruebas antes de exposición pública.
B (paralelo): argumento, escritura y revisión de 10,000 palabras; lector secuencial y corazones fraccionables. Si no está listo, lanzar A sin bloquear donaciones. No mostrar texto inventado como historia definitiva.
C: automatizaciones autorizadas, selección individual vinculada a pagos, grupos, publicaciones y PDF final firmado con autorización. No son bloqueantes de A.
## Diseño simplificado
Next.js/TypeScript, Vercel sujeto a elegibilidad, Supabase/PostgreSQL. Un registro financiero auditado; montos exactos, duplicados y transferencias internas controlados; contador derivado, una palabra por RD$200 elegibles y fracciones visibles. Sin formularios obligatorios al donante. Registro manual conciliado para bancos y GoFundMe mientras no exista integración verificada. Nunca contabilizar clics como pagos. No exponer datos privados. GitHub para CI/CD y pruebas, no fondos. 
## Criterios de salida
Enlaces correctos, autorización del paciente, cuentas y total inicial comprobados, acceso administrativo protegido, pruebas de permisos, duplicados, fracciones y restauración. Configuración de producción y titularidad de servicios pendientes. No publicar datos ficticios ni prometer automatización no comprobada.
## Próxima acción
Prototipo funcional con datos de demostración, separado de producción; después conectar recursos reales. Objetivo de lanzamiento A: 24–48 horas de trabajo transcurrido si se dispone de accesos y revisiones; no garantía. No se contrató ningún servicio ni se compró dominio.