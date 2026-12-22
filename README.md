<p align="center">
  <img src="assets/banner.jpg" alt="Club Balonmano Pozuelo: Web y panel para un club de balonmano" width="100%">
</p>

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-estado-oscuro.png"><img src="assets/ui-estado-claro.png" alt="Estado: Proyecto de la carrera" height="44"></picture>
&nbsp;
<a href="https://pagina-balonmano-fem.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-web-oscuro.png"><img src="assets/ui-boton-web-claro.png" alt="Ver la web" height="44"></picture></a>
&nbsp;
<a href="https://miguellcruzz.github.io/Escaparate-BM-Pozuelo-Web/assets/recorrido.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-video-oscuro.png"><img src="assets/ui-boton-video-claro.png" alt="Ver el vídeo" height="44"></picture></a>
&nbsp;
<a href="https://portfolio-miguellcruzz.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-portfolio-oscuro.png"><img src="assets/ui-boton-portfolio-claro.png" alt="Portfolio" height="44"></picture></a>
</p>

> [!IMPORTANT]
> **Esto es un escaparate.** El código de Club Balonmano Pozuelo es privado. Aquí está todo lo demás: para qué sirve, cómo está hecho, cómo está organizado, con qué tecnologías, capturas y un vídeo. Si estás en un proceso de selección y quieres ver el código, [escríbeme](mailto:miguel.digitaltech.ai@gmail.com) y te doy acceso.

<p align="center">
  <img src="assets/mockup.jpg" alt="Club Balonmano Pozuelo en el escritorio y en el móvil" width="100%">
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-que-oscuro.png"><img src="assets/ui-titulo-que-claro.png" alt="Qué es" width="100%"></picture>

**Club Balonmano Pozuelo** · Web y panel para un club de balonmano. Una web nueva para Las Espartanas, con un panel donde el club edita todo sin tocar código.

<img src="assets/ui-ficha.png" alt="Mi papel: Desarrollador en un equipo de 5: la base, el acceso y el panel. Cuándo: Septiembre 2026 – hoy. Contexto: Comercio Electrónico · UCLM. Estado: Proyecto de la carrera." width="100%">

**El problema.** El club, el primer equipo femenino de Castilla-La Mancha en la Liga Guerreras Iberdrola, tiene una web que solo puede cambiar quien sabe programar. En la asignatura de Comercio Electrónico le hacemos una nueva para que publique noticias, venda equipaciones y lleve a sus socios por su cuenta. Todavía no es la web oficial del club.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-para-oscuro.png"><img src="assets/ui-titulo-para-claro.png" alt="Para qué sirve" width="100%"></picture>

<img src="assets/ui-para-que.png" alt="Aficionados y socios: Leen noticias y crónicas, siguen los partidos y la clasificación, se hacen socios, compran entradas y equipaciones. El personal del club: Edita páginas, noticias, partidos, tienda, socios y entradas desde un panel, sin tocar código. La cantera: Inscripciones y formularios para las familias, con avisos al club." width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-video-oscuro.png"><img src="assets/ui-titulo-video-claro.png" alt="En vídeo" width="100%"></picture>

<p align="center">
  <a href="https://miguellcruzz.github.io/Escaparate-BM-Pozuelo-Web/assets/recorrido.mp4"><img src="assets/recorrido.gif" alt="Recorrido por Club Balonmano Pozuelo" width="100%"></a>
  <br>
  <sub>Recorrido de medio minuto. <a href="https://miguellcruzz.github.io/Escaparate-BM-Pozuelo-Web/assets/recorrido.mp4">Ver el vídeo en alta calidad</a>.</sub>
</p>

> [!NOTE]
> Las fotos y los textos son los públicos del club. No incluyo la sección de la plantilla, con la foto y el nombre de cada jugadora.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-hice-oscuro.png"><img src="assets/ui-titulo-hice-claro.png" alt="Qué hice" width="100%"></picture>

- **Mi parte, la base:** el esquema en Supabase, el acceso del personal con doble factor, la estructura del panel y la presencia en tiempo real.
- **Empecé rehaciendo las 15 páginas de la web antigua,** idénticas al píxel, ya sobre React. Después la rediseñamos entera alrededor de Las Espartanas.
- **Git como un equipo de verdad:** una rama por persona, y cada cambio pasa por pull request y pruebas antes de producción.
- **Más alcance:** la versión en inglés con DeepL, la sincronización con Instagram y YouTube, y las páginas generadas de forma previa para el SEO.
- **Más rápida:** bajé el JavaScript al entrar de 225 a 140 KB y puse un límite que el CI comprueba en cada pull request, con Lighthouse en el móvil.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-arq-oscuro.png"><img src="assets/ui-titulo-arq-claro.png" alt="Arquitectura" width="100%"></picture>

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

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-org-oscuro.png"><img src="assets/ui-titulo-org-claro.png" alt="Cómo está organizado" width="100%"></picture>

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

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-tec-oscuro.png"><img src="assets/ui-titulo-tec-claro.png" alt="Tecnologías" width="100%"></picture>

<img src="assets/lenguajes.png" alt="Lenguajes del código: TypeScript 68,6 %, SQL 20,3 %, CSS 10,1 %, JavaScript 0,6 %, Otros 0,4 %" width="100%">

<sub>El CSS de la web pública es propio, con el diseño de Las Espartanas; el panel usa Tailwind.</sub>

<img src="assets/ui-tecnologias.png" alt="Con qué está hecho: React, TypeScript, Vite, Tailwind, TanStack Query, TipTap, Supabase, PostgreSQL, Stripe, DeepL, Vitest, Playwright, Cloudflare. Web y panel: React 19, TypeScript, Vite, React Router, TanStack Query, React Hook Form y Zod. Estilos: CSS propio en la web pública; Tailwind CSS y shadcn/ui en el panel; editor de textos con Tiptap. Datos y servidor: Supabase: PostgreSQL con migraciones, autenticación, almacenamiento y Edge Functions en Deno. Pagos y correo: Stripe (tienda, abonos y entradas), correo por SMTP y CAPTCHA de Cloudflare. Contenido: Traducción con DeepL, sincronización con Instagram y YouTube, clasificación de la liga. Calidad: Vitest, Playwright con comprobación de accesibilidad, pruebas de las funciones y ESLint. Despliegue: Vercel con cada página generada en HTML; lanzamiento previsto en Cloudflare Pages." width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-trabajo-oscuro.png"><img src="assets/ui-titulo-trabajo-claro.png" alt="Cómo se trabaja" width="100%"></picture>

- **Una rama por persona, una rama de pruebas y `main`:** cada cambio entra por pull request, con revisión y CI.
- **Cada carpeta tiene un dueño** (fichero CODEOWNERS), así dos personas no se pisan el mismo código.
- **Vistas previas con datos de prueba** en cada rama, sin el panel, para no exponerlo.
- **Guía de colaboración paso a paso** para el equipo: normas, conflictos, problemas frecuentes y chuleta de comandos.

**Seguridad**

- El personal entra con doble factor.
- Las vistas previas no incluyen el panel: con datos de prueba se abriría sin pedir nada.
- CAPTCHA en los formularios públicos y `noindex` en todo hasta el lanzamiento.
- Los pagos y los reembolsos se confirman en el servidor con los webhooks de Stripe.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-cifras-oscuro.png"><img src="assets/ui-titulo-cifras-claro.png" alt="En cifras" width="100%"></picture>

<img src="assets/ui-cifras.png" alt="237 pull requests revisados y probados antes de producción; 142 son míos · 155 KB de JavaScript al entrar (eran 225), vigilado en cada pull request · 5 personas en el mismo código, cada una en su rama" width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-capturas-oscuro.png"><img src="assets/ui-titulo-capturas-claro.png" alt="Capturas" width="100%"></picture>

<table>
  <tr><td width="50%"><img src="assets/captura-1.jpg" alt="Portada: «Espartanas» y el titular «De Pozuelo a la élite.»"></td><td width="50%"><img src="assets/captura-2.jpg" alt="Entradas: el próximo partido en casa, los tres turnos de compra y los siguientes a la venta"></td></tr>
  <tr><td align="center"><sub>Portada: «Espartanas» y el titular «De Pozuelo a la élite.»</sub></td><td align="center"><sub>Entradas: el próximo partido en casa, los tres turnos de compra y los siguientes a la venta</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-3.jpg" alt="Noticias con filtros por tema, la última destacada y lo que cuenta la prensa"></td><td width="50%"><img src="assets/captura-4.jpg" alt="Socios 26/27, «La historia se viste de rojo», con los cuatro carnets y su precio"></td></tr>
  <tr><td align="center"><sub>Noticias con filtros por tema, la última destacada y lo que cuenta la prensa</sub></td><td align="center"><sub>Socios 26/27, «La historia se viste de rojo», con los cuatro carnets y su precio</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-5.jpg" alt="Tienda con las equipaciones de la Liga Guerreras Iberdrola: la roja y la rosa"></td><td width="50%"><img src="assets/ui-movil.jpg" alt="La portada en el móvil, con los botones para hacerse socio y comprar entradas"></td></tr>
  <tr><td align="center"><sub>Tienda con las equipaciones de la Liga Guerreras Iberdrola: la roja y la rosa</sub></td><td align="center"><sub>La portada en el móvil, con los botones para hacerse socio y comprar entradas</sub></td></tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-aprendi-oscuro.png"><img src="assets/ui-titulo-aprendi-claro.png" alt="Lo que aprendí" width="100%"></picture>

<img src="assets/ui-aprendi.png" alt="Lo que aprendí: Programar cinco en el mismo código es más difícil que programar solo. Unas normas claras y los pull requests ahorran más tiempo que cualquier librería." width="100%">

<br>

<a href="https://portfolio-miguellcruzz.vercel.app"><img src="assets/ui-pie.png" alt="Miguel Cruz · Escaparate de Club Balonmano Pozuelo · miguel.digitaltech.ai@gmail.com" width="100%"></a>

<p align="center">
<a href="https://portfolio-miguellcruzz.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-portfolio-lleno-oscuro.png"><img src="assets/ui-boton-portfolio-lleno-claro.png" alt="Portfolio" height="44"></picture></a>
&nbsp;
<a href="https://www.linkedin.com/in/miguellcruzz-7b6874378"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-linkedin-oscuro.png"><img src="assets/ui-boton-linkedin-claro.png" alt="LinkedIn" height="44"></picture></a>
&nbsp;
<a href="https://github.com/MiguellCruzz"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-github-oscuro.png"><img src="assets/ui-boton-github-claro.png" alt="GitHub" height="44"></picture></a>
&nbsp;
<a href="mailto:miguel.digitaltech.ai@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-correo-oscuro.png"><img src="assets/ui-boton-correo-claro.png" alt="Correo" height="44"></picture></a>
</p>

<div align="center">

<sub>© 2026 Miguel Cruz Ureña. **Todos los derechos reservados.** Las imágenes, el vídeo y los textos de este repositorio no se pueden copiar ni reutilizar sin permiso. Más detalles en [`LICENSE`](LICENSE).</sub>

</div>
