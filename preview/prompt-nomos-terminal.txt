PROMPT — NOMOS TERMINAL: DEJAR EL PROGRAMA COMPLETO Y FUNCIONANDO
Repo: github.com/somonholding-bot/nomos-terminal (Node puro, sin dependencias: server.mjs + public/index.html). Desplegado en Render: nomos-terminal.onrender.com (free). NO reescribir desde cero: corregir y completar lo que hay.

ESTADO ACTUAL VERIFICADO (prueba de punta a punta, 1-ene-2027):
- Funciona: login (acepta cualquier correo/clave), panel con cifras, las 3 tarjetas de contratos con su matemática, filtros (con su estado vacío), «Actualizar ahora», asistente «Preguntar».
- ROTO/INCOMPLETO: (1) «Aplicar» no abre el paquete: muestra «PAQUETE INCOMPLETO — falta data/profile.json» porque el perfil de empresa NO existe en el servidor (está gitignoreado en el repo por seguridad y nunca se cargó en Render). (2) Al recargar la página la sesión se cae y vuelve al login. (3) El campo de contraseña no tiene ojito para ver/ocultar. (4) La copia estática en northgatecapitalgroup.com/terminal/ está muerta (los botones no responden): debe apuntar al servidor vivo o ser retirada. (5) Secciones laterales sin probar/completar: Pipeline, Precios, Propuestas, Contratos, Asistente, Mi empresa — ninguna puede quedar como botón decorativo.

LO QUE DEBE QUEDAR (todo, sin excepción):
1. PERFIL DE EMPRESA CARGADO EN EL SERVIDOR: el perfil completo de Northgate Capital Group LLC (nombre legal, EIN, UEI, dirección comercial 101 Eaton St, Hampton, VA 23669, teléfono, correo contact@northgatecapitalgroup.com, NAICS, certificaciones SWaM) debe vivir en Render como archivo secreto/variables de entorno del servicio — NUNCA commiteado al repo público. Con el perfil cargado, «Aplicar» genera el paquete COMPLETO.
2. APLICAR = PAQUETE REAL: al pulsar «Aplicar — armar mi paquete» se abre una vista de paquete con: carta de presentación llena con los datos de la empresa, presupuesto construido desde la matemática de la tarjeta, matriz de cumplimiento con cada requisito de la licitación, y la lista de documentos — cada uno en inglés (versión de someter) con su copia espejo en español. Estado «LISTO PARA SOMETER» solo si no falta ningún documento ni campo; si falta algo, la vista dice exactamente qué falta. Cada documento se puede ver y descargar (PDF o .md/.txt). El programa NO somete en el portal del gobierno: el usuario descarga y sube su paquete.
3. SESIÓN PERSISTENTE: al entrar, la sesión queda guardada (token en localStorage) y recargar la página NO saca al usuario. Botón «Salir» visible para cerrar cuando él quiera.
4. OJITO EN LA CONTRASEÑA: botón de mostrar/ocultar contraseña en el login.
5. LOGIN DE ESTA FASE: sigue aceptando cualquier correo + cualquier clave (acceso por invitación); la estructura debe quedar lista para cuentas reales después sin reescribir.
6. TODAS LAS SECCIONES FUNCIONAN: Descubrir (filtros por nivel federal/estatal, rubro, tamaño pequeño/mediano/grande, fecha de cierre), Pipeline (guardar contratos y moverlos de etapa), Precios (la matemática editable: costos %, margen, gente), Propuestas (los paquetes generados), Contratos, Asistente «Preguntar» (responde con los datos cargados) y Mi empresa (ver/editar el perfil). Si una sección no tiene datos, muestra un estado vacío honesto — nunca un botón muerto.
7. MATEMÁTICA EN CADA TARJETA (formato fijo, sin excepción): por cuánto se va, costos ≈, ganancia ≈, tiempo/duración, cuánta gente lleva. Si la fuente no publica valor, se estima por pies cuadrados/mercado y se etiqueta «estimado». Nunca una tarjeta sin números.
8. IDIOMA EN/ES COMPLETO: interruptor dentro de la app que cambia TODA la interfaz (no un aviso); documentos de someter en inglés con espejo en español.
9. MARCA: logo = la puerta de Northgate simplificada (SVG dorada con estrella), nombre NOMOS TERMINAL con la tipografía del logo de Northgate (Exo 2 itálica ancha, NOMOS crema / TERMINAL dorado), interfaz de trabajo clara y profesional (fondo crema/blanco, tarjetas blancas, un solo acento), diseño responsive que se ve bien en teléfono.
10. LA COPIA WEB: los enlaces «Entrar/Sign In» de northgatecapitalgroup.com/nomos-terminal/ (EN y ES) deben llevar al servidor vivo (nomos-terminal.onrender.com); la ruta /terminal/ del sitio redirige al servidor. Nada de copias estáticas muertas.
11. DATOS: las 3 oportunidades reales cargadas (Virginia Beach RFP-132255, USACE Sources Sought W91236-27-Q-A001, Library of Congress NAVCC) con sus fechas y fuentes; el endpoint /api/sync reporta el estado real de cada fuente (SAM.gov requiere SAM_API_KEY — si no está, lo dice, no inventa datos).

REGLAS: cero dependencias nuevas sin justificar; no romper /api/oportunidades ni /api/paquete/:id (extender, no sustituir); el repo NO contiene datos sensibles (EIN/UEI solo en el servidor); cada cambio con commit descriptivo en main; Render redespliega solo desde main.

PRUEBAS DE ACEPTACIÓN (todas deben pasar en vivo en nomos-terminal.onrender.com):
a) Entrar con cualquier correo/clave, recargar la página 2 veces: sigue adentro.
b) El ojito muestra y oculta la contraseña.
c) Filtros: Federal=2, Estatal=1, Jardinería+ Estatal= vacío con su mensaje, Todos=3.
d) «Aplicar» en Virginia Beach abre el paquete: LISTO PARA SOMETER, 0 faltantes, documentos visibles y descargables, presupuesto con las cifras de la tarjeta.
e) El asistente responde «¿qué contrato cierra primero?» con el Sources Sought (2027-01-13).
f) El interruptor EN/ES cambia toda la interfaz.
g) Desde el teléfono (ancho 400px) todo se lee y se toca sin cortes.
ENTREGA: resumen en español simple de qué se corrigió, qué commit lo trae y el resultado de cada prueba (a–g) en vivo. Si una prueba falla, se dice cuál y por qué — nada de «listo» sin verificar.
