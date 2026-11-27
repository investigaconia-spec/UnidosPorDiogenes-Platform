# Registro maestro de ideas y decisiones — Unidos por Diógenes
Fecha: 2026-11-27 | Versión: 1.3 | Estado: registro de propuestas, no implementación.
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

### IDEA-005 — Libro solidario interactivo y dominio propio
Fecha: 2026-11-27. Estrategia creativa priorizada por el promotor. La historia de 10,000 palabras reales se verá públicamente mientras se revela con las aportaciones. Dominio propio como identidad y enlace central de la campaña; candidatos no verificados: 10000corazones.org, unidospordiogenes.org, corazonesqueescribenvida.org, 10000palabrasporlavida.org y reto10000x200.com. No contratar sin aprobación.
El visitante podrá pulsar un corazón disponible, elegir varios o indicar un importe libre. La selección es opcional, no una compra comercial, y no acredita un pago. Las donaciones externas verificadas (BHD, Banreservas, GoFundMe y futuros proveedores autorizados) completarán automáticamente posiciones disponibles, sin exigir referencia, formulario ni comprobante adicional. Selección específica únicamente cuando exista vínculo verificable con el pago; de lo contrario, asignación automática. Proteger posiciones concurrentes mediante operaciones transaccionales y reservas temporales si se implementan. Mostrar progreso en tiempo real o mediante actualización periódica y lectura continua de la historia, sin impedir el acceso por falta de aportación. Propuesta técnica: Next.js/TypeScript, Vercel, Supabase/PostgreSQL, Auth y Realtime según cuotas. La redacción, el conteo exacto, la interfaz y el sistema financiero se desarrollarán coordinadamente. Mantener lanzamiento inicial con canales existentes y no esperar Square. Estimación previa del libro interactivo y plataforma: 39–68 horas orientativas, pendiente de reestimación; no garantía.

### IDEA-006 — Cada pedacito de corazón cuenta
Fecha: 2026-11-27. Requisito explícito aprobado para integrar al diseño inicial del libro interactivo: no imponer mínimo propio de campaña; aceptar cualquier cantidad que admita el medio de pago. RD$200 es referencia simbólica, nunca condición de participación. La persona puede fraccionar un corazón como quiera, aportar a uno parcialmente completado o elegir varios. Mostrar llenado proporcional: RD$10 = 5%, RD$25 = 12.5%, RD$50 = 25%, RD$75 = 37.5%, RD$100 = 50%, RD$150 = 75%, RD$200 = 100%. Varias personas pueden completar un mismo corazón; ejemplo 25 + 50 + 25 + 100 = RD$200. Aportaciones superiores llenan varios corazones y conservan el remanente. Una palabra completa se revela al completar su corazón; la revelación parcial de letras es una alternativa visual futura pendiente de decisión.
Mensaje inclusivo: «No necesitas donar un corazón completo. Un pedacito del tuyo también puede escribir nuestra historia». «Cada peso cuenta». Hashtag candidato: #CadaPedacitoCuenta. Igual reconocimiento y acceso al PDF dedicado y firmado para cualquier aporte, sujeto a autorización de firma y mecanismo de entrega de IDEA-004. No presionar ni jerarquizar donantes por importe.
Control técnico: almacenar montos monetarios exactos en unidades menores enteras, sin redondear ni perder fracciones; registrar moneda original y conversión con regla explícita; usar transacciones atómicas, identificadores únicos y conciliación. La suma de asignaciones jamás excederá los fondos elegibles verificados. No duplicar aportes, no completar corazones por clics, no sumar transferencias internas. Distinguir transacciones reales, corazones completos, fracciones y palabras reveladas. Definir tratamiento de devoluciones y comisiones antes de producción. Probar aportes pequeños, múltiples, simultáneos, externos, duplicados, devoluciones y cumplimiento exacto de la meta. La experiencia no debe agregar fricción a quien solo desea transferir.

### IDEA-007 — Desarrollo literario e impacto social
Fecha: 2026-11-27. Estado: propuesta registrada para estudio conjunto y aprobación editorial final; no obra redactada ni implementación.
Petición del promotor: fundamentar la historia en exactamente 10,000 palabras reales y en los valores de familia, integración, amor, solidaridad, humanidad, fraternidad y amistad. Crear una historia breve con enganche, capaz de despertar interés por seguir leyendo y generar impacto social mediante la solidaridad. No limitarse a una colección de reflexiones ni a un mensaje publicitario; dejar una lectura positiva, memorable y compartible en familia.
Formato candidato: novela corta de ficción social y familiar, accesible a jóvenes y adultos, con trama continua, personajes, conflictos, incertidumbre, reconciliación y desenlace esperanzador. Ambientación propuesta: un pueblo dominicano. Título provisional: «El día que diez mil corazones cambiaron el mundo». Alternativas literarias de IDEA-003 se conservan para evaluación. Aproximadamente 60 páginas con ilustraciones, portada y material complementario; paginación dependiente del diseño. Las 10,000 palabras corresponden únicamente a la narración, no a títulos, dedicatorias, agradecimientos ni paratextos; definir y verificar conteo reproducible antes de publicar.
Argumento candidato: una familia afronta una dificultad que parece imposible; una niña descubre que muchas contribuciones pequeñas pueden transformar la situación. Su iniciativa moviliza a un pueblo, reconcilia amistades y familias, une generaciones, culturas y personas de distintas condiciones económicas. El proceso incluye obstáculos reales y acontecimientos inesperados. El cambio alcanza tanto a quienes reciben como a quienes ofrecen ayuda. Personajes y argumento ficticios: no atribuir hechos inventados al paciente ni prometer resultados médicos.
Estructura candidata, no definitiva (1,000 palabras narrativas por capítulo):
1. El pueblo que olvidó mirarse — Humanidad.
2. Cuando el hogar tiembla — Familia.
3. La promesa de una niña — Amor.
4. El amigo que regresó — Amistad.
5. Un pedacito de corazón — Generosidad.
6. Los desconocidos también son hermanos — Fraternidad.
7. Las heridas que nadie veía — Empatía y reconciliación.
8. Un pueblo sin fronteras — Integración y unidad.
9. La noche de los diez mil corazones — Solidaridad.
10. El mundo que dejamos a nuestros hijos — Esperanza y legado.

Muestra de apertura propuesta (no texto definitivo):
> La mañana en que Lucía decidió cambiar el mundo, llevaba en el bolsillo veinticinco pesos y una pregunta que ningún adulto había sabido responderle.
>
> Tenía nueve años, dos trenzas siempre desiguales y la extraña costumbre de guardar las monedas que encontraba para comprar cosas que nunca eran para ella.
>
> Aquella mañana encontró a su abuela llorando frente a la ventana.
>
> —Abuela, ¿cuánto cuesta salvar una vida?
>
> La mujer permaneció en silencio. Había preguntas para las que ni siquiera sus setenta años tenían respuesta.
>
> —A veces, hija, cuesta más de lo que una familia tiene.
>
> Lucía abrió lentamente su pequeña mano y dejó caer las monedas sobre la mesa.
>
> —Entonces habrá que buscar más familias.
>
> Su abuela sonrió entre lágrimas. Ninguna de las dos imaginaba que aquella sencilla respuesta cambiaría para siempre la historia de su pueblo.
>
> Y que, muchos años después, miles de personas recordarían aquella mañana como el día en que aprendieron que nadie era demasiado pobre para compartir un pedacito de su corazón.

Criterios editoriales: valores expresados a través de acciones y decisiones de personajes, sin sermones; emoción sin explotación de la tristeza; enganche desde la primera página y al final de cada capítulo; diversidad e integración; continuidad narrativa, lenguaje accesible y final memorable. Mostrar que ayudar también significa compartir, acompañar, escuchar y movilizar a otros, sin exigir dinero ni culpabilizar. Revisar la frase de cierre de la muestra para evitar insinuar que toda persona tiene obligación o capacidad económica de donar.
Integración con IDEA-003/004/005/006: escribir y revisar previamente la obra, revelar palabras según aportes elegibles verificados, permitir aportes fraccionarios y lectura pública sin obligación de donar. Cada capítulo completado puede generar contenido compartible; mantener la trama legible mediante revelación secuencial inicial. PDF final dedicado y firmado con autorización del paciente, para todos los colaboradores sin distinción de importe. La obra debe tener valor independiente de la campaña y no prometer curación ni presentar donaciones como compra de un producto.
Mensaje candidato: «No todos podemos cambiar el mundo entero, pero todos podemos cambiar una pequeña parte del mundo de alguien».
Evaluación final: comparar formatos, títulos, argumento, capítulos, extensión, calidad del enganche, accesibilidad, impacto social potencial, esfuerzo editorial y compatibilidad con la plataforma. Priorizar lanzamiento de recaudación sin esperar al libro completo; desarrollar escritura y revisión en paralelo cuando se apruebe. No afirmar impacto demostrado sin medición. No cerrar decisiones creativas ni alterar propuestas anteriores sin autorización.

### IDEA-008 — Estrategia integrada y dos alternativas simplificadas
Fecha: 2026-11-27. Estado: alternativas para decisión final, no implementación.
Preservar planteamiento integrado anterior: una campaña, una meta de RD$2,000,000, aportaciones libres, libro de 10,000 palabras, corazones fraccionables, grupos solidarios, mural y mensaje colectivo como publicidad, aportación directa siempre disponible. Difusión por tarjetas compartibles voluntarias sin publicar importe, invitación a familiares, amigos, comunidades, empresas, escuelas, iglesias, influencers y medios. Ejemplo hipotético sin duplicidades: 1,000 promotores x RD$1,000 + 100 grupos x RD$5,000 + 50 empresas x RD$10,000 = RD$2,000,000; no previsión garantizada.
Nueva instrucción del promotor: máxima simplicidad y rapidez; presentar dos alternativas independientes para comparación, no seis sistemas.
- Opción A — 10,000 palabras para la vida. Una historia original de 10,000 palabras sobre familia, integración, amor, amistad, humanidad, fraternidad y solidaridad. Cada RD$200 elegibles acumulados revela una palabra en orden; importes menores se acumulan sin mínimo propio. Lectura pública, contador único y donación directa mediante canales existentes. PDF gratuito dedicado y firmado sujeto a autorización. Eliminar del alcance inicial mural, selección de letras o posiciones, adopción de capítulos, mecánicas de juego adicionales y grupos como funcionalidad técnica. Difusión social sencilla. No bloquear recaudación por escritura o automatizaciones.
- Opción B — Unidos por una oportunidad de vida. Campaña directa, sin libro interactivo, palabras desbloqueables, corazones fraccionables ni juegos. Historia real autorizada, fotos autorizadas, meta, progreso verificado, medios de pago, transparencia, compartir y movilización de colaboradores y promotores. Aportación libre y reconocimiento voluntario sin cuantía pública. Priorizar difusión orgánica, testimonios autorizados, contacto con empresas y comunidades, y publicidad de prueba si se aprueba.
Base común: una fuente financiera, conciliación sin duplicar transferencias, BHD/Banreservas/GoFundMe verificados, sin formularios ni comprobantes obligatorios, privacidad, administración protegida. No contratar servicios ni publicar cifras no verificadas. Comparar velocidad, facilidad de comprensión, impacto potencial, carga operativa y costo. Opción B puede ser el lanzamiento inicial y A una ampliación si se aprueba; no decidir automáticamente. Mantener intactas las ideas 001–007.

## 6. Reglas comunes de corazones, palabras y grupos
Un corazón = RD$200 equivalentes; aportes menores se acumulan, mayores generan varios equivalentes. Ejemplo RD$1,000 = cinco corazones, una transacción real. Mostrar transacciones reales por separado de equivalentes; no llamar 10,000 donantes únicos a 10,000 equivalentes. Una sola fuente financiera; asignaciones simbólicas no son nuevos ingresos. Calcular unidades completas sobre total elegible y conservar fracciones; definir tratamiento de comisiones, devoluciones, fondos iniciales y excedentes. No asignar dos veces una unidad; resolver concurrencia, correcciones y conciliación antes de activar selección. El público puede donar sin participar en el juego. No vender palabras ni condicionar la lectura a un pago. Decidir si mural y libro se combinan o son alternativas, sin sumar sus metas ni duplicar fondos.

## 7. Evaluación y orden de implementación
P0: lanzamiento con canales existentes, identidad, portal, registro seguro y transparencia.
P1: alertas bancarias probadas, automatización autorizada, kit de difusión, contadores y generación de contenido.
P2: libro interactivo priorizado: revelación secuencial, lector, capítulos y corazones fraccionables (IDEA-005/006); preparar arquitectura desde P0. Dominio propio prioritario, disponibilidad y contratación pendientes.
P3: mural de letras, selección de posiciones, propuestas moderadas y grupos; evaluar si aporta alcance real.
P4: PDF conmemorativo y entrega, con autorización y plan de continuidad.
Las prioridades son propuestas de planificación; el promotor decidirá alcance final. Estimaciones previas de módulos creativos: mural 19–33 horas; libro y lector 13–24 horas. No sumarlas automáticamente: hay solapamientos y falta estimación de calidad editorial, accesibilidad, seguridad y entrega.
Criterios: rapidez para recaudar, fricción mínima, impacto solidario, facilidad administrativa, costo, privacidad, integridad financiera y mantenimiento. Ninguna idea futura bloquea el lanzamiento.

## 8. Pendientes y continuidad
Confirmar cuentas dedicadas y correos reales de ambos bancos, titularidad y autorización del paciente, datos iniciales conciliados, acceso Instagram, condiciones Square, mecanismo GoFundMe, hosting/base de datos y costos. Confirmar tratamiento de meta bruta/neta y gastos. Validar identidad publicitaria, texto literario, distribución y firma. Repositorio privado recomendado; no guardar datos médicos, cuentas bancarias, firmas ni secretos en GitHub.
Cada nueva idea recibe ID, fecha, descripción, dependencias, prioridad propuesta, estado y decisión explícita. No eliminar propuestas descartadas: registrar motivo. Mantener este documento como inventario vivo; cambios mediante commits trazables. No afirmar que un módulo está implementado sin evidencia y pruebas.
