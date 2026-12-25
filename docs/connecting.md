# Connecting to Akásico

[Español](conectar.md)

> Akásico is under development. The connectors are preview versions and may change. Download them from [Releases](https://github.com/croketworld/Akasico/releases).

## Before you start

You need a running Akásico server, which is not on sale yet, and an access key. The server's administrator creates the key with one of these levels: `Read`, `Write` or `Admin`. Ask only for the one you need.

Keep the key out of your code. In the examples it is in the `AKASICO_KEY` environment variable.

**Values always go in as parameters**, never pasted into the text of the query. The examples already do this.

## Python

It needs Python 3.11 or later. Install the connector file:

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

## JavaScript and TypeScript

It works on Node.js 20 or later. Install the connector file in your project:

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

Save the connector file in a folder, for example `paquetes`, and add it to your project:

```powershell
dotnet add package Crkw.Akasico.Client --version 0.9.0-alpha.1 --source ./paquetes
```

```csharp
using Crkw.Akasico.Client;

using AkasicoClient client = new(apiKey: Environment.GetEnvironmentVariable("AKASICO_KEY"));
BuiltAkasicQuery find = AkasicQueryBuilder.Find("PANEL").WhereEquals("titulo", "La cantera").Limit(10).Build();
AkasicoClientResponse answer = await client.ExecuteHttpAsync(find.Query, find.Parameters);
```

## Writing other queries

The examples build the query step by step. You can also write it yourself in [AKasic](language.md) and pass its values separately:

| | Query | Result |
|---|---|---|
| Python | `client.execute_http(query, {"t": "La cantera"})` | `["rows"]` |
| JavaScript | `await client.query(query, { t: "La cantera" })` | `.rows` |
| .NET | `await client.ExecuteHttpAsync(query, values)` | `.Rows` |

If the server cannot carry out the query, `ok` is false and `error` explains why. With an invalid key, or without the required level, Python and .NET throw an exception and JavaScript returns `ok` as false.

## A server on another computer

The connection must be encrypted: the connectors do not send the key unencrypted to another computer. Give the `https` address. If the certificate is signed by your own authority, pass its PEM file:

```python
client = AkasicoClient("https://datos.ejemplo.com:3500", tcp_host="datos.ejemplo.com",
                       api_key=os.environ["AKASICO_KEY"], ca_file="autoridad.pem")
```

In .NET the option is `caFile`. In JavaScript, Node.js reads it from the `NODE_EXTRA_CA_CERTS` variable. The certificate and the name are always checked, and there is no option to skip that.

## Arduino

The Arduino connector is in development and has not been tested on a board. The board will connect by USB to a computer, where a program will hold the key and let through only the queries you choose. That way the board never has the key.
