# ¡Hola! Soy Janez 👋

Estudiante de la **Tecnicatura Universitaria en Programación** en la **UTN Regional Haedo**. Estoy en mi tercer cuatrimestre, con la meta de recibirme a mediados de 2027. Busco mi primera experiencia profesional en desarrollo de software.

Además de estudiar, tengo mi propio emprendimiento, **[Mateverso](https://janezsersen07.github.io/catalogo-mateverso/)**, donde vendo mates y accesorios. Muchos de mis proyectos nacen de resolver cosas reales de ese negocio: el catálogo es mi tienda online y el sistema de ventas es el programa con el que llevo mis cuentas.

🇬🇧 **English:** my portfolio is also available in English at [janezsersen07.github.io/?lang=en](https://janezsersen07.github.io/?lang=en).

<details>
<summary><b>Read this in English</b></summary>

<br>

I'm a programming student at UTN Regional Haedo (Argentina), in the third term of a university programming degree, aiming to graduate in mid-2027. I'm looking for my first professional experience in software development.

I also run my own business, **[Mateverso](https://janezsersen07.github.io/catalogo-mateverso/)**, selling mates (traditional Argentine drinking gourds) and accessories. Most of my projects come from solving real problems of that business:

- **Online catalog:** 180+ products, search, filters, a cart that sends the order over WhatsApp, SEO pages and automatic publishing with GitHub Actions.
- **Sales system (C#):** SQLite database, ASP.NET Core web panel, reports, daily backups, 170+ xUnit tests and a [Windows demo](https://github.com/JanezSersen07/sistema-pedidos-mateverso/releases/latest) you can run without installing anything.
- **Sales analysis (Python):** a dashboard built with pandas and matplotlib from the sales database.
- **Oracle SQL / PL/SQL database**, a **data analysis of 49,000+ national-team matches** with an interactive dashboard, and a personal **portfolio website** (Spanish/English).

Available part-time or full-time from 2:00 PM (UTC-3), on-site, remote or hybrid. Contact details are at the bottom of this page.

</details>

---

## 🚀 Proyectos

### 🛍️ Catálogo Mateverso
La tienda online de mi emprendimiento, hecha desde cero. Más de 180 productos con fotos reales, buscador, filtro por categoría, orden por precio y sección de temporada. Cada producto tiene sus variantes con foto propia, su link directo para compartir y su propia página para que Google lo encuentre (SEO con sitemap, publicado con GitHub Actions). El cliente arma su pedido en un carrito que se envía por WhatsApp. Se mantiene desde un administrador local, sin servidor ni base de datos.

**Tecnologías:** HTML, CSS, JavaScript (fetch, async/await, localStorage), Python, GitHub Actions
**Sitio:** [ver online](https://janezsersen07.github.io/catalogo-mateverso/) · **Código:** [ver repositorio](https://github.com/JanezSersen07/catalogo-mateverso)

### 🧾 Sistema de ventas Mateverso
El programa con el que llevo las cuentas de mi emprendimiento, hecho en **C#**. Empezó como un programa de consola que reemplazó mi planilla de Google Sheets y hoy tiene base de datos **SQLite** (con migración automática desde los CSV y copias de seguridad diarias), catálogo de productos con costos, reportes por mes y por producto con exportación a Excel, y un **panel web** (API con ASP.NET Core) para cargar, editar y mirar ventas, gestionar el catálogo y las copias de seguridad desde el navegador. Tiene más de 170 pruebas automáticas con xUnit que corren solas en GitHub Actions.

Se descarga listo para usar en Windows (sin instalar nada) y trae un modo demo con datos inventados.

**Tecnologías:** C#, .NET, SQLite, ASP.NET Core, xUnit, GitHub Actions, HTML, CSS, JavaScript
**Código:** [ver repositorio](https://github.com/JanezSersen07/sistema-pedidos-mateverso) · **Probalo:** [descargar demo para Windows](https://github.com/JanezSersen07/sistema-pedidos-mateverso/releases/latest)

### 📈 Análisis de ventas de Mateverso
Script en Python que lee la base de datos de mi sistema de ventas y genera un dashboard con cifras clave, conclusiones calculadas por código, evolución por mes, productos que más ganancia dejan, productos que se compran juntos y pedidos pendientes. Abre la base en modo solo lectura y mis datos reales no se publican: el repo incluye solo un ejemplo con datos inventados.

**Tecnologías:** Python, pandas, matplotlib, SQLite
**Código:** [ver repositorio](https://github.com/JanezSersen07/analisis-ventas-mateverso)

### 🗄️ Base de datos Mateverso (Oracle SQL y PL/SQL)
Base de datos relacional para un emprendimiento de ventas: modelo con claves y restricciones, vista de ganancias y 11 consultas (JOIN, GROUP BY, subconsultas, funciones de ventana). En PL/SQL incluye procedimientos, función y triggers que validan y descuentan el stock, guardan el historial de precios y devuelven el stock al cancelar una venta, además de un paquete de reportes con cursores.

**Tecnologías:** Oracle Database, SQL, PL/SQL
**Código:** [ver repositorio](https://github.com/JanezSersen07/base-de-datos-mateverso)

### ⚽ Argentina en la historia: análisis de datos
Análisis en Python de más de 49.900 partidos de selecciones de fútbol (1872–2026): cómo le fue a Argentina por década, sus máximos goleadores y cómo se compara con otras selecciones, con un ranking histórico, los Mundiales y los cruces contra rivales como Brasil y Uruguay. Incluye limpieza de datos, visualizaciones, una sección de limitaciones del dataset y un **dashboard interactivo** para explorar los resultados.

**Tecnologías:** Python, pandas, matplotlib, Google Colab, JavaScript
**Dashboard:** [ver online](https://janezsersen07.github.io/analisis-seleccion-argentina/) · **Notebook:** [ver en Colab](https://colab.research.google.com/github/JanezSersen07/analisis-seleccion-argentina/blob/main/analisis-argentina.ipynb) · **Código:** [ver repositorio](https://github.com/JanezSersen07/analisis-seleccion-argentina)

### 🔗 Links de Mateverso
Página de links del emprendimiento, pensada para el celular: catálogo, WhatsApp y redes en un solo lugar, con vista previa al compartirla.

**Tecnologías:** HTML, CSS
**Sitio:** [ver online](https://janezsersen07.github.io/links-mateverso/) · **Código:** [ver repositorio](https://github.com/JanezSersen07/links-mateverso)

### 🌐 Mi portfolio web
La página con todos mis proyectos en un solo lugar, hecha a mano con HTML, CSS y un poco de JavaScript, sin librerías. Está en español e inglés, y se adapta al celular y al modo oscuro.

**Tecnologías:** HTML, CSS, GitHub Pages
**Sitio:** [ver online](https://janezsersen07.github.io/) · **Código:** [ver repositorio](https://github.com/JanezSersen07/JanezSersen07.github.io)

---

## 🛠️ Tecnologías

- **Lenguajes:** C#, JavaScript, Python, PHP, SQL (Oracle PL/SQL, SQLite)
- **Web:** HTML, CSS, ASP.NET Core
- **Datos:** pandas, matplotlib
- **Mobile:** React Native con Expo
- **Calidad y automatización:** pruebas con xUnit, GitHub Actions
- **Herramientas:** Git, GitHub, GitHub Pages, Visual Studio, VS Code

---

## 📚 Estoy aprendiendo

Programación orientada a objetos y estructuras de datos, bases de datos con Oracle y SQLite, análisis de datos, pruebas automáticas y metodología de sistemas. Voy sumando proyectos al portfolio a medida que avanzo en la carrera.

---

## 📬 Contacto

- 💼 LinkedIn: [Janez Nehuen Sersen Curccio](https://www.linkedin.com/in/janez-nehuen-sersen-curccio/)
- ✉️ Email: janezsersen07@gmail.com
- 📱 Teléfono: +54 9 294 467-1384
