# AKasic (AQL), the Akásico query language

[Español](lenguaje.md)

With AKasic (also AQL) you store and query records, links, text, keys and files using a single language. The examples on this page are run, in this order, by the engine's tests.

> Akásico is under development. The language may change, and you should not store real data yet.

## Basics

- One statement per instruction. Separate several with `;`.
- Keywords can be upper or lower case.
- `--` starts a comment that runs to the end of the line.
- Text goes in double or single quotes. Inside it, `\"` is a quote and `\\` a backslash.
- A record has a type (`PANEL`), an identifier (`#p1`) and properties in JSON.
- If you send several statements, you get the rows of the last one. If one fails, the following ones are not run.

### Parameters

**Any text that comes from outside goes in as a parameter**, never pasted into the query. A parameter is `$name`, and its value is sent separately: it is always treated as data. It works for values, identifiers (`#$id`) and a record's JSON.

Types, links, properties and flags are part of the query and cannot be parameters.

## Records

```akasic
UPSERT VOLUME #vol1 {"titulo": "Los Siete Titanes"};
UPSERT CHARACTER #kora {"nombre": "Kora", "voiceProfile": "grave"};
UPSERT PANEL #p1 {"titulo": "La cantera", "hasAudio": true, "hasBrf": false};
UPSERT PANEL #$id $json;
```

`UPSERT` creates the record or replaces **all** its properties. `PATCH` changes only the ones you name:

```akasic
PATCH PANEL #p1 {"titulo": "La cantera de noche"};
```

`DELETE` removes the record, and its links are no longer visible:

```akasic
UPSERT PANEL #borrador {"titulo": "Prueba"};
DELETE #borrador;
```

## Links

A link goes from one record to another and has a name. If either record does not exist, it is created empty.

```akasic
LINK #vol1 -[CONTAINS]-> #p1;
LINK #kora -[APPEARS_IN]-> #p1;
LINK #kora -[APPEARS_IN]-> #vol1;
UNLINK #kora -[APPEARS_IN]-> #vol1;
```

## Finding records

```akasic
FIND PANEL;
FIND PANEL WHERE titulo = "La cantera de noche";
FIND PANEL IN VOLUME #vol1 WHERE HAS(hasAudio) AND MISSING(hasBrf) LIMIT 20;
FIND PANEL WHERE #kora -[APPEARS_IN]-> AND titulo = $titulo;
```

| Part | What it does |
|---|---|
| `IN VOLUME #vol1` | Only records with a `CONTAINS` link from `#vol1`. |
| `property = value` | The property has that value. Case is ignored. |
| `HAS(flag)` | The property exists and has content: it is not `false`, `null` or empty text. |
| `MISSING(flag)` or `!HAS(flag)` | The opposite. |
| `#record -[LINK]->` | Only records reached by that link from `#record`. |
| `LIMIT n` | Maximum number of results. Without it, 100. The server never returns more than 10,000. |

Conditions are joined with `AND`. There is no `OR`, `ORDER BY`, `RETURN` or comparison such as `>`: if you write them, you get an error.

## Searching text

Finds the records that contain all the words. Without `LIMIT` it returns 20.

```akasic
SEARCH TEXT "cantera" LIMIT 10;
SEARCH TEXT $texto IN LANG "es";
```

`IN LANG` is accepted, but for now it does not filter by language.

### Similarity (experimental)

```akasic
FIND PANEL WHERE SIMILAR TO "cantera nocturna" THRESHOLD 0.2 LIMIT 5;
```

For now it compares the letters of the texts, not their meaning, and it only works if the server has it turned on. If it does not, this condition does not filter. Do not rely on it for anything important.

## Keys and values

For loose data: settings, counters or temporary state.

```akasic
SET "ajustes:volumen" = "vol1";
SET MEM "cursor:kora" = {"pagina": 4} TTL 120;
GET "ajustes:volumen";
INCR "contador:exportaciones" BY 1;
DEL "cursor:kora";
```

- `SET` stores the value permanently. `SET DURABLE` is the same.
- `SET MEM` keeps it only in memory: it is lost on closing.
- `TTL` is the duration in seconds.
- `INCR` adds 1 if you do not give `BY`.

## Files

Store images, audio or any other content. Programs send it in base64:

```akasic
PUT BLOB #portada CODEC RawPassthrough FROM BASE64 $imagen;
FETCH BLOB #portada;
FETCH BLOB #portada RANGE "0..16";
```

- `FETCH BLOB` returns the content in base64. `RANGE` asks for just a part: the first number is included and the second is not.
- `RawPassthrough` stores the data as it is. It suits formats that are already compressed, such as JPEG, WebP or MP3.
- `NarraDictBrotli` compresses. Use it for text, SVG or JSON.
- `Brf6Pack` is for braille in `.brf` format.

The content always comes back identical.

### Importing a Narra Suite project

```akasic
INGEST "lapiz" FROM "obra.lapiz" INTO VOLUME #obra;
```

The file must be in the folder the server is allowed to read. If none has been set, you get an error.

## Snapshots

A snapshot keeps the records and their links as they are at one moment.

```akasic
SNAPSHOT "entrega-1";
UPSERT PANEL #p3 {"titulo": "Viñeta nueva"};
SNAPSHOT "entrega-2";
FIND PANEL AT SNAPSHOT "entrega-1";
DIFF SNAPSHOT "entrega-1" TO "entrega-2";
```

## Continuity

Sums up how many panels a character appears in and warns if it has no voice assigned:

```akasic
CHECK CONTINUITY FOR #kora;
```

It uses the `APPEARS_IN` links and the `voiceProfile` property.

## Transactions

Either everything is saved or nothing is:

```akasic
BEGIN TX;
UPSERT PANEL #p4 {"titulo": "Uno"};
UPSERT PANEL #p5 {"titulo": "Dos"};
COMMIT TX;
```

`ROLLBACK TX` undoes it. If a statement fails, the transaction is undone automatically. Over HTTP it must start and end in the same request.

## Administration

```akasic
STATS;
EXPLAIN FIND PANEL WHERE HAS(hasAudio);
COMPACT;
COMPACT VACUUM;
```

- `STATS` returns general information about the database.
- `EXPLAIN` returns a description of the query without running it. Its text may change between versions: do not use it in a program.
- `COMPACT` tidies up the database file.
- `COMPACT VACUUM` also recovers free space. It takes longer.

## Permissions

Each access key has a level, and each level includes the ones before it:

| Level | Can use |
|---|---|
| `Read` | `FIND`, `SEARCH`, `GET`, `FETCH BLOB`, `DIFF SNAPSHOT`, `CHECK CONTINUITY`, `STATS`, `EXPLAIN` |
| `Write` | Everything that stores or deletes |
| `Admin` | `COMPACT` |

## Summary

Anything in square brackets is optional, except in links, which always use `-[` and `]->`. The names are in Spanish: *Tipo* is type, *RELACION* link, *condición* condition, *nombre* name, *clave* key, *valor* value, *archivo* file.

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
