# Conectar con Akásico

[English](connecting.md)

> Akásico está en desarrollo. Los conectores son versiones preliminares y pueden cambiar. Descárgalos en [Releases](https://github.com/croketworld/Akasico/releases).

## Antes de empezar

Necesitas un servidor Akásico en marcha, que todavía no está a la venta, y una clave de acceso. La clave la crea quien administra el servidor, con uno de estos niveles: `Read`, `Write` o `Admin`. Pide solo el que necesites.

Guarda la clave fuera del código. En los ejemplos está en la variable de entorno `AKASICO_KEY`.

**Los valores van siempre como parámetros**, nunca pegados en el texto de la consulta. Los ejemplos ya lo hacen así.

## Python

Necesita Python 3.11 o posterior. Instala el archivo del conector:

```powershell
pip install ./akasico-0.9.0a1-py3-none-any.whl
```

```python
import os
from akasico import AkasicoClient, QueryBuilder

client = AkasicoClient("http://127.0.0.1:3500", api_key=os.environ["AKASICO_KEY"])
query, params = QueryBuilder.find("PANEL").where_equals("titulo", "La cantera").limit(10).build()
print(client.execute_http(query, params)["rows"])
```

## JavaScript y TypeScript

Funciona en Node.js 20 o posterior. Instala el archivo del conector en tu proyecto:

```powershell
npm install ./croketworld-akasico-0.9.0-alpha.1.tgz
```

```js
import { AkasicoClient, AkasicBuilder } from "@croketworld/akasico";

const client = new AkasicoClient({ apiKey: process.env.AKASICO_KEY });
const { query, params } = AkasicBuilder.find("PANEL").whereEquals("titulo", "La cantera").limit(10).build();
console.log((await client.query(query, params)).rows);
```

## .NET 11

Guarda el archivo del conector en una carpeta, por ejemplo `paquetes`, y añádelo a tu proyecto:

```powershell
dotnet add package Crkw.Akasico.Client --version 0.9.0-alpha.1 --source ./paquetes
```

```csharp
using Crkw.Akasico.Client;

using AkasicoClient client = new(apiKey: Environment.GetEnvironmentVariable("AKASICO_KEY"));
BuiltAkasicQuery find = AkasicQueryBuilder.Find("PANEL").WhereEquals("titulo", "La cantera").Limit(10).Build();
AkasicoClientResponse answer = await client.ExecuteHttpAsync(find.Query, find.Parameters);
```

## Escribir otras consultas

Los ejemplos construyen la consulta paso a paso. También puedes escribirla tú en [AKasic](lenguaje.md) y pasar sus valores aparte:

| | Consulta | Resultado |
|---|---|---|
| Python | `client.execute_http(consulta, {"t": "La cantera"})` | `["rows"]` |
| JavaScript | `await client.query(consulta, { t: "La cantera" })` | `.rows` |
| .NET | `await client.ExecuteHttpAsync(consulta, valores)` | `.Rows` |

Si el servidor no puede cumplir la consulta, `ok` es falso y `error` explica por qué. Con una clave que no vale, o sin el nivel necesario, Python y .NET lanzan una excepción y JavaScript devuelve `ok` falso.

## Un servidor en otro equipo

La conexión tiene que ir cifrada: los conectores no envían la clave sin cifrar a otro equipo. Indica la dirección `https`. Si el certificado lo firma una autoridad propia, pasa su archivo PEM:

```python
client = AkasicoClient("https://datos.ejemplo.com:3500", tcp_host="datos.ejemplo.com",
                       api_key=os.environ["AKASICO_KEY"], ca_file="autoridad.pem")
```

En .NET la opción es `caFile`. En JavaScript, Node.js lo lee de la variable `NODE_EXTRA_CA_CERTS`. El certificado y el nombre se comprueban siempre, y no hay ninguna opción para saltárselo.

## Arduino

El conector para Arduino está en desarrollo y no se ha probado en una placa. La placa se conectará por USB a un ordenador, y un programa en él guardará la clave y dejará pasar solo las consultas que tú elijas. Así la placa nunca tiene la clave.
