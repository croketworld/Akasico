# AKasic (AQL), el lenguaje de consultas de Akásico

[English](language.md)

Con AKasic (también AQL) guardas y consultas fichas, relaciones, textos, claves y archivos con un solo lenguaje. Los ejemplos de esta página se ejecutan, en este orden, en las pruebas del motor.

> Akásico está en desarrollo. El lenguaje puede cambiar y todavía no hay que guardar datos reales.

## Lo básico

- Una sentencia por orden. Varias se separan con `;`.
- Las palabras del lenguaje valen en mayúsculas o minúsculas.
- `--` empieza un comentario hasta el final de la línea.
- Los textos van entre comillas dobles o simples. Dentro, `\"` es una comilla y `\\` una barra.
- Una ficha tiene un tipo (`PANEL`), un identificador (`#p1`) y propiedades en JSON.
- Si envías varias sentencias, recibes las filas de la última. Si una falla, las siguientes no se ejecutan.

### Parámetros

**Todo texto que venga de fuera va como parámetro**, nunca pegado dentro de la consulta. Un parámetro es `$nombre`, y su valor se envía aparte: siempre se trata como un dato. Vale para valores, identificadores (`#$id`) y el JSON de una ficha.

Los tipos, las relaciones, las propiedades y las marcas forman parte de la consulta y no pueden ser parámetros.

## Fichas

```akasic
UPSERT VOLUME #vol1 {"titulo": "Los Siete Titanes"};
UPSERT CHARACTER #kora {"nombre": "Kora", "voiceProfile": "grave"};
UPSERT PANEL #p1 {"titulo": "La cantera", "hasAudio": true, "hasBrf": false};
UPSERT PANEL #$id $json;
```

`UPSERT` crea la ficha o sustituye **todas** sus propiedades. `PATCH` cambia solo las que indiques:

```akasic
PATCH PANEL #p1 {"titulo": "La cantera de noche"};
```

`DELETE` borra la ficha, y sus relaciones dejan de verse:

```akasic
UPSERT PANEL #borrador {"titulo": "Prueba"};
DELETE #borrador;
```

## Relaciones

Una relación va de una ficha a otra y tiene un nombre. Si alguna de las dos no existe, se crea vacía.

```akasic
LINK #vol1 -[CONTAINS]-> #p1;
LINK #kora -[APPEARS_IN]-> #p1;
LINK #kora -[APPEARS_IN]-> #vol1;
UNLINK #kora -[APPEARS_IN]-> #vol1;
```

## Buscar fichas

```akasic
FIND PANEL;
FIND PANEL WHERE titulo = "La cantera de noche";
FIND PANEL IN VOLUME #vol1 WHERE HAS(hasAudio) AND MISSING(hasBrf) LIMIT 20;
FIND PANEL WHERE #kora -[APPEARS_IN]-> AND titulo = $titulo;
```

| Parte | Qué hace |
|---|---|
| `IN VOLUME #vol1` | Solo las fichas con una relación `CONTAINS` desde `#vol1`. |
| `propiedad = valor` | La propiedad tiene ese valor. No distingue mayúsculas. |
| `HAS(marca)` | La propiedad existe y tiene contenido: no vale `false`, `null` ni un texto vacío. |
| `MISSING(marca)` o `!HAS(marca)` | Lo contrario. |
| `#ficha -[RELACION]->` | Solo las fichas a las que llega esa relación desde `#ficha`. |
| `LIMIT n` | Máximo de resultados. Sin él, 100. El servidor nunca devuelve más de 10.000. |

Las condiciones se unen con `AND`. No hay `OR`, `ORDER BY`, `RETURN` ni comparaciones como `>`: si los escribes, recibes un error.

## Buscar texto

Encuentra las fichas que contienen todas las palabras. Sin `LIMIT` devuelve 20.

```akasic
SEARCH TEXT "cantera" LIMIT 10;
SEARCH TEXT $texto IN LANG "es";
```

`IN LANG` se admite, pero hoy no filtra por idioma.

### Parecido (experimental)

```akasic
FIND PANEL WHERE SIMILAR TO "cantera nocturna" THRESHOLD 0.2 LIMIT 5;
```

Hoy compara las letras de los textos, no su significado, y solo funciona si el servidor lo tiene activado. Si no lo está, esta condición no filtra. No bases nada importante en ella.

## Claves y valores

Para datos sueltos: ajustes, contadores o estado temporal.

```akasic
SET "ajustes:volumen" = "vol1";
SET MEM "cursor:kora" = {"pagina": 4} TTL 120;
GET "ajustes:volumen";
INCR "contador:exportaciones" BY 1;
DEL "cursor:kora";
```

- `SET` guarda el valor de forma permanente. `SET DURABLE` es lo mismo.
- `SET MEM` lo deja solo en memoria: se pierde al cerrar.
- `TTL` es la duración en segundos.
- `INCR` suma 1 si no indicas `BY`.

## Archivos

Guarda imágenes, audio o cualquier contenido. Desde un programa se envían en base64:

```akasic
PUT BLOB #portada CODEC RawPassthrough FROM BASE64 $imagen;
FETCH BLOB #portada;
FETCH BLOB #portada RANGE "0..16";
```

- `FETCH BLOB` devuelve el contenido en base64. `RANGE` pide solo una parte: el primer número entra y el segundo no.
- `RawPassthrough` guarda los datos tal cual. Es lo adecuado para formatos ya comprimidos, como JPEG, WebP o MP3.
- `NarraDictBrotli` comprime. Úsalo para texto, SVG o JSON.
- `Brf6Pack` es para braille en formato `.brf`.

El contenido vuelve siempre idéntico.

### Importar un proyecto de Narra Suite

```akasic
INGEST "lapiz" FROM "obra.lapiz" INTO VOLUME #obra;
```

El archivo tiene que estar en la carpeta que el servidor permite leer. Si no se ha indicado ninguna, da un error.

## Instantáneas

Una instantánea guarda cómo están las fichas y sus relaciones en un momento.

```akasic
SNAPSHOT "entrega-1";
UPSERT PANEL #p3 {"titulo": "Viñeta nueva"};
SNAPSHOT "entrega-2";
FIND PANEL AT SNAPSHOT "entrega-1";
DIFF SNAPSHOT "entrega-1" TO "entrega-2";
```

## Continuidad

Resume en cuántas viñetas aparece un personaje y avisa si no tiene voz asignada:

```akasic
CHECK CONTINUITY FOR #kora;
```

Usa las relaciones `APPEARS_IN` y la propiedad `voiceProfile`.

## Transacciones

O se guarda todo o no se guarda nada:

```akasic
BEGIN TX;
UPSERT PANEL #p4 {"titulo": "Uno"};
UPSERT PANEL #p5 {"titulo": "Dos"};
COMMIT TX;
```

`ROLLBACK TX` lo deshace. Si una sentencia falla, la transacción se deshace sola. Por HTTP tiene que empezar y acabar en la misma petición.

## Administración

```akasic
STATS;
EXPLAIN FIND PANEL WHERE HAS(hasAudio);
COMPACT;
COMPACT VACUUM;
```

- `STATS` devuelve los datos generales de la base.
- `EXPLAIN` devuelve una descripción de la consulta sin ejecutarla. Su texto puede cambiar entre versiones: no lo uses en un programa.
- `COMPACT` ordena el archivo de la base.
- `COMPACT VACUUM` además recupera el espacio libre. Tarda más.

## Permisos

Cada clave de acceso tiene un nivel, y cada nivel incluye los anteriores:

| Nivel | Puede usar |
|---|---|
| `Read` | `FIND`, `SEARCH`, `GET`, `FETCH BLOB`, `DIFF SNAPSHOT`, `CHECK CONTINUITY`, `STATS`, `EXPLAIN` |
| `Write` | Todo lo que guarda o borra |
| `Admin` | `COMPACT` |

## Resumen

Lo que va entre corchetes es opcional, salvo en las relaciones, que llevan siempre `-[` y `]->`.

```text
UPSERT Tipo #id {json}              PATCH Tipo #id {json}
DELETE [Tipo] #id
LINK #a -[RELACION]-> #b            UNLINK #a -[RELACION]-> #b
FIND Tipo [IN Tipo #id] [WHERE condición [AND condición]...] [AT SNAPSHOT nombre] [LIMIT n]
SEARCH TEXT texto [IN LANG idioma] [LIMIT n]
SET [MEM | DURABLE] clave = valor [TTL segundos]
GET clave                           DEL clave
INCR clave [BY n]
PUT BLOB #id CODEC codec FROM BASE64 datos
FETCH BLOB #id [RANGE "inicio..fin"]
INGEST app FROM archivo [INTO Tipo #id]
SNAPSHOT nombre                     DIFF SNAPSHOT nombre TO nombre
CHECK CONTINUITY FOR #id
BEGIN TX                            COMMIT TX                    ROLLBACK TX
STATS                               COMPACT [VACUUM]             EXPLAIN consulta
```
