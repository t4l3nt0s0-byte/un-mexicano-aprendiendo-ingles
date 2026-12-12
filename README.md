# Ruta Inglés · de cero a 1000

Plataforma web interactiva, sin servidor ni instalación, para que adultos de México
aprendan inglés desde cero. Funciona abriendo `index.html` en el navegador y se puede
publicar gratis con GitHub Pages.

## Qué incluye

- **Ruta de 1000 niveles** en 10 bloques de 100, con equivalencias aproximadas al MCER (A0 a C2).
- **Lecciones** con explicación en español, vocabulario, ejercicios y canción.
- **Vocabulario** con pronunciación escrita en sílabas del español y frases de ejemplo.
- **Verbos:** conjugador de 30 verbos en cinco tiempos, y explicaciones de cuándo usar cada tiempo.
- **Pronunciación para mexicanos:** sonidos difíciles (TH, V, vocales cortas y largas, R, schwa), pares mínimos y acento.
- **Estrategias de expertos:** técnicas de adquisición de idiomas y memoria, con cómo aplicarlas aquí.
- **Canciones:** originales escritas para la ruta, más dos de dominio público.
- **Ejercicios** que se escriben con el teclado, con comprobación, respuesta mostrada y modo prueba.
- **Tarjetas de repaso** con cinco cajas (repetición espaciada tipo Leitner).

## Plan y avance

Todo lo hecho y lo pendiente está en [`PLAN.md`](PLAN.md): checklist por bloque, pasos para subir a GitHub y decisiones pendientes.

## Estado del contenido

| Niveles | Estado |
|---|---|
| 1 a 30 | Lección completa: explicación, vocabulario, ejercicios y canción cuando aplica |
| 31 a 1000 | Estructura y bloque listos; falta el contenido de cada lección |

El progreso (lecciones completadas, ejercicios, cajas de tarjetas) se guarda en el
`localStorage` del navegador. No hay cuentas ni sincronización entre dispositivos.

## Estructura

```
index.html               Página principal (estructura y pestañas)
css/styles.css           Estilos
js/app.js                Lógica: router, ruta, ejercicios, vocabulario, verbos, tarjetas
js/data/base.js          Bloques, lecciones 1-14, canciones, verbos, pronunciación, estrategias
js/data/lecciones-15-30.js   Lecciones 15 a 30
js/data/verbos-extra.js      Verbos adicionales
js/data/canciones-extra.js   Canciones de las lecciones 25, 28 y 29
tools/validar-datos.js   Revisa que el contenido tenga el formato correcto
```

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

Agrega un bloque `LESSONS.push({...})` en `js/data/lecciones-15-30.js` (o en un archivo nuevo
como `js/data/lecciones-31-45.js`, que debes incluir en `index.html` antes de `js/app.js`):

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

Pendiente de definir por el autor. Antes de hacer el repositorio público, elige una licencia
(por ejemplo MIT o CC BY-NC-SA 4.0) y agrégala como archivo `LICENSE`.
