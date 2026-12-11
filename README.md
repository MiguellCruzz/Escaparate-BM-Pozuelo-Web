<p align="center">
  <img src="assets/banner.jpg" alt="Club Balonmano Pozuelo: Web y panel para un club de balonmano" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Proyecto%20de%20la%20carrera-D7192D?style=for-the-badge" alt="Proyecto de la carrera">
  <a href="https://pagina-balonmano-fem.vercel.app"><img src="https://img.shields.io/badge/Ver%20la%20web-D7192D?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Ver la web"></a>
</p>

<p align="center">
  <a href="#para-qué-sirve">Para qué sirve</a> ·
  <a href="#en-vídeo">En vídeo</a> ·
  <a href="#arquitectura">Arquitectura</a> ·
  <a href="#cómo-está-organizado">Organización</a> ·
  <a href="#lenguajes-y-tecnologías">Tecnologías</a> ·
  <a href="#cómo-se-trabaja">Cómo se trabaja</a> ·
  <a href="#capturas">Capturas</a>
</p>

> [!IMPORTANT]
> **Esto es un escaparate.** El código de Club Balonmano Pozuelo es privado. Aquí está todo lo demás: para qué sirve, cómo está hecho, cómo está organizado, con qué tecnologías, capturas y un vídeo. Si estás en un proceso de selección y quieres ver el código, [escríbeme](mailto:miguel.digitaltech.ai@gmail.com) y te doy acceso.

<p align="center">
  <img src="assets/mockup.jpg" alt="Club Balonmano Pozuelo en el escritorio y en el móvil" width="94%">
</p>

## Qué es

**Club Balonmano Pozuelo** · Web y panel para un club de balonmano. Una web nueva para Las Espartanas, con un panel donde el club edita todo sin tocar código.

<table>
  <tr><td><b>Mi papel</b></td><td>Desarrollador en un equipo de 5: la base, el acceso y el panel</td></tr>
  <tr><td><b>Cuándo</b></td><td>Septiembre 2026 – hoy</td></tr>
  <tr><td><b>Contexto</b></td><td>Comercio Electrónico · UCLM</td></tr>
  <tr><td><b>Estado</b></td><td>Proyecto de la carrera</td></tr>
</table>

### El problema

El club, el primer equipo femenino de Castilla-La Mancha en la Liga Guerreras Iberdrola, tiene una web que solo puede cambiar quien sabe programar. En la asignatura de Comercio Electrónico le hacemos una nueva para que publique noticias, venda equipaciones y lleve a sus socios por su cuenta. Todavía no es la web oficial del club.

## Para qué sirve

| Quién | Qué hace con él |
| --- | --- |
| **Aficionados y socios** | Leen noticias y crónicas, siguen los partidos y la clasificación, se hacen socios, compran entradas y equipaciones. |
| **El personal del club** | Edita páginas, noticias, partidos, tienda, socios y entradas desde un panel, sin tocar código. |
| **La cantera** | Inscripciones y formularios para las familias, con avisos al club. |

## En vídeo

<p align="center">
  <img src="assets/recorrido.gif" alt="Recorrido por Club Balonmano Pozuelo" width="92%">
  <br>
  <sub>Recorrido de medio minuto. <a href="https://miguellcruzz.github.io/Escaparate-BM-Pozuelo-Web/assets/recorrido.mp4">Ver el vídeo en alta calidad</a>.</sub>
</p>

> [!NOTE]
> Las fotos y los textos son los públicos del club. No incluyo la sección de la plantilla, con la foto y el nombre de cada jugadora.

## Qué hice

- **Mi parte, la base:** el esquema en Supabase, el acceso del personal con doble factor, la estructura del panel y la presencia en tiempo real.
- **Empecé rehaciendo las 15 páginas de la web antigua,** idénticas al píxel, ya sobre React. Después la rediseñamos entera alrededor de Las Espartanas.
- **Git como un equipo de verdad:** una rama por persona, y cada cambio pasa por pull request y pruebas antes de producción.
- **Más alcance:** la versión en inglés con DeepL, la sincronización con Instagram y YouTube, y las páginas generadas de forma previa para el SEO.
- **Más rápida:** bajé el JavaScript al entrar de 225 a 140 KB y puse un límite que el CI comprueba en cada pull request, con Lighthouse en el móvil.

## Arquitectura

```mermaid
flowchart LR
    V["Aficionados<br/>y socios"] --> W["Web React<br/>páginas previas · Cloudflare"]
    P["Personal del club"] --> PA["Panel sin código<br/>doble factor"]
    W <--> DB[("Supabase<br/>PostgreSQL · Auth · Realtime")]
    PA <--> DB
    W --> ST["Stripe<br/>tienda · socios · entradas"]
    DB --> X["DeepL · Instagram · YouTube"]
    G["5 ramas"] -->|pull request + pruebas| PR["Producción"]
```

- **Una sola base de datos para la web y el panel:** lo que el club cambia en el panel aparece en la web sin tocar código.
- **El personal entra con doble factor,** y el panel muestra en tiempo real quién está editando cada cosa.
- **Páginas generadas de forma previa:** Google recibe el contenido ya escrito, aunque sea una aplicación de React.
- **Flujo de equipo:** cada persona en su rama, pull request, pruebas y despliegue a una vista previa antes de producción.

## Cómo está organizado

```text
src/
  entradas/              dos puntos de entrada: la web pública y el panel
  app/                   registro de módulos, rutas, sesión y textos
  modulos/               un módulo por área, cada uno con un dueño en el equipo
    plataforma/          ajustes, cabecera, pie y equipo
    constructor/         páginas, secciones y medios
    deportivo/           noticias, partidos, clasificación y plantilla
    tienda/              catálogo, cesta y pedidos
    cuentas/             acceso, clientes, socios y formularios
  estilos/               CSS del club y estilos del panel
supabase/
  migrations/ seeds/     esquema de la base y datos de prueba
  functions/             Edge Functions: pagos, pedidos, entradas, traducción, redes
e2e/                     pruebas de extremo a extremo
datos-iniciales/         el contenido de la web antigua, listo para migrar
docs/plataforma/         plan, convenciones y tareas de cada persona
```

## Lenguajes y tecnologías

<p align="center"><img src="assets/lenguajes.png" alt="Reparto de lenguajes del código" width="100%"></p>

<sub>El CSS de la web pública es propio, con el diseño de Las Espartanas; el panel usa Tailwind.</sub>

| | |
| --- | --- |
| **Web y panel** | React 19, TypeScript, Vite, React Router, TanStack Query, React Hook Form y Zod |
| **Estilos** | CSS propio en la web pública; Tailwind CSS y shadcn/ui en el panel; editor de textos con Tiptap |
| **Datos y servidor** | Supabase: PostgreSQL con migraciones, autenticación, almacenamiento y Edge Functions en Deno |
| **Pagos y correo** | Stripe (tienda, abonos y entradas), correo por SMTP y CAPTCHA de Cloudflare |
| **Contenido** | Traducción con DeepL, sincronización con Instagram y YouTube, clasificación de la liga |
| **Calidad** | Vitest, Playwright con comprobación de accesibilidad, pruebas de las funciones y ESLint |
| **Despliegue** | Vercel con cada página generada en HTML; lanzamiento previsto en Cloudflare Pages |

<p>
  <img src="https://img.shields.io/badge/React-141212?style=for-the-badge&logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-141212?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-141212?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind-141212?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind">
  <img src="https://img.shields.io/badge/TanStack%20Query-141212?style=for-the-badge&logo=reactquery&logoColor=white" alt="TanStack Query">
  <img src="https://img.shields.io/badge/TipTap-141212?style=for-the-badge" alt="TipTap">
  <img src="https://img.shields.io/badge/Supabase-141212?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/PostgreSQL-141212?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Stripe-141212?style=for-the-badge&logo=stripe&logoColor=white" alt="Stripe">
  <img src="https://img.shields.io/badge/DeepL-141212?style=for-the-badge&logo=deepl&logoColor=white" alt="DeepL">
  <img src="https://img.shields.io/badge/Vitest-141212?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest">
  <img src="https://img.shields.io/badge/Playwright-141212?style=for-the-badge" alt="Playwright">
  <img src="https://img.shields.io/badge/Cloudflare-141212?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare">
</p>

## Cómo se trabaja

- **Una rama por persona, una rama de pruebas y `main`:** cada cambio entra por pull request, con revisión y CI.
- **Cada carpeta tiene un dueño** (fichero CODEOWNERS), así dos personas no se pisan el mismo código.
- **Vistas previas con datos de prueba** en cada rama, sin el panel, para no exponerlo.
- **Guía de colaboración paso a paso** para el equipo: normas, conflictos, problemas frecuentes y chuleta de comandos.

### Seguridad

- El personal entra con doble factor.
- Las vistas previas no incluyen el panel: con datos de prueba se abriría sin pedir nada.
- CAPTCHA en los formularios públicos y `noindex` en todo hasta el lanzamiento.
- Los pagos y los reembolsos se confirman en el servidor con los webhooks de Stripe.

## En cifras

<table>
  <tr>
    <td align="center" width="33%"><h1>237</h1><sub>pull requests revisados y probados antes de producción; 142 son míos</sub></td>
    <td align="center" width="33%"><h1>155 KB</h1><sub>de JavaScript al entrar (eran 225), vigilado en cada pull request</sub></td>
    <td align="center" width="33%"><h1>5</h1><sub>personas en el mismo código, cada una en su rama</sub></td>
  </tr>
</table>

## Capturas

<table>
  <tr><td width="50%"><img src="assets/captura-1.jpg" alt="Portada: «Espartanas» y el titular «De Pozuelo a la élite.»"></td><td width="50%"><img src="assets/captura-2.jpg" alt="Partidos: el próximo en casa con sus entradas, la clasificación y el último resultado"></td></tr>
  <tr><td align="center"><sub>Portada: «Espartanas» y el titular «De Pozuelo a la élite.»</sub></td><td align="center"><sub>Partidos: el próximo en casa con sus entradas, la clasificación y el último resultado</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-3.jpg" alt="Noticias con filtros por tema y la última crónica destacada"></td><td width="50%"><img src="assets/captura-4.jpg" alt="Socios 26/27, «La historia se viste de rojo», con los cuatro carnets y su precio"></td></tr>
  <tr><td align="center"><sub>Noticias con filtros por tema y la última crónica destacada</sub></td><td align="center"><sub>Socios 26/27, «La historia se viste de rojo», con los cuatro carnets y su precio</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-5.jpg" alt="Tienda con las equipaciones de la Liga Guerreras Iberdrola: la roja y la rosa"></td></tr>
  <tr><td align="center"><sub>Tienda con las equipaciones de la Liga Guerreras Iberdrola: la roja y la rosa</sub></td></tr>
</table>

<p align="center"><img src="assets/movil-6.jpg" alt="La portada en el móvil, con los botones para hacerse socio y comprar entradas" width="300"><br><sub>La portada en el móvil, con los botones para hacerse socio y comprar entradas</sub></p>

## Lo que aprendí

> Programar cinco en el mismo código es más difícil que programar solo. Unas normas claras y los pull requests ahorran más tiempo que cualquier librería.

## Licencia

© 2026 Miguel Cruz Ureña. **Todos los derechos reservados.** Las imágenes, el vídeo y los textos de este repositorio no se pueden copiar ni reutilizar sin permiso. Más detalles en [`LICENSE`](LICENSE).

---

<p align="center">
  <a href="https://portfolio-miguellcruzz.vercel.app"><b>Portfolio</b></a> ·
  <a href="https://www.linkedin.com/in/miguellcruzz-7b6874378"><b>LinkedIn</b></a> ·
  <a href="https://github.com/MiguellCruzz"><b>GitHub</b></a> ·
  <a href="mailto:miguel.digitaltech.ai@gmail.com"><b>Correo</b></a>
  <br><sub>Hecho por Miguel Cruz Ureña · Ingeniería Informática (Tecnologías de la Información), UCLM</sub>
</p>
