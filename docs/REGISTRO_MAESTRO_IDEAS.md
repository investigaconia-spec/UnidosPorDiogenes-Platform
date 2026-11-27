# Registro maestro de ideas y decisiones — Unidos por Diógenes
Fecha: 2026-11-27 | Versión: 1.0 | Estado: registro de propuestas, no implementación.
Fuente: conversación de planificación con el promotor. Este documento conserva ideas para evaluarlas antes de aprobar el alcance. No contiene datos bancarios, médicos privados, firmas ni credenciales.

## 1. Objetivo y prioridades acordadas
- Meta económica de referencia: RD$2,000,000.
- Reto 10,000 × 200: 10,000 aportaciones equivalentes de RD$200. No hay mínimo obligatorio.
- Lanzar primero con Instagram existente, BHD, Banreservas y campaña GoFundMe existente; no esperar integraciones futuras.
- Construir rápido, profesional, seguro, fácil de operar, sin exigir referencias, formularios ni comprobantes al donante.
- Mantener independencia de las fundaciones y de cuentas comerciales ajenas; incorporar colaboradores sin duplicar fondos.
- Identidad candidata: Unidos por Diógenes; #Reto10000x200, #Reto200PorLaVida, #10000CorazonesPorLaVida, #UnidosPorDiogenes. Nombres definitivos pendientes.

## 2. Lanzamiento y arquitectura candidata
Instagram personal: conservar historia y fotografías autorizadas, profesionalizar el perfil, biografía con meta y enlace único, fijar historia, situación actual y cómo donar; destacados de progreso, transparencia, colaboradores y agradecimiento. Administración delegada autorizada.
Portal móvil: historia, meta, progreso, número real de transacciones, equivalentes solidarios, monto pendiente, botones BHD/Banreservas con datos verificados y copia sencilla, GoFundMe mediante enlace/widget oficial, compartir y transparencia. Sin registro obligatorio.
GitHub: código, documentación, control de versiones, agentes, pruebas, CI/CD y continuidad; no es custodio de fondos ni motor de pagos. Vercel + Next.js/TypeScript, Supabase/PostgreSQL y Auth son candidatos; Google Sheets solo exportación opcional. Apps Script/Gmail para captura de alertas; funciones/webhooks para pagos. Confirmar condiciones, costos, cuotas y permisos antes de producción.
Primera versión: registro administrativo de aportes verificados y contador calculado, luego automatización incremental. Estimación conversada 12–18 horas para versión inicial, 40–72 horas para ecosistema amplio; no compromisos de entrega. Presupuesto orientativo US$25/mes más dominio, respaldos, publicidad y comisiones; revisar antes de contratar.

## 3. Integraciones y control financiero
- BHD/Banreservas: preferir cuentas dedicadas. Probar depósitos entrantes y notificaciones por correo; verificar cobertura, referencia, autenticidad y conciliación. Correos no equivalen por sí solos a fondos liquidados. Registrar como pendientes hasta verificación. Sin exigir concepto al donante.
- GoFundMe: enlace/widget público y total público con fecha, inicialmente capturado manualmente. No asumir API pública ni acceso a registros privados. Separar total recaudado de fondos entregados. Automatización sujeta a mecanismo autorizado.
- Square (futuro): cuenta independiente del familiar administrador en EE. UU., sujeto a autorización de recaudación familiar, verificación, reglas fiscales y bancarias; no usar LLC comercial. Webhooks autenticados y conciliación. No asumir vinculación directa con bancos RD. Stripe alternativa no aprobada.
- Contabilidad: donaciones brutas, netas, comisiones, devoluciones, fondos efectivamente recibidos, gastos médicos y saldo. USD/DOP con tasa registrada. Transferencias entre canales no son nuevas donaciones.
- Registros únicos, idempotencia, roles, MFA, correcciones auditadas, sin borrado directo, copias cifradas independientes y pruebas de restauración, alertas y reintentos. Privacidad por defecto. No publicar datos de donantes sin consentimiento.

## 4. Marketing y participación
- Familiares, amistades, compañeros, empresas, comunidades, iglesias, medios e influencers comparten su relación con la causa y enlazan al mismo perfil/portal.
- Reto de invitar a diez personas, sin obligación. 1,000 promotores × 10 aportes equivalentes es un escenario matemático, no garantía.
- SEO web/social, metadatos Open Graph, hashtags, reels, historias, publicaciones colaborativas, kit para WhatsApp y enlaces de referencia opcionales.
- Meta Business Suite/Ads: prueba de presupuesto pequeño y ampliar según resultados; priorizar difusión orgánica. Medir visitas y conversiones cuando sea posible sin exponer datos médicos ni financieros. No atribuir transferencias a promotores sin evidencia.
- Generar informes diarios, hitos, imágenes y agradecimientos desde cifras verificadas; aprobación humana de contenido delicado; publicación automática condicionada a permisos.
- Separar roles de finanzas RD/USA, administración técnica, comunicación, marketing y fiscalización; agentes con alcance aislado, QA y Guardian.

## 5. Registro de ideas creativas (todas preservadas, no aprobadas para implementación inmediata)

### IDEA-001 — Palabras que dan vida
Mural de letras dibujadas con corazones. Cada RD$200 equivalentes ilumina un corazón. Palabras sugeridas: amor, familia, vida, fe, esperanza, fuerza, amistad, solidaridad. El público podría comentar, proponer palabras, elegir una palabra o posición y dedicarla. Asignación automática secuencial o al azar, o manual por administrador; selección nunca equivale a pago. Grupos pueden convocar colaboradores para completar su palabra; enlace y publicación conmemorativa al finalizar. Inspiración: cuadrícula de corazones de la captura aportada por el usuario (no se adjunta aquí).
### IDEA-002 — Corazones que escriben vida
Las palabras formadas por corazones integran un mensaje hermoso de familia, amistad, amor, unión y solidaridad. Diseño candidato con exactamente 10,000 posiciones de corazones distribuidas en letras y palabras; mural completo al alcanzar la meta. Ejemplo: «El amor de una familia, la fuerza de los amigos y la solidaridad de un pueblo, unidos por una nueva oportunidad de vida. Diógenes, no estás solo». No confundir número de corazones gráficos con número de palabras reales. Grupos pueden completar fragmentos. El mural permanece como recuerdo.
### IDEA-003 — 10,000 palabras para la vida
Ampliación explícita del usuario: una obra de exactamente DIEZ MIL PALABRAS REALES, no solamente diez mil iconos formando unas pocas palabras. Cada RD$200 acumulados equivale a revelar una palabra de un texto previamente escrito. Puede ser cuento breve, relato de esperanza, carta a la humanidad, manifiesto solidario, mensaje familiar o libro narrativo que combine formatos. Debe invitar a la unión, amor, amistad, familia, sanación emocional, generosidad y solidaridad, transmitir energía positiva y dejar una lectura memorable y universal. No inventar hechos biográficos ni prometer recuperación clínica.
Título candidato: «El día que diez mil corazones escribieron esperanza». Estructura propuesta, no definitiva: diez capítulos de mil palabras (hogar/familia, abrazo/amor, amistad, esperanza, fortaleza, generosidad, unidad, solidaridad, gratitud, vida). Cada capítulo corresponde a RD$200,000 equivalentes. Escribir y revisar previamente, definir criterio reproducible de conteo (títulos y dedicatorias aparte), verificar exactamente 10,000 palabras, revelar progresivamente y ofrecer lectura gratuita final. Los grupos podrían adoptar palabras o capítulos; propuestas externas se moderan antes de incorporar. Alternativas futuras: audiolibro, video, edición con agradecimientos autorizados.
### IDEA-004 — Recuerdo firmado por el paciente
Petición expresa: TODA persona que aporte un corazón, varios o incluso una fracción de corazón recibirá el documento PDF dedicado y firmado por el paciente que recibió la ayuda. No imponer mínimo. Libro completo de 10,000 palabras, portada, dedicatoria, firma auténtica autorizada, agradecimientos, fecha y resultado final. Regalo de agradecimiento, no producto comercial, criptomoneda ni activo financiero. La firma y dedicatoria requieren autorización expresa del paciente; no fabricar firma ni prometer entrega individual si no hay contacto. Proponer descarga pública del PDF final y entrega opcional por correo a quien lo facilite voluntariamente, sin obligar a identificarse antes de donar; evaluar personalización opcional y privacidad. Preparar contingencia de agradecimiento autorizado si no puede firmar, sin presentarlo como firmado. Entrega y formato definitivos pendientes de aprobación.

## 6. Reglas comunes de corazones, palabras y grupos
Un corazón = RD$200 equivalentes; aportes menores se acumulan, mayores generan varios equivalentes. Ejemplo RD$1,000 = cinco corazones, una transacción real. Mostrar transacciones reales por separado de equivalentes; no llamar 10,000 donantes únicos a 10,000 equivalentes. Una sola fuente financiera; asignaciones simbólicas no son nuevos ingresos. Calcular unidades completas sobre total elegible y conservar fracciones; definir tratamiento de comisiones, devoluciones, fondos iniciales y excedentes. No asignar dos veces una unidad; resolver concurrencia, correcciones y conciliación antes de activar selección. El público puede donar sin participar en el juego. No vender palabras ni condicionar la lectura a un pago. Decidir si mural y libro se combinan o son alternativas, sin sumar sus metas ni duplicar fondos.

## 7. Evaluación y orden de implementación
P0: lanzamiento con canales existentes, identidad, portal, registro seguro y transparencia.
P1: alertas bancarias probadas, automatización autorizada, kit de difusión, contadores y generación de contenido.
P2: prototipo de revelación secuencial de palabras, lector y capítulos; valorar impacto frente a esfuerzo.
P3: mural de letras, selección de posiciones, propuestas moderadas y grupos; evaluar si aporta alcance real.
P4: PDF conmemorativo y entrega, con autorización y plan de continuidad.
Las prioridades son propuestas de planificación; el promotor decidirá alcance final. Estimaciones previas de módulos creativos: mural 19–33 horas; libro y lector 13–24 horas. No sumarlas automáticamente: hay solapamientos y falta estimación de calidad editorial, accesibilidad, seguridad y entrega.
Criterios: rapidez para recaudar, fricción mínima, impacto solidario, facilidad administrativa, costo, privacidad, integridad financiera y mantenimiento. Ninguna idea futura bloquea el lanzamiento.

## 8. Pendientes y continuidad
Confirmar cuentas dedicadas y correos reales de ambos bancos, titularidad y autorización del paciente, datos iniciales conciliados, acceso Instagram, condiciones Square, mecanismo GoFundMe, hosting/base de datos y costos. Confirmar tratamiento de meta bruta/neta y gastos. Validar identidad publicitaria, texto literario, distribución y firma. Repositorio privado recomendado; no guardar datos médicos, cuentas bancarias, firmas ni secretos en GitHub.
Cada nueva idea recibe ID, fecha, descripción, dependencias, prioridad propuesta, estado y decisión explícita. No eliminar propuestas descartadas: registrar motivo. Mantener este documento como inventario vivo; cambios mediante commits trazables. No afirmar que un módulo está implementado sin evidencia y pruebas.
