# Ruta Inglés · de cero a 1000

Plataforma web interactiva, sin servidor ni instalación, para que adultos de México
aprendan inglés desde cero. Funciona abriendo `index.html` en el navegador y se puede
publicar gratis con GitHub Pages.

## Qué incluye

- **Ruta de 1000 niveles** en 10 bloques de 100, con equivalencias aproximadas al MCER (A0 a C2).
- **Lecciones** con explicación en español, vocabulario, ejercicios y canción.
- **Vocabulario** con pronunciación escrita en sílabas del español y frases de ejemplo.
- **Verbos:** 557 verbos en orden alfabético (157 irregulares y 400 regulares frecuentes), cada uno con imagen (emoji y escena), marca de regular o irregular, sus cuatro formas con pronunciación y su traducción. Buscador y filtro, conjugador en 11 tiempos con forma afirmativa, negativa y pregunta para cada sujeto, y explicaciones de cuándo usar cada tiempo.
- **Situaciones:** inglés para la escuela, el trabajo, el restaurante, el hospital, los negocios, la tienda y el banco, con más de 100 frases por lugar (con buscador), vocabulario, un diálogo corto con audio y los verbos clave de cada lugar.
- **Diccionario:** 3,650 palabras frecuentes de la A a la Z, con buscador, filtro por letra, traducción, pronunciación para mexicanos y audio.
- **Gramática:** 51 reglas de básico a avanzado. Cada una explica qué es, su fórmula y por qué funciona así, con ejemplos con traducción y pronunciación, y un mini-quiz que corrige al instante. Filtro por nivel y buscador.
- **Entrenar:** escuchar y escribir, ordenar la frase, emparejar, escuchar y elegir, hablar (con reconocimiento de voz del navegador) y repaso de los ejercicios que fallaste.
- **Diálogos:** 5,078 conversaciones por situación (pedir direcciones, citas, correos, entrevistas, comida, ropa) y por nivel del 0 al 1000, con audio por línea y traducción opcional. Las 38 escritas a mano traen preguntas; los generados son para escuchar y repetir.
- **Transformaciones:** cualquier verbo en 16 tiempos y para cada sujeto: afirmativa, contracción, negativa, pregunta, respuesta corta y voz pasiva, con pronunciación. Incluye pronombres y posesivos, y una práctica que corrige al instante. La pestaña Contracciones reúne 84 formas (you're, I'm, doesn't, won't, let's, gonna...) con su pronunciación y práctica.
- **Errores comunes de hispanohablantes:** 42 trampas del inglés (falsos amigos, orden, artículos, preposiciones, verbos, plurales y pronunciación), con modo prueba.
- **Mi progreso:** racha de días, meta diaria, prueba de ubicación, examen por bloque de 100 niveles, velocidad de voz, y exportar o importar tu progreso entre equipos.
- **Pronunciación para mexicanos:** en inglés estadounidense (el más usado en el mundo). Sonidos difíciles (TH, V, vocales cortas y largas, R con rotación, schwa), la "t" suave entre vocales (flap: *water* = "uárer"), la "o" abierta (*hot* = "jat") y el ritmo de acentos. Toda la pronunciación del sitio va **coloreada**: la sílaba tónica en color fuerte (mayúscula) y las átonas en gris (minúscula), para ver de un vistazo qué suena más fuerte y qué más bajito.
- **Sonidos parecidos:** 11 contrastes y 55 pares mínimos que confunden a quien viene del español (*ship/sheep*, *very/berry*, *think/sink*, *light/right*, *bus/buzz*...), cada uno con su explicación, un truco, pronunciación coloreada y audio. Incluye un **entrenador de oído**: escuchas una palabra y eliges cuál de las dos oíste.
- **Estrategias de expertos:** técnicas de adquisición de idiomas y memoria, con cómo aplicarlas aquí.
- **Canciones:** 16 canciones, con subtítulos en español y pronunciación debajo de cada línea. Originales escritas para la ruta y algunas de dominio público.
- **Práctica interactiva:** cuatro juegos cortos (ordenar oraciones, tiempos verbales por sujeto, emparejar palabras y completar canciones de oído).
- **Ejercicios** que se escriben con el teclado, con comprobación, respuesta mostrada y modo prueba.
- **Tarjetas de repaso** con cinco cajas (repetición espaciada tipo Leitner).

## Plan y avance

Todo lo hecho y lo pendiente está en [`PLAN.md`](PLAN.md): checklist por bloque, pasos para subir a GitHub y decisiones pendientes.

## Estado del contenido

| Niveles | Estado |
|---|---|
| 1 a 1000 | Lección completa: explicación, vocabulario, ejercicios y canción cuando aplica |

El progreso (lecciones completadas, ejercicios, cajas de tarjetas) se guarda en el
`localStorage` del navegador. No hay cuentas ni sincronización entre dispositivos.

## Estructura

```
index.html               Página lista para usar (un solo archivo: CSS, datos y JavaScript incluidos)
src/index.html           Plantilla de la página (fuente)
css/styles.css           Estilos (fuente)
js/app.js                Lógica, router y coloreado del acento (fuente)
js/sonidos.js            Sección de sonidos parecidos / entrenador de oído (fuente)
js/data/*.js             Contenido por lotes de lecciones (fuente)
js/data/pares-minimos.js Catálogo de pares mínimos (fuente)
tools/pron-americano.js  Motor de pronunciación estadounidense (mapas + flap-T)
tools/aplicar-pron.js    Aplica el motor a todos los datos (anclado al inglés)
tools/validar-datos.js   Revisa que el contenido tenga el formato correcto
tools/construir.js       Genera index.html de un solo archivo a partir de las fuentes
PLAN.md                  Checklist de avance y pasos para subir
LICENSE                 Licencia MIT del código
LICENSE-CONTENIDO.md    Licencia CC BY-NC-SA 4.0 del contenido didáctico
```

Para publicar, basta con subir `index.html`. Después de cambiar el contenido, ejecuta `node tools/construir.js`.

## Ver en local

Basta con abrir `index.html` en el navegador. Si prefieres un servidor local:

```bash
python3 -m http.server 8000
# luego abre http://localhost:8000
```

## Publicar en GitHub Pages

1. Sube el repositorio a GitHub.
2. Ve a **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
4. Tu sitio quedará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

El archivo `.nojekyll` evita que GitHub procese el sitio con Jekyll.

## Agregar una lección

Crea un archivo nuevo en `js/data/` con el nombre del lote (por ejemplo `lecciones-61-70.js`); el
generador lo detecta solo. Dentro escribe bloques `LESSONS.push({...})`:

```js
LESSONS.push({
  n: 31,                      // número de nivel (debe ser único)
  title: "Título de la lección",
  goal: "Qué será capaz de hacer la persona al terminar.",
  explain: `<p>Explicación en HTML. Usa <b>negritas</b> para lo importante.</p>`,
  vocab: [
    // [emoji, inglés, español, pronunciación MX, frase de ejemplo]
    ["📚", "Book", "Libro", "BUK", "This is my book."]
  ],
  ex: [
    // ["fill", "texto con ___ (pista en español)", "respuesta|alternativa", "pista"]
    // ["tr", "frase en español", "english answer|otra forma", "pista"]
  ],
  song: null                  // o el id de una canción en SONGS
});
```

Después de cada cambio, valida el contenido:

```bash
node tools/validar-datos.js
```

## Reglas de contenido

- Las canciones deben ser **originales** o de **dominio público**. No copies letras con derechos vigentes.
- Las pronunciaciones se escriben con sílabas que un hispanohablante pueda leer. La
  mayúscula marca la sílaba con golpe fuerte.
- Las explicaciones de salud son generales y no sustituyen a un médico.

## Licencia

El proyecto usa dos licencias, una para cada tipo de contenido:

- **Código** (HTML, CSS, JavaScript de `js/app.js`, `src/`, `tools/`): [MIT](LICENSE). Permite usar, copiar, modificar y vender el código, siempre que se conserve el aviso de licencia.
- **Contenido didáctico** (lecciones, explicaciones, vocabulario, ejercicios y canciones de `js/data/`): [CC BY-NC-SA 4.0](LICENSE-CONTENIDO.md). Permite compartir y adaptar el contenido con crédito al autor, sin uso comercial, y obliga a compartir las adaptaciones con la misma licencia.
