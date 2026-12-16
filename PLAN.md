# PLAN · Ruta Inglés

> Este archivo es la **fuente de verdad** del proyecto. Cada vez que avancemos,
> se actualiza aquí: lo hecho se marca con `[x]`, lo pendiente con `[ ]`.
> Última actualización: 2026-12-13 (Versión 9: nuevas secciones Entrenar, Diálogos, Errores comunes y Mi progreso; diccionario de 3,650 palabras; 557 verbos; Situaciones con 100 o más frases; Gramática con 51 reglas y mini-quiz)

---

## 1. Estado actual (resumen)

| Qué | Estado |
|---|---|
| Página web (un solo archivo `index.html`) | ✅ Funciona |
| Lecciones 1 a 1000 (explicación, vocabulario, ejercicios, canciones) | ✅ Completas (Bloques 1 a 10 terminados) |
| Verbos: 557 en orden alfabético (157 irregulares y 400 regulares frecuentes), cada uno con imagen (emoji y escena), las 4 formas con pronunciación y traducción | ✅ Ampliado (versión 4). Faltan miles de verbos menos comunes (ver sección 3d) |
| Verbos: conjugador en 11 tiempos (afirmativa, negativa y pregunta por sujeto) y tabla de los 11 tiempos para cualquier sujeto | ✅ Completo (versión 2 y 3) |
| Situaciones: escuela, trabajo, restaurante, hospital, negocios, tienda y banco, con 102 o 103 frases cada una, buscador de frases, vocabulario, diálogo y consejos | ✅ Completas (versión 4) |
| Diccionario: 3,650 palabras frecuentes de la A a la Z, con buscador, filtro por letra, traducción, pronunciación y audio | ✅ Funciona (versión 10). Faltan decenas de miles de palabras para llegar a 90,000 (ver sección 3f) |
| Entrenar: escuchar y escribir, ordenar la frase, emparejar, escuchar y elegir, hablar (reconocimiento de voz del navegador) y repaso de errores | ✅ Funciona (versión 9). El reconocimiento de voz depende del navegador (Chrome en computadora o Android) |
| Diálogos: 14 conversaciones de la vida diaria, con audio por línea, traducción y preguntas de comprensión | ✅ Funciona (versión 9) |
| Errores comunes de hispanohablantes: 42 trampas (falsos amigos, orden, artículos, preposiciones, verbos, plurales, pronunciación) con modo prueba | ✅ Funciona (versión 9) |
| Mi progreso: racha, meta diaria, prueba de ubicación, examen por bloque, velocidad de voz, exportar e importar el progreso | ✅ Funciona (versión 9). Sin sincronización automática entre equipos |
| Gramática: 51 reglas de básico a avanzado, cada una con fórmula, explicación del porqué, ejemplos con traducción y pronunciación, y mini-quiz con retroalimentación | ✅ Completa (versión 4). Pendiente revisión por hablante nativo |
| Pronunciación para mexicanos | ✅ Completa |
| Estrategias de expertos (10) | ✅ Completas |
| Canciones: 16 (12 originales y 4 de dominio público), con subtítulos en español y pronunciación en cada línea | ✅ Completas (versión 2) |
| Práctica interactiva: 4 juegos (ordenar oraciones, tiempos verbales, emparejar, escucha y completa) | ✅ Funciona (versión 2) |
| Tarjetas de repaso (cajas tipo Leitner) | ✅ Funcionan |
| Validador de contenido (`tools/validar-datos.js`) | ✅ Pasa sin errores |
| Generador del `index.html` único (`tools/construir.js`) | ✅ Listo |
| Licencia del repositorio (MIT para código, CC BY-NC-SA 4.0 para contenido) | 🟨 Archivos preparados; falta subirlos (ver sección 4) |
| Publicación en GitHub | ⬜ Pendiente (ver sección 2) |

---

## 2. Cómo subir a GitHub

> **Regla de oro:** sube **`index.html`**, **`PLAN.md`**, **`README.md`**, **`LICENSE`** y **`LICENSE-CONTENIDO.md`**. El `index.html`
> ya lleva dentro todo el CSS y el JavaScript, así que no necesita las carpetas `css/` ni `js/`.
> Si esas carpetas ya subieron antes, no hace falta borrarlas; son solo las fuentes.
> Por qué: si solo subes `index.html` y no están las carpetas, la página se ve sin estilos y sin datos.


### Opción A: sin usar terminal (la más fácil)

Ya tienes el repositorio creado, así que solo actualizas dos archivos.

- [ ] 1. Descarga los cinco archivos que adjunté en el chat: **`index.html`**, **`PLAN.md`**, **`README.md`**, **`LICENSE`** y **`LICENSE-CONTENIDO.md`**.
- [ ] 2. Abre tu repositorio `ruta-ingles` en GitHub.
- [ ] 3. Pulsa **Add file → Upload files**.
- [ ] 4. Arrastra los cinco archivos. Si te pregunta si reemplazar, di que sí.
- [ ] 5. Abajo, pulsa **Commit changes**.
- [ ] 6. Espera 1 a 2 minutos y recarga tu sitio: `https://TU-USUARIO.github.io/ruta-ingles/`.

Primera vez (si aún no activas Pages): **Settings → Pages**, **Deploy from a branch**, rama `main`, carpeta `/ (root)`.

**Si no aparece el archivo `.nojekyll`** (los archivos que empiezan con punto a veces se ocultan): en GitHub pulsa **Add file → Create new file**, escribe `.nojekyll` como nombre, déjalo vacío y guarda con **Commit changes**.

### Opción B: con terminal (si ya usas git)

```bash
cd ruta-ingles                      # la carpeta ya descomprimida
git init
git add .
git commit -m "Ruta Inglés: lecciones 1 a 30"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/ruta-ingles.git
git push -u origin main
```

Después activa GitHub Pages igual que en el paso 6 de la Opción A.

### Cómo actualizar después

- [ ] Reemplaza **`index.html`** y **`PLAN.md`** (cambian en cada lote). `README.md`, `LICENSE` y `LICENSE-CONTENIDO.md` solo cuando cambien.
- [ ] En GitHub: **Add file → Upload files → Commit changes**. (O con git: `git add . && git commit -m "..." && git push`.)

---

## 3. Checklist de lecciones por bloque

Cada fila es un **lote**: de 10 niveles en el Bloque 1 (1 a 60) y de 20 a 40 niveles desde el 61, a pedido de Kevin para avanzar más rápido. Un lote se marca como terminado cuando todas sus lecciones
tienen explicación, vocabulario (5 a 8 palabras), al menos 4 ejercicios y, si aplica, una canción,
y pasan `node tools/validar-datos.js`.

Los nombres de los lotes son el plan propuesto; se pueden cambiar antes de empezar cada uno.

### Bloque 1 · Cimientos (niveles 1 a 100) · A0 → A1

- [x] 1 a 10 · Saludos, presentaciones, números, familia, colores, restaurante, to be, to have, presente simple, preguntas, días
- [x] 11 a 20 · Presente continuo, pasado simple, pronunciación, modales, pronombres, mercado, lugares, direcciones, ropa, cuerpo
- [x] 21 a 30 · Clima, rutina, gustos, some/any/much/many, comparativos, superlativos, pasado de to be, going to, presente perfecto, llamadas
- [x] 31 a 40 · La casa, muebles, preposiciones, hay/no hay, tareas del hogar, pedir ayuda, describir casa, rentar, servicios y repaso
- [x] 41 a 50 · Profesiones, lugares de trabajo, horarios, verbos del trabajo, salario, habilidades, oficina, jefe y clientes, y repaso
- [x] 51 a 60 · Comidas: desayuno, alimentos, frutas, restaurante, bebidas, cocina, utensilios, sabores, compras y repaso
- [x] 61 a 100 · Transporte y ciudad, hora exacta, fechas y calendario, verbos de la vida diaria, repasos de los niveles 1 a 90 y examen del bloque (lotes de 40 niveles)

### Bloque 2 · Tiempo y rutina (niveles 101 a 200) · A1

- [x] 101 a 110 · Preguntas y negativos del presente simple, wh-, rutina y repaso profundo
- [x] 111 a 120 · Horarios, agenda, cita médica, reuniones y planes (ajustado: los meses y las estaciones ya estaban en 75 a 80)
- [x] 121 a 130 · Presente continuo: forma, ortografía, ahora mismo, planes y conversación
- [x] 131 a 140 · Adverbios de frecuencia, manera, grado, tiempo y lugar
- [x] 141 a 150 · Fechas completas, formatos de México y EE. UU., años, festivos (ajustado para no repetir meses y estaciones)
- [x] 151 a 160 · How often, how long, how many, how far, more y less
- [x] 161 a 170 · Preposiciones de lugar, tiempo y movimiento
- [x] 171 a 180 · Verbos de movimiento: go, come, leave, arrive, take, bring, climb, enter
- [x] 181 a 190 · Pasatiempos, deportes, música, juegos e invitaciones
- [x] 191 a 200 · Repaso del bloque 2 y examen de bloque (lotes de 10, todo en un turno)

### Bloque 3 · Pasado y futuro (niveles 201 a 300) · A1 → A2

- [x] 201 a 210 · Pasado regular: -ed, ortografía, sonidos t/d/id, did/didn't, respuestas cortas, marcadores de tiempo, wh- en pasado, repaso
- [x] 211 a 220 · Pasado irregular: 50 verbos en 10 grupos de 5
- [x] 221 a 230 · Pasado continuo: forma, when/while, negativos y preguntas, describir escenas, interrupciones
- [x] 231 a 240 · Presente perfecto: have/has, for y since, participios, ever/never, just/already/yet, been to y gone to
- [x] 241 a 250 · Futuro con will: promesas, predicciones, decisiones, negativos, shall, expresiones de tiempo
- [x] 251 a 260 · Condicional tipo 1: if, unless, when frente a if, preguntas y repaso
- [x] 261 a 270 · Going to, be about to, presente simple para horarios, used to y sus contrastes, historias de la infancia
- [x] 271 a 280 · Historias de viajes, familia, personales y conectores de orden (first, then, after that, finally)
- [x] 281 a 290 · Historias de trabajo, viajes, cambios de vida, anécdotas, noticias, planes, lecciones y personas importantes
- [x] 291 a 300 · Repaso por tiempos (pasado, presente perfecto, futuro, condicional, used to) y examen del bloque 3

### Bloque 4 · Conversación diaria (niveles 301 a 400) · A2

- [x] 301 a 310 · Small talk: clima, preguntas sociales, familia, trabajo, cierre, invitaciones y repaso
- [x] 311 a 320 · Opiniones: I think, I believe, I agree, desacuerdo con respeto, because y repaso
- [x] 321 a 330 · Compras, pagos, devoluciones, cambios, envíos, probador y descuentos
- [x] 331 a 340 · Restaurante: reservas, alergias, recomendaciones, ajustes, cuenta, quejas, bebidas y para llevar
- [x] 341 a 350 · Teléfono y mensajes: contestar, dejar y tomar recados, deletrear, abreviaturas y agendar
- [x] 351 a 360 · Citas médicas: síntomas, partes del cuerpo, alergias, recepción, recetas y urgencias
- [x] 361 a 370 · Vecindario y servicios: banco, cajero, correo, reparaciones, tienda, internet y recibos
- [x] 371 a 380 · Favores, aceptar o declinar, disculpas, aceptar disculpas y repaso
- [x] 381 a 390 · Consejos con should y had better: salud, trabajo, viaje, amigos, advertencias y pedir consejo
- [x] 391 a 400 · Exámenes prácticos (charla, compras, salud, viajes, opiniones, teléfono, consejos) y examen del bloque 4

### Bloque 5 · Gramática sólida (niveles 401 a 500) · B1

- [x] 401 a 410 · Condicional tipo 2: would, were, negativos, preguntas, I wish, could y might, repaso
- [x] 411 a 420 · Condicional tipo 3: would have, arrepentimientos, may have, contraste con tipo 2, repaso
- [x] 421 a 430 · Oraciones de relativo: who, which, that, where, whose, omisión y coma
- [x] 431 a 440 · Voz pasiva: presente, pasado, by, negativos y preguntas, modales, presente perfecto, repaso
- [x] 441 a 450 · Estilo indirecto: say/tell, cambio de tiempos, preguntas, órdenes, pronombres y noticias
- [x] 451 a 460 · Phrasal verbs I: get up, look for, turn on, put on, come back, pick up, give up y repaso
- [x] 461 a 470 · Phrasal verbs II: call off, fill out, check in, bring up, go over, work out, take on, make up y repaso
- [x] 471 a 480 · Conectores: however, although, because, so, also, while, despite, on the other hand, for example
- [x] 481 a 490 · Gerundio e infinitivo: enjoy, want to, stop doing o stop to, try, adjetivos y propósito
- [x] 491 a 500 · Repasos por bloques (condicionales, relativos, pasiva, estilo indirecto, conectores, gerundio) y examen del bloque 5

### Bloque 6 · Mundo laboral (niveles 501 a 600) · B1 → B2

- [x] 501 a 510 · Vocabulario de oficina
- [x] 511 a 520 · Entrevista de trabajo: presentarte y responder
- [x] 521 a 530 · Currículum y carta de presentación
- [x] 531 a 540 · Correos formales
- [x] 541 a 550 · Reuniones y presentaciones
- [x] 551 a 560 · Negociar y dar retroalimentación
- [x] 561 a 570 · Horarios y puntualidad
- [x] 571 a 580 · Quejas y problemas laborales
- [x] 581 a 590 · Números, porcentajes y gráficas
- [x] 591 a 600 · Repaso del bloque 6 y examen de bloque

### Bloque 7 · Viajes y servicios (niveles 601 a 700) · B2

- [x] 601 a 610 · Aeropuerto y migración
- [x] 611 a 620 · Reservar hotel
- [x] 621 a 630 · Renta de auto y transporte
- [x] 631 a 640 · Banco, cajero y tarjetas
- [x] 641 a 650 · Seguros y trámites
- [x] 651 a 660 · Emergencias y policía (vocabulario básico)
- [x] 661 a 670 · Restaurantes de viaje y alergias
- [x] 671 a 680 · Describir lugares turísticos de México en inglés
- [x] 681 a 690 · Problemas en viaje: retraso, equipaje perdido
- [x] 691 a 700 · Repaso del bloque 7 y examen de bloque

### Bloque 8 · Opinión y argumento (niveles 701 a 800) · C1

- [x] 701 a 710 · Expresar acuerdo y desacuerdo
- [x] 711 a 720 · Argumentar con razones
- [x] 721 a 730 · Hipótesis y especulación: might, could
- [x] 731 a 740 · Presentar un tema
- [x] 741 a 750 · Narrar anécdotas complejas
- [x] 751 a 760 · Describir gráficas y tendencias
- [x] 761 a 770 · Resumir textos
- [x] 771 a 780 · Debate: concesión y contraargumento
- [x] 781 a 790 · Noticias y temas de actualidad
- [x] 791 a 800 · Repaso del bloque 8 y examen de bloque

### Bloque 9 · Matices (niveles 801 a 900) · C1 → C2

- [x] 801 a 810 · Idioms de uso común I (break the ice, hit the sack, piece of cake, beat around the bush, pull someone's leg)
- [x] 811 a 820 · Idioms de uso común II (back to square one, blessing in disguise, elephant in the room, see eye to eye) y repaso
- [x] 821 a 825 · Phrasal verbs avanzados (come up with, bring about, put up with, carry out, hold off, go ahead with) y repaso
- [x] 826 a 834 · Registro formal contra informal (peticiones corteses, verbos formales, correos, informal, desacuerdo formal, solicitudes)
- [x] 835 a 840 · Collocations (make a decision, take a break, do homework, pay attention, heavy rain, highly recommended) y repaso
- [x] 841 a 850 · Modales perfectos (must have, might have, can't have, should have, needn't have) y repaso
- [x] 851 a 860 · Inversión y énfasis (never, not only, hardly ... when, no sooner ... than, only then, oraciones hendidas, do) y repaso
- [x] 861 a 870 · Subjuntivo (suggest, demand, it's essential that, wish + were, lest) y condicionales formales (should you, were it not for, provided that) y repaso
- [x] 871 a 880 · Estructuras formales (with regard to, on behalf of, albeit, whereas, hence, pursuant to, in accordance with, insofar as) y repaso
- [x] 881 a 890 · Lectura de artículos (abstract, hipótesis, metodología, hallazgos, implicaciones, limitaciones, revisión de literatura, citas, skimming, inferencia)
- [x] 891 a 900 · Repaso del bloque 9 y examen de bloque

### Bloque 10 · Maestría (niveles 901 a 1000) · C2

- [x] 901 a 910 · Escritura académica: hedging, nominalización, conectores, citas, tesis, limitaciones
- [x] 911 a 920 · Ensayo argumentativo: balance, concesión, refutación, falacias, conclusiones
- [x] 921 a 930 · Presentaciones orales avanzadas: gancho, transiciones, preguntas difíciles, gráficas, persuasión
- [x] 931 a 940 · Pronunciación fina: acento, entonación, unión, schwa, formas reducidas, pares mínimos, TH
- [x] 941 a 950 · Variantes EE. UU. y Reino Unido: ortografía, casa, ropa, auto, vacaciones, restaurante, escuela
- [x] 951 a 960 · Lectura de literatura corta: narrador, tema, tono, conflicto, poesía, figuras retóricas, crítica
- [x] 961 a 970 · Traducción y mediación: literal y sentido, falsos amigos, modismos, registro, subtítulos
- [x] 971 a 980 · Escritura creativa: escena, diálogo, punto de vista, imágenes, final abierto
- [x] 981 a 990 · Entrevistas profesionales avanzadas: método STAR, salario, errores, liderazgo, seguimiento
- [x] 991 a 1000 · Examen final: lectura, gramática, vocabulario de precisión, escritura, pronunciación, modismos, escucha

## 3b. Versión 2: mejoras (2026-12-13)

- [x] Conjugador: 11 tiempos (presente simple y continuo, pasado simple y continuo, presente perfecto y perfecto continuo, pasado perfecto, futuro con will, going to y continuo, condicional con would).
- [x] Conjugador: cada tiempo muestra afirmativa, negativa y pregunta para cada sujeto (I, you, he, she, we, they). El verbo be no tiene formas de perfecto continuo ni de futuro continuo, y así se indica.
- [x] Situaciones de uso para los cinco tiempos nuevos (`js/data/tiempos-extra.js`).
- [x] Canciones: cada línea tiene traducción al español y pronunciación MX debajo (`js/data/canciones-traducidas.js`).
- [x] Canciones: 6 nuevas (4 originales: What Time Is It?, Where Are You From?, Let's Go Shopping, I Lost My Keys; 2 de dominio público: Mary Had a Little Lamb, Hickory Dickory Dock). Total: 16.
- [x] Canciones: botón para escuchar cada línea y casilla para ocultar los subtítulos.
- [x] Sección nueva "Práctica" (`js/practica.js`) con cuatro juegos: ordena la oración, elige el tiempo verbal según sujeto y forma, empareja inglés con español, y escucha y completa la última palabra de una línea de canción.
- [x] Textos desactualizados corregidos (conjugador, canciones, pie de página).
- [ ] Pendiente para una versión 3: más juegos (dictado, verbos irregulares en memoria), audio de voz nativa, y revisar a mano las traducciones de canciones.

---

## 3c. Versión 3: verbos completos y situaciones (2026-12-13)

- [x] Verbos: catálogo de 188 verbos frecuentes (`js/data/base.js`, `verbos-extra.js`, `verbos-nuevos.js`), ordenados alfabéticamente al cargar la página.
- [x] Verbos: cada verbo tiene imagen (emoji grande más una escena en español que sirve de imagen mental), marca de regular o irregular y su traducción (`js/data/verbos-meta.js`).
- [x] Verbos: las cuatro formas (base, 3ª persona, pasado, participio y -ing) con pronunciación para hispanohablantes debajo de cada una y botón para escucharlas.
- [x] Verbos: buscador en inglés o en español y filtro de regulares e irregulares.
- [x] Verbos: tabla de los 11 tiempos para el sujeto que se elija (afirmativa, negativa y pregunta).
- [x] Verbos: catálogo alfabético completo con todas las formas y su pronunciación.
- [x] Situaciones: página nueva con 7 contextos (escuela, trabajo, restaurante, hospital, negocios, tienda y banco). Cada una trae verbos clave (que llevan al verbo en su sección), frases con pronunciación y audio, vocabulario, un diálogo corto y un consejo (`js/data/contextos.js`).
- [x] Validador revisado: todos los verbos tienen imagen, 4 pronunciaciones y tipo; los verbos de las situaciones existen en el catálogo.
- [x] Probado en navegador: 188 verbos, orden alfabético, búsqueda y filtro, 11 tiempos, salto desde situaciones, 7 contextos, sin errores de JavaScript. Lecciones 201 a 300 y 901 a 1000: 400 de 400 ejercicios correctos en cada lote.
- [ ] Limitación conocida: el catálogo cubre 188 verbos frecuentes, no todos los verbos del inglés.
- [ ] Limitación conocida: la imagen es un emoji con una escena escrita, no una fotografía. Las fotos requieren imágenes con licencia.
- [ ] Limitación conocida: las traducciones, frases y diálogos no han sido revisados por una persona nativa.

---

## 3d. Versión 4: más verbos, 100+ frases por situación y Gramática (2026-12-13)

- [x] Verbos: 557 en total. Se agregaron 77 irregulares (`js/data/verbos-irr-nuevos.js`) y 292 regulares frecuentes (`js/data/verbos-reg-nuevos.js`).
- [x] Verbos: `js/data/verbos-generador.js` construye las formas (-s, -ed, -ing con sus reglas de ortografía) y su pronunciación para hispanohablantes. Si un verbo ya existía, se omite (ninguno se repitió).
- [x] Verbos: los verbos nuevos no tienen párrafo "Cuándo usarlo" cuando no hay texto; sí tienen emoji, escena, formas, pronunciación y traducción.
- [x] Situaciones: cada una tiene 102 o 103 frases (`js/data/frases-situaciones-1.js`, `-2.js`, `-3.js`), con buscador en inglés o español y contador de frases.
- [x] Gramática: página nueva con 51 reglas (15 básicas, 17 intermedias, 19 avanzadas). Cada regla tiene qué es, fórmula, "¿Por qué funciona así?", tres ejemplos con traducción y pronunciación, botón para escucharlos y un mini-quiz que marca si la respuesta es correcta (`js/data/reglas.js`).
- [x] Gramática: buscador y filtro por nivel.
- [x] Validador: exige al menos 300 verbos, al menos 100 frases por situación y la forma correcta de cada regla.
- [x] Probado en navegador: sin errores de JavaScript; la página de gramática muestra las 51 reglas y el quiz responde bien; lecciones 201 a 300 y 901 a 1000 siguen en 400 de 400 ejercicios correctos.

**Limitaciones que hay que decir claro**

- "Todos los verbos sin excepciones" no se puede cumplir al 100%: el inglés tiene miles de verbos. Esta versión cubre los irregulares comunes y 400 regulares frecuentes. Pendiente: ampliar por lotes.
- La pronunciación de los verbos regulares nuevos se genera por regla (-s como "-s", "-z" o "-iz"; -ed como "-t", "-d" o "-id"). Conviene revisarla con audio o con un hablante nativo.
- Las traducciones de frases, reglas y verbos nuevos no las ha revisado un hablante nativo.
- Los verbos nuevos tienen ejemplo solo en inglés; el uso en español aparece solo en los verbos de las versiones anteriores.
- La imagen de cada verbo es un emoji con una escena en español, no una fotografía.

## 3e. Versión 5: diccionario de palabras frecuentes (2026-12-13)

- [x] Diccionario nuevo con 1,356 palabras frecuentes (`js/data/diccionario-1.js` a `-4.js`): inglés, español y pronunciación para mexicanos.
- [x] Buscador en inglés o español, filtro por letra y botón de audio en cada palabra.
- [x] Validador: al menos 1,000 palabras, tres campos por palabra y sin palabras repetidas.
- [x] Probado en navegador: sin errores de JavaScript; búsqueda y filtro por letra funcionan.

**Limitación clara:** un diccionario completo del inglés tiene decenas de miles de palabras. Esta versión cubre las palabras más frecuentes. Pendiente: ampliar por lotes de 500 a 1,000 palabras, y revisar las pronunciaciones con audio o con un hablante nativo.

## 3f. Versión 6: diccionario ampliado a 3,360 palabras (2026-12-13)

- [x] Se escribieron a mano 2,004 palabras nuevas, con traducción al español y pronunciación para mexicanos (`js/data/diccionario-5.js` a `-11.js`), sumadas a las 1,356 anteriores.
- [x] Se quitaron frases de varias palabras, palabras repetidas y pronunciaciones con caracteres fuera del español; se corrigieron a mano unas 8 entradas con errores que revisé.
- [x] Validador: sin palabras repetidas y tres campos por entrada.
- [x] Página del diccionario: muestra 400 resultados por búsqueda para que siga siendo rápida.
- [x] Probado en navegador: sin errores de JavaScript; búsqueda y filtro por letra funcionan.

**Limitaciones:**

- Las traducciones y pronunciaciones las escribí yo, sin revisión de un hablante nativo. Conviene revisar una muestra con audio. Algunos lotes (sobre todo 7 y 8) tienen palabras poco frecuentes.
- Un diccionario completo del inglés tiene decenas de miles de palabras. Con datos de licencia permisiva no encontré fuente con traducciones; para llegar a 90,000 faltan lotes manuales o un archivo con licencia adecuada.

## 3g. Versión 9: aprender mejor (2026-12-13)

- [x] **Ejercicios nuevos** en la sección Entrenar: escuchar y escribir (dictado), ordenar la frase, emparejar, escuchar y elegir el significado.
- [x] **Práctica de habla:** botón Hablar con reconocimiento de voz del navegador, con porcentaje de palabras dichas correctamente. Si el navegador no lo soporta, la app lo dice y deja escuchar y repetir.
- [x] **Repaso de errores:** cada respuesta mal contestada en una lección, en un examen o al ver la respuesta se guarda y aparece en Entrenar > Repaso de errores hasta que se contesta bien.
- [x] **Errores comunes de hispanohablantes:** 42 trampas en 8 tipos, con explicación en español, pronunciación y modo prueba.
- [x] **Diálogos:** 14 conversaciones (dos por situación) con audio por línea, reproducción completa, traducción opcional y preguntas de comprensión.
- [x] **Gramática y lecciones enlazadas:** cada regla dice en qué niveles se practica y cada lección muestra la gramática de su nivel. 51 reglas revisadas a mano; unas 8 aún no tienen lección dedicada.
- [x] **Prueba de ubicación:** 20 preguntas (dos por bloque) que recomiendan en qué nivel empezar. Es una orientación.
- [x] **Exámenes por bloque:** 10 preguntas por bloque de 100 niveles; se aprueba con 8 bien.
- [x] **Motivación:** racha de días de estudio y meta diaria de 10 aciertos, visibles en Inicio y en Mi progreso.
- [x] **Voz:** velocidad lenta, normal o rápida (guardada en el navegador) y prueba de voz. Se elige una voz en inglés de Estados Unidos cuando el dispositivo tiene varias.
- [x] **Progreso entre equipos:** exportar a un archivo JSON e importarlo en otro equipo. No hay sincronización automática.
- [x] Validador revisa errores comunes y diálogos (formato, contexto existente, pronunciación sin símbolos fuera del español).
- [x] Probado en navegador: menú, fallo que se guarda en repaso, cada modo de Entrenar, diálogos, errores comunes, prueba de ubicación, examen, exportar e importar, enlaces entre gramática y lecciones. Sin errores JS. Regresión de lecciones 201 a 300 y 901 a 1000: 400 de 400 en cada bloque.

**Limitaciones claras:**

- **Audios con voz nativa: no hecho.** La app sigue usando la voz del dispositivo, que varía mucho entre celulares. Para voces nativas hace falta grabar las frases (o contratar a un hablante nativo). Se puede preparar la lista de frases para grabar.
- **Reconocimiento de voz:** depende del navegador y del permiso del micrófono. Firefox y Safari pueden no soportarlo; la app lo indica.
- **Ubicación y exámenes** usan las preguntas de las lecciones (escribir la respuesta). Son de orientación y no reemplazan una prueba oficial.
- **Progreso entre equipos:** es una copia manual. Para sincronizar solo, haría falta una cuenta o un servicio de datos.
- **Errores comunes y diálogos:** redactados por Claude, sin revisión de hablante nativo.

## 3h. Conversaciones por situación y nivel (2026-12-13)

- [x] **Formato y validación:** `js/data/conversaciones-1.js` (`CONVERSACIONES`). Cada conversación tiene situación, nivel (básico, intermedio, avanzado) y largo (corta, media, larga). El validador revisa ids, niveles, líneas y pronunciación.
- [x] **Lote 1:** 24 conversaciones, 8 situaciones × 3 niveles: pedir una dirección, reservar una cita (dentista), conquistar (con respeto), redactar un correo, pedir trabajo, entrevista de trabajo, pedir comida y comprar ropa.
- [x] **Diálogos:** las conversaciones aparecen en la sección Diálogos junto con las 14 anteriores (38 en total). Las que no tienen preguntas muestran un aviso y el botón de escuchar.
- [x] Validado y probado en navegador (sin errores JS).
- [x] **Meta de 5000 (generados):** `js/data/dialogos-generados.js` (`GEN_CONVERSACIONES`) produce 5,040 diálogos: 8 situaciones × 3 niveles × 210. Cada uno tiene 6 turnos, con dos formas equivalentes por turno y un elemento que cambia (por ejemplo, la tienda o la hora). Llevan `generada: true` y su número de nivel (0 a 1000). Son combinaciones de plantilla y no han sido revisadas por un hablante nativo.
- [x] **Clasificación por nivel:** en Diálogos hay filtros por situación y por nivel (rangos de 100, del 0 al 1000), y solo escritas a mano. Botones Anterior, Siguiente y Al azar, con contador. Total: 5,078 diálogos (5,040 generados, 24 escritos a mano y 14 originales).
- [x] Validado (`tools/validar-datos.js` revisa cantidad, ids repetidos, niveles 0 a 1000, marcadores {X} sin reemplazar y pronunciación) y probado en navegador (sin errores JS).
- [ ] **Preguntas de comprensión** en las conversaciones escritas a mano nuevas (hoy solo algunas las tienen) y en los generados (hoy ninguno tiene).
- [ ] **Revisión por hablante nativo** de todos los generados y de las 24 escritas a mano.
- [ ] **Decisión de Kevin:** si conviene reemplazar algunos generados por diálogos escritos a mano (la plantilla repite estructuras aunque cambie el vocabulario).

## 3i. Transformaciones: afirmativa, negativa, pregunta, contracciones y pronombres (2026-12-16)

- [x] **Sección Transformaciones** (`js/transformaciones.js`, página `#transformaciones`, enlace en el menú). Tres pestañas: Conjugador completo, Pronombres y posesivos, y Práctica.
- [x] **Conjugador completo:** para cualquier verbo (557), los 16 tiempos (se agregaron futuro perfecto, perfecto continuo, pasado perfecto continuo, condicional perfecto y condicional continuo) y los 7 sujetos. Por cada forma: afirmativa, contracción, negativa, pregunta, respuesta corta (sí y no) y pronunciación con ▶. Incluye una tabla con todos los tiempos para el sujeto elegido.
- [x] **Voz pasiva:** para los tiempos que la admiten, con «it» como sujeto (it is written, it has been done...). Se omite con be y se indica cuando el tiempo no tiene voz pasiva en uso común.
- [x] **Pronombres y posesivos:** tabla de sujeto, objeto, posesivo adjetivo, posesivo pronombre y reflexivo, con pronunciación, y un quiz que pide la forma correcta de una persona.
- [x] **Práctica:** seis tipos de transformación (afirmativa a negativa, a pregunta, negativa a afirmativa, forma completa a contracción, y respuestas cortas sí y no). Acepta la forma con contracción y la completa. Lleva marcador de aciertos y suma al progreso de actividad.
- [x] **Validación:** se generaron las 62,349 formas de todos los verbos, tiempos y sujetos; ninguna está vacía, ninguna tiene «undefined» y toda la pronunciación es ASCII o Latín-1. Probado en navegador sin errores JS.
- [ ] **Límites:** con be no hay continuo perfecto ni futuro continuo (be being no se usa); la pasiva no aplica a verbos sin objeto (go, arrive); la pronunciación de las formas con contracción es del estilo del sitio y conviene revisarla con un hablante nativo.
- [x] **Contracciones completas (2026-12-16):** pestaña Contracciones con 84 formas en 7 categorías: pronombre + am/is/are (I'm, you're, he's, that's, let's...), will (I'll), have y has (I've, he's, could've), would y had (I'd), negativas (don't, doesn't, won't, can't, shan't, oughtn't), otras (what's, there's, o'clock, ma'am) e informales (ain't, gonna, wanna, gotta, y'all, there're). Cada una con pronunciación, explicación por categoría y práctica en dos sentidos (escribir la contracción o la forma completa). El conjugador usa la misma lista.
- [ ] **Pendiente:** estilo indirecto (reported speech) y audio de cada forma con voz nativa (hoy usa la voz del navegador).

## 3j. Pronunciación estadounidense, color de acento y sonidos parecidos (2026-12-16)

- [x] **Modelo de inglés estadounidense (General American):** el más usado y enseñado en el mundo. Se conserva el sistema legible del sitio (letras con acentos, sin AFI, th = Z, h = J).
- [x] **Motor de pronunciación** (`tools/pron-americano.js`): mapa de palabras de contenido (correcciones americanas) y de función/auxiliares (que se reducen en la frase), más la regla de *flap-T* (la "t" entre vocales o tras vocal/r se vuelve golpe suave: water = UÁ-rer, city = SÍ-ri, thirty = ZÉR-ri). También abre la "o" (/ɑ/): hot = JÁT, job = YÁB.
- [x] **Aplicado a todo el contenido** (`tools/aplicar-pron.js`): 2,015 cadenas mejoradas en vocabulario, verbos, diccionario, frases, diálogos y plantillas generadas. Cada reemplazo se ancla al inglés de su registro para no confundir homógrafos (no/gnaw, dog/dag). Corrige también el defecto de las frases que estaban TODAS EN MAYÚSCULAS: ahora solo la sílaba tónica va en mayúscula y las palabras de función se relajan (ritmo nativo).
- [x] **Color del acento en todo el sitio:** un observador colorea cada pronunciación (clase `mx` y afines). Sílaba en mayúscula = fuerte (dorado); en minúscula = suave (gris). Leyenda en Pronunciación y nota en la lección 13.
- [x] **Guía actualizada:** la lección 13 y la tabla de Pronunciación enseñan los rasgos americanos (flap-T, "o" abierta, R rótica final, reducción y ritmo).
- [x] **Sección Sonidos parecidos** (`js/data/pares-minimos.js`, `js/sonidos.js`, página `#sonidos`, enlace en el menú): 11 contrastes y 55 pares mínimos (ship/sheep, very/berry, think/sink, light/right, bus/buzz...) con explicación, truco, pronunciación coloreada y audio, más un **entrenador de oído** (escucha y elige cuál oíste).
- [x] **Validado y probado:** `validar-datos.js` sin errores (toda la pronunciación ASCII/Latín-1); probado en navegador (color en lecciones, vocabulario, diccionario, diálogos, tabla y la sección nueva; sin errores JS).
- [ ] **Límites:** algunas palabras poco frecuentes conservan su forma anterior (p. ej. restos no róticos como "artist"); el audio sigue usando la voz del navegador; conviene una revisión final con hablante nativo.

## 4. Decisiones pendientes (las decide Kevin)

- [ ] **Licencia:** preparada: MIT para el código (`LICENSE`) y CC BY-NC-SA 4.0 para el contenido (`LICENSE-CONTENIDO.md`). Falta que Kevin confirme la elección y que se suban esos dos archivos.
- [ ] **Nombre final** de la plataforma (hoy: "Ruta Inglés").
- [x] **Repositorio público** en GitHub (decidido por Kevin, 2026-12-13). Sitio publicado: https://t4l3nt0s0-byte.github.io/un-mexicano-aprendiendo-ingles/ (título "Ruta Inglés: de cero a 1000").
- [ ] **Verificar la versión publicada:** la revisión automática del enlace mostró un plan de 4 semanas con lecciones 1 a 14, lo que parece una versión anterior. Confirmar que se subió el `index.html` de la versión 10.
- [x] **Licencia:** Kevin confirmó MIT para el código (`LICENSE`) y CC BY-NC-SA 4.0 para el contenido (`LICENSE-CONTENIDO.md`) (2026-12-13).
- [ ] **Subir `LICENSE` y `LICENSE-CONTENIDO.md`** al repositorio público de GitHub (Kevin lo hace con Add file → Upload files).
- [ ] **Audio:** ¿se quedan las voces del navegador o se graban audios con voz nativa?
- [ ] **Progreso entre dispositivos:** ¿se queda en el navegador o se agregan cuentas? (Requiere servicio aparte.)
- [ ] **Republicar** el enlace de claude.ai con la versión nueva (hoy sigue con 14 lecciones).
- [ ] **Grabación con voz nativa:** la lista está lista en `grabacion/frases-para-grabar.csv` (839 filas: situaciones, diálogos y errores comunes, con pronunciación para mexicanos). Falta grabarla o contratar a un hablante nativo.
- [ ] **Diccionario a 90,000:** hoy 3,650. Las palabras comunes ya están casi todas: de 770 candidatas del último lote, 616 ya existían. Llegar a 90,000 requiere palabras menos frecuentes escritas a mano o un archivo con licencia que Kevin apruebe.
- [ ] **8 reglas de gramática sin lección dedicada** (índices 3, 4, 10, 28, 34, 35, 36 y 48).

---

## 5. Próximo paso

- **Estado:** las 1000 lecciones están escritas, validadas y probadas. Falta la revisión manual de Kevin y subir los archivos a GitHub (sección 2).
- **Dónde se escriben las lecciones:** en archivos nuevos dentro de `js/data/` (por ejemplo `lecciones-901-925.js`, `lecciones-926-950.js`, etc.). El generador los detecta solo. Un bloque de 100 se parte en 4 archivos de 25 para que cada uno sea fácil de revisar.
- **Después de escribirlas:**
  1. `node tools/validar-datos.js` (debe decir "Datos válidos").
  2. `node tools/construir.js` (regenera `index.html` de un solo archivo).
  3. Marcar `[x]` en la sección 3 y anotar el cambio en la sección 6.
  4. Subir a GitHub `index.html` y `PLAN.md` (y `README.md`, `LICENSE` y `LICENSE-CONTENIDO.md` si cambiaron).

---

## 6. Registro de cambios

| Fecha | Cambio |
|---|---|
| 2026-12-16 | Pronunciación a inglés estadounidense en todo el sitio: motor `tools/pron-americano.js` (flap-T, "o" abierta, reducción de palabras de función) aplicado con `tools/aplicar-pron.js` (2,015 cadenas, anclado al inglés de cada registro); se corrigió el defecto de frases en MAYÚSCULAS para marcar solo la sílaba tónica. Color del acento en todas las pronunciaciones (tónica en dorado, átona en gris). Guía (lección 13 y tabla) actualizada. Nueva sección Sonidos parecidos con 11 contrastes, 55 pares mínimos y entrenador de oído (`js/data/pares-minimos.js`, `js/sonidos.js`). Validado y probado en navegador sin errores JS. |
| 2026-12-12 | Versión inicial: lecciones 1 a 14. Se separaron CSS, datos y lógica. |
| 2026-12-12 | Lecciones 15 a 30, 10 verbos nuevos, 3 canciones nuevas, validador, README y este plan. |
| 2026-12-12 | Se creó el `index.html` de un solo archivo (`tools/construir.js`). Solo se sube `index.html` y `PLAN.md`. |
| 2026-12-12 | Lote 41 a 50 (profesiones, trabajo, horarios, salario, oficina, repaso). Total: 50 lecciones. |
| 2026-12-12 | Lote 31 a 40 (casa, muebles, preposiciones, tareas del hogar, rentar casa, servicios, repaso). Total: 40 lecciones. |
| 2026-12-13 | Lote 51 a 60 (comidas, alimentos, frutas, restaurante, bebidas, cocina, utensilios, sabores, compras, repaso). Total: 60 lecciones. |
| 2026-12-13 | Se prepararon `LICENSE` (MIT) y `LICENSE-CONTENIDO.md` (CC BY-NC-SA 4.0). README actualizado con la licencia. |
| 2026-12-13 | Lotes 61 a 100 (transporte, ciudad, hora, fechas, meses, calendario, verbos de la vida diaria, repasos y examen del Bloque 1). Total: 100 lecciones, 401 ejercicios. Bloque 1 terminado. |
| 2026-12-13 | Bloque 2 completo (lecciones 101 a 200): presente simple y continuo, agenda, adverbios, fechas, cantidades, preposiciones, movimiento, deportes e invitaciones, y examen del bloque. Total: 200 lecciones, 801 ejercicios. |
| 2026-12-13 | Bloque 3 completo (lecciones 201 a 300): pasado regular e irregular, pasado continuo, presente perfecto, futuro con will, condicional tipo 1, going to, used to, historias y examen del bloque. Total: 300 lecciones, 1201 ejercicios. |
| 2026-12-13 | Bloque 4 completo (lecciones 301 a 400): small talk, opiniones, compras, restaurante, teléfono, citas médicas, servicios, favores, disculpas y consejos, con exámenes prácticos y examen del bloque. Total: 400 lecciones, 1601 ejercicios. |
| 2026-12-13 | Bloque 5 completo (lecciones 401 a 500): condicionales tipo 2 y 3, relativos, voz pasiva, estilo indirecto, phrasal verbs, conectores y gerundio o infinitivo, con repasos y examen del bloque. Total: 500 lecciones, 2001 ejercicios. |
| 2026-12-13 | Bloque 6 completo (lecciones 501 a 600): vocabulario de oficina, entrevista, currículum, correos formales, reuniones, negociación, horarios, quejas, números y gráficas, con repasos y examen del bloque. Total: 600 lecciones, 2401 ejercicios. Validado y probado en navegador (400 ejercicios correctos, 0 fallos). |
| 2026-12-13 | Versión 2: conjugador en 11 tiempos con afirmativa, negativa y pregunta; subtítulos y pronunciación en cada línea de canción; 6 canciones nuevas; sección Práctica con 4 juegos; textos corregidos. Total: 16 canciones, 4001 ejercicios sin cambios. Validado y probado en navegador (400 ejercicios correctos en el bloque 901 a 1000, juegos sin errores). |
| 2026-12-13 | Versión 3: 188 verbos en orden alfabético con imagen (emoji y escena), regular o irregular, las 4 formas con pronunciación y traducción, buscador y filtro, tabla de los 11 tiempos por sujeto; nueva sección Situaciones con 7 contextos (escuela, trabajo, restaurante, hospital, negocios, tienda y banco). Validado y probado en navegador (sin errores JS; 400 de 400 ejercicios correctos en los bloques 201 a 300 y 901 a 1000). |
| 2026-12-13 | Nueva sección Juegos (`js/juegos.js`): memorama de verbos (557, con modos imagen ↔ inglés, inglés ↔ español y forma base ↔ pasado) y memorama de vocabulario (imagen ↔ inglés e inglés ↔ español), con 6, 8, 12 o 16 parejas, sonido, pistas (3 por tablero), racha, tiempo, estrellas, mejores marcas y palabras vistas por tipo. Se guarda en `ruta.juegos` (incluido en exportar e importar). Probado en navegador: parejas, fallos, pistas, cambio de juego y filtros, sin errores JS. |
| 2026-12-13 | Las seis tarjetas de la portada ahora son enlaces: Situaciones, Entrenar, Vocabulario, Canciones, Gramática y Ruta 1000 (por nivel). Probado en navegador: cada una abre su sección, sin errores JS. |
| 2026-12-13 | Plan de estudio de 44 semanas (25 lecciones por semana, unas 9 horas) en `PLAN-DE-ESTUDIO.md`, con calendario semana por semana, rutina diaria y estrategia. La tarjeta de Inicio que decía "Plan de 4 semanas" (lecciones 1 a 14) se reemplazó por el plan nuevo. |
| 2026-12-13 | Conversaciones por situación y nivel: 24 nuevas (8 situaciones × 3 niveles, cortas, medias y largas) integradas en Diálogos (38 en total). Validado y probado en navegador (sin errores JS). Meta de 5000 pendiente. |
| 2026-12-16 | Transformaciones: conjugador de 16 tiempos × 7 sujetos con afirmativa, contracción, negativa, pregunta, respuesta corta y voz pasiva; tabla de pronombres y posesivos; práctica con corrección. Nuevo archivo `js/transformaciones.js`. Validado (62,349 formas sin errores) y probado en navegador. |
| 2026-12-14 | Diálogos generados: 5,040 nuevos en `js/data/dialogos-generados.js` (8 situaciones × 3 niveles, numerados de 0 a 1000) con filtros por situación y nivel, navegación y selección al azar. Total 5,078 diálogos. Validado y probado en navegador (sin errores JS). Pendiente revisión por hablante nativo. |
| 2026-12-13 | Versión 10: diccionario de 3,650 palabras (154 nuevas en el lote 14: adjetivos, sustantivos abstractos y verbos de uso general; 616 candidatas ya estaban). Corrección de pronunciación: la letra «Ö» se cambió por «É» (o «Ó» en JÓLD y SHÓRT) en 36 lugares, porque el curso no usa ese símbolo. Se generó la lista de frases para grabar. Validado (datos válidos). |
| 2026-12-13 | Versión 9: nuevas secciones Entrenar (escucha, orden, emparejar, escucha y elige, habla y repaso de errores), Diálogos (14), Errores comunes (42 con modo prueba) y Mi progreso (racha, meta diaria, prueba de ubicación, examen por bloque con 8 de 10 para aprobar, velocidad de voz, exportar e importar). Gramática y lecciones se enlazan. Validado y probado en navegador (sin errores JS; 400 de 400 en los bloques 201 a 300 y 901 a 1000). |
| 2026-12-13 | Versión 8: lote final de oficina, escuela, cuerpo, ropa, clima, números, comida y computadoras: 72 palabras nuevas (el resto ya estaba en el diccionario). Diccionario de 3,496 palabras. Validado y probado en navegador (sin errores JS). |
| 2026-12-13 | Versión 7: último lote de palabras cotidianas de situaciones: 64 palabras nuevas (la mayoría ya estaba en el diccionario). Diccionario de 3,424 palabras. Validado y probado en navegador. |
| 2026-12-13 | Versión 6: 2,004 palabras nuevas escritas a mano (diccionario de 3,360). Validado y probado en navegador (sin errores JS). |
| 2026-12-13 | Versión 5: diccionario de 1,356 palabras frecuentes A a Z con buscador, filtro por letra y audio. Validado y probado en navegador (sin errores JS). |
| 2026-12-13 | Versión 4: 557 verbos (157 irregulares y 400 regulares frecuentes, generados con reglas de formas y pronunciación); 102 o 103 frases por cada una de las 7 situaciones con buscador; nueva sección Gramática con 51 reglas, explicación del porqué, ejemplos con pronunciación y mini-quiz. Validado y probado en navegador (sin errores JS; 400 de 400 ejercicios en los bloques 201 a 300 y 901 a 1000). |
| 2026-12-13 | Bloque 10 completo (lecciones 901 a 1000, Maestría C2): escritura académica, ensayo argumentativo, presentaciones avanzadas, pronunciación fina, variantes EE. UU. y Reino Unido, lectura literaria, traducción y mediación, escritura creativa, entrevistas profesionales y examen final. Total: 1000 lecciones, 4001 ejercicios. Validado y probado en navegador (400 ejercicios correctos, 0 fallos). Curso completo. |
| 2026-12-13 | Bloque 9 completo (lecciones 801 a 900): idioms, phrasal verbs avanzados, registro formal e informal, collocations, modales perfectos, inversión y énfasis, subjuntivo, estructuras formales, lectura de artículos y examen del bloque. Total: 900 lecciones, 3601 ejercicios. Validado y probado en navegador (400 ejercicios correctos, 0 fallos). |
| 2026-12-13 | Bloque 8 completo (lecciones 701 a 800): acuerdo y desacuerdo, argumentos, hipótesis, presentaciones, anécdotas, gráficas y datos, resúmenes, debate, noticias y examen del bloque. Total: 800 lecciones, 3201 ejercicios. Validado y probado en navegador (400 ejercicios correctos, 0 fallos). |
| 2026-12-13 | Bloque 7 completo (lecciones 601 a 700): aeropuerto, migración, hotel, renta de auto, banco, trámites, emergencias, restaurante, lugares turísticos, problemas en viaje, y examen del bloque. Total: 700 lecciones, 2801 ejercicios. Validado y probado en navegador (400 ejercicios correctos, 0 fallos). |
