# fastify-orama

Add full-text search to Fastify with [Orama](https://oramasearch.com/).

[Search a quote](#example) · [Save it for later](#persistenceinfile) · [TypeScript](#typescript) · [Compatibility](#compatibility)

## Installation

In an empty directory with Node.js 20 or later, run:

```sh
npm install fastify@5 fastify-orama@4
```

## Usage

Register the plugin with a schema. Fastify exposes the index as `app.orama`.

### Example

Save this as `search.mjs`. It indexes one sentence and searches it through a Fastify route.

```js
import Fastify from 'fastify'
import { fastifyOrama } from 'fastify-orama'

const app = Fastify()

await app.register(fastifyOrama, {
  schema: { quote: 'string' }
})

await app.orama.insert({ quote: 'A cat sleeps on Enter.' })

app.get('/quotes/:query', async (request) => {
  const { hits } = await app.orama.search({ term: request.params.query })
  return hits.map(hit => hit.document.quote)
})

const response = await app.inject('/quotes/sleeps')
console.log(response.body)
await app.close()
```

```sh
node search.mjs
# ["A cat sleeps on Enter."]
```

Try `/quotes/volcano` instead. You should get `[]`.

`app.inject()` runs the request in process. To serve the route over HTTP, replace the last three lines with `await app.listen({ port: 3000 })` and open [localhost:3000/quotes/sleeps](http://localhost:3000/quotes/sleeps).

## Usage with data persistence

The first example starts with an empty index every time. To keep documents across runs, register a persistence adapter and call `await app.orama.persist()` after writing. Closing the app alone does not save the index.

### PersistenceInFile

Save this as `save.mjs` and run it twice in the same directory. The second run searches the saved index before writing anything.

```js
import Fastify from 'fastify'
import { fastifyOrama, PersistenceInFile } from 'fastify-orama'

const app = Fastify()

await app.register(fastifyOrama, {
  schema: { quote: 'string' },
  persistence: new PersistenceInFile({ filePath: './quotes.msp' })
})

const { hits } = await app.orama.search({ term: 'sleeps' })

if (hits.length === 0) {
  await app.orama.insert({ quote: 'A cat sleeps on Enter.' })
  await app.orama.persist()
  console.log('Saved.')
} else {
  console.log(hits[0].document.quote)
}

await app.close()
```

```sh
node save.mjs
# Saved.
node save.mjs
# A cat sleeps on Enter.
```

| Option | Default | Behavior |
| --- | --- | --- |
| `filePath` | `./orama.msp` | Read and write the index here. |
| `format` | `binary` | Use the same format to save and restore. |
| `mustExistOnStart` | `false` | Set to `true` to fail on a missing file instead of starting from a schema. |

If there is no file and you omit the schema, registration fails. If you use Orama plugins, check the [open report about restoring plugins](https://github.com/mateonunez/fastify-orama/issues/201) before relying on a snapshot.

### PersistenceInMemory

For tests, pass the JSON snapshot from one Fastify instance to the next.

```js
import Fastify from 'fastify'
import { fastifyOrama, PersistenceInMemory } from 'fastify-orama'

const first = Fastify()
await first.register(fastifyOrama, {
  schema: { quote: 'string' },
  persistence: new PersistenceInMemory()
})
await first.orama.insert({ quote: 'A cat sleeps on Enter.' })
const jsonIndex = await first.orama.persist()
await first.close()

const second = Fastify()
await second.register(fastifyOrama, {
  persistence: new PersistenceInMemory({ jsonIndex })
})
const { hits } = await second.orama.search({ term: 'sleeps' })
console.log(hits[0].document.quote)
await second.close()
```

### Custom persistence

Pass an object with two methods as `persistence`.

- `restore()` returns an Orama database or `null` to create one from the schema.
- `persist(db)` saves the database. Its return value becomes the result of `app.orama.persist()`.

See the [file](lib/persistence/in-file.js) and [memory](lib/persistence/in-memory.js) adapters for working implementations.

## Orama internals

Use `oramaInternals` directly when a utility needs no database.

```js
import { oramaInternals } from 'fastify-orama'

console.log(oramaInternals.uniqueId())
```

## TypeScript

Use `withOrama` to carry your schema into inserts and searches.

```ts
import Fastify from 'fastify'
import { fastifyOrama } from 'fastify-orama'

const app = Fastify()
const schema = { quote: 'string' } as const

await app.register(fastifyOrama, { schema })
const { orama } = app.withOrama<typeof schema>()

await orama.insert({ quote: 'A cat sleeps on Enter.' })
const { hits } = await orama.search({ term: 'sleeps' })
console.log(hits[0].document.quote)
await app.close()
```

Inside a Fastify plugin, call `withOrama<typeof schema>()` on the instance passed to the plugin after registering `fastify-orama` in its scope.

## Compatibility

| fastify-orama | Fastify | Orama |
| --- | --- | --- |
| `^4.0.0` | `5.x` | `^3.0.5` |
| `^3.0.0` | `^5.0.0` | `^3.0.0` |
| `^2.0.0` | `^5.0.0` | `^2.0.0` |
| `^1.0.0` | `^4.0.0` | `^2.0.0` |

## License

[MIT](LICENSE)
