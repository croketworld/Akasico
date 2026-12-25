<h1 align="center">Akásico</h1>

<p align="center"><b><a href="#es">Español</a> · <a href="#en">English</a></b></p>

---

<a id="es"></a>

## Español

Akásico es una base de datos para contenido multimedia y para las herramientas que lo editan. Guarda juntos los textos, las imágenes, el audio, el braille y las relaciones entre ellos, y se consulta con un lenguaje propio y sencillo: AKasic (AQL).

> **En desarrollo.** No está terminada ni probada a fondo: no guardes datos reales en ella. La base de datos todavía no se puede descargar.

[Qué ofrece](#es-ofrece) · [El lenguaje](#es-lenguaje) · [Ediciones](#es-ediciones) · [Rendimiento](#es-rendimiento) · [Conectar](#es-conectar) · [Documentación](#es-documentacion)

<a id="es-ofrece"></a>

### Qué ofrece

- **Contenido y datos en el mismo sitio.** Una ficha puede describir una viñeta y estar unida a su personaje, y su imagen y su audio se guardan en la misma base.
- **Partes de un archivo.** Se puede pedir solo un trozo de un audio o de una imagen.
- **Instantáneas.** Guardan cómo estaba un proyecto en una entrega y permiten compararla con otra.
- **Pensada para editar.** Cada cambio escribe solo lo que ha cambiado.
- **Acceso con clave.** El servidor exige siempre una clave y, fuera del propio equipo, conexión cifrada.

<a id="es-lenguaje"></a>

### El lenguaje

```akasic
UPSERT CHARACTER #kora {"nombre": "Kora"};
UPSERT PANEL #p1 {"titulo": "La cantera", "hasAudio": true};
LINK #kora -[APPEARS_IN]-> #p1;

FIND PANEL WHERE #kora -[APPEARS_IN]-> AND HAS(hasAudio) LIMIT 20;
```

Este ejemplo guarda un personaje y una viñeta, los relaciona y busca las viñetas de Kora que tienen audio. En la [referencia del lenguaje](docs/lenguaje.md) están todas las órdenes.

<a id="es-ediciones"></a>

### Ediciones

| Edición | Para qué | Estado |
|---|---|---|
| Akásico Lite | Dentro de una aplicación de escritorio, sin servidor | En desarrollo |
| Akásico Server | Varias aplicaciones o equipos sobre la misma base | En desarrollo |
| Akásico Nano | Placas pequeñas, como Arduino | Previsto |
| AkasicoManager | Administrar las bases de todas las ediciones. Irá incluido con Server y también se venderá aparte | En desarrollo |

Son productos de pago y se venderán solo en [croket.store](https://croket.store). **Todavía no están a la venta.** Este repositorio contiene la documentación y algunos plugins y conectores para usar Akásico desde otros programas.

El mismo motor servirá de base para soluciones a medida:

| Uso | Estado |
|---|---|
| Narra Suite, las herramientas de cómic, texto, audio y braille de CroketWorld | En desarrollo |
| Orquestador, para organizar trabajos y automatizaciones | Previsto |
| Gestión de tareas | Previsto |

<a id="es-rendimiento"></a>

### Rendimiento

Medido con 100.000 fichas pequeñas, sin imágenes ni audio y sin pasar por la red:

| Operación | Tiempo |
|---|---:|
| Guardar una ficha | 0,7 ms |
| Buscar por una propiedad | 0,01 ms |
| Abrir la base | 0,5 s |

La primera búsqueda por cada propiedad tarda más: hasta 0,6 s. La base ocupa 5 MB en disco y usa 126 MB de memoria, que aumentan al buscar por propiedades: unos 28 MB con dos.

Son medias de una prueba propia en un portátil con Intel Core i7-13700H, disco NVMe y Windows 11, en diciembre de 2026. Todavía no hay comparaciones con otras bases de datos.

<a id="es-conectar"></a>

### Conectar

Los plugins y conectores permiten usar Akásico desde tus programas. Se entregan compilados y no incluyen la base de datos. Los que ya están disponibles se descargan en [Releases](https://github.com/croketworld/Akasico/releases).

| Para | Estado |
|---|---|
| .NET 11 | Versión preliminar |
| JavaScript y TypeScript (Node.js) | Versión preliminar |
| Python 3.11 o posterior | Versión preliminar |
| Arduino por USB | En desarrollo, sin probar en una placa |

En [Conectar](docs/conectar.md) se explica cómo instalarlos y usarlos.

<a id="es-documentacion"></a>

### Documentación

- [Referencia del lenguaje](docs/lenguaje.md)
- [Conectar con un servidor](docs/conectar.md)
- [Avisar de un fallo de seguridad](SECURITY.md)

### Licencia

Todos los derechos reservados. Akásico no es de código abierto: lee la [licencia](LICENCIA.md) antes de usarlo.

Creado por [CroketWorld](https://croket.tech).

---

<a id="en"></a>

## English

Akásico is a database for multimedia content and for the tools that edit it. It keeps text, images, audio, braille and the links between them together, and you query it with its own simple language: AKasic (AQL).

> **Under development.** It is neither finished nor thoroughly tested: do not store real data in it. The database cannot be downloaded yet.

[What it offers](#en-offers) · [The language](#en-language) · [Editions](#en-editions) · [Performance](#en-performance) · [Connecting](#en-connecting) · [Documentation](#en-documentation)

<a id="en-offers"></a>

### What it offers

- **Content and data in one place.** A record can describe a comic panel and be linked to its character, with its image and audio stored in the same database.
- **Parts of a file.** You can ask for just a piece of an audio file or an image.
- **Snapshots.** They keep a project as it was at one delivery and let you compare it with another.
- **Made for editing.** Each change writes only what has changed.
- **Access by key.** The server always requires a key and, from another computer, an encrypted connection.

<a id="en-language"></a>

### The language

```akasic
UPSERT CHARACTER #kora {"nombre": "Kora"};
UPSERT PANEL #p1 {"titulo": "La cantera", "hasAudio": true};
LINK #kora -[APPEARS_IN]-> #p1;

FIND PANEL WHERE #kora -[APPEARS_IN]-> AND HAS(hasAudio) LIMIT 20;
```

This example stores a character and a panel, links them, and finds Kora's panels that have audio. The [language reference](docs/language.md) covers every statement.

<a id="en-editions"></a>

### Editions

| Edition | Purpose | Status |
|---|---|---|
| Akásico Lite | Inside a desktop application, with no server | In development |
| Akásico Server | Several applications or computers sharing one database | In development |
| Akásico Nano | Small boards such as Arduino | Planned |
| AkasicoManager | Managing the databases of every edition. It will be included with Server and also sold separately | In development |

They are paid products and will be sold only at [croket.store](https://croket.store). **They are not on sale yet.** This repository holds the documentation and a few plugins and connectors for using Akásico from other programs.

The same engine will be the base for tailored solutions:

| Use | Status |
|---|---|
| Narra Suite, CroketWorld's tools for comics, text, audio and braille | In development |
| Orquestador, for organising jobs and automations | Planned |
| Task management | Planned |

<a id="en-performance"></a>

### Performance

Measured with 100,000 small records, without images or audio and without going through the network:

| Operation | Time |
|---|---:|
| Saving one record | 0.7 ms |
| Searching by a property | 0.01 ms |
| Opening the database | 0.5 s |

The first search by each property takes longer: up to 0.6 s. The database takes 5 MB on disk and uses 126 MB of memory, which grows when you search by properties: about 28 MB for two.

These are averages from our own test on a laptop with an Intel Core i7-13700H, an NVMe drive and Windows 11, in December 2026. There are no comparisons with other databases yet.

<a id="en-connecting"></a>

### Connecting

Plugins and connectors let you use Akásico from your programs. They are delivered compiled and do not include the database. The ones already available can be downloaded from [Releases](https://github.com/croketworld/Akasico/releases).

| For | Status |
|---|---|
| .NET 11 | Preview version |
| JavaScript and TypeScript (Node.js) | Preview version |
| Python 3.11 or later | Preview version |
| Arduino over USB | In development, not tested on a board |

[Connecting](docs/connecting.md) explains how to install and use them.

<a id="en-documentation"></a>

### Documentation

- [Language reference](docs/language.md)
- [Connecting to a server](docs/connecting.md)
- [Reporting a security problem](SECURITY.md)

### Licence

All rights reserved. Akásico is not open source: read the [licence](LICENSE.md) before using it.

Created by [CroketWorld](https://croket.tech).
