# 01-patrones

Ejemplos de patrones de diseño en TypeScript ejecutados con Deno.

## Stack

- TypeScript
- Deno

## Arquitectura

- Cada archivo es autocontenido; `N.2-*.ts` suele ser la práctica del patrón `N`.

### Estructura

| Ruta | Contenido |
|---|---|
| `01-creacionales/` | builder, factory, abstract factory, prototype, singleton... |
| `02-estructurales/` | adapter, bridge, composite, decorator, facade, flyweight, proxy |
| `03-comportamiento/` | chain, command, iterator, mediator, memento, observer, state, strategy, template, visitor |
| `helpers/` | Colores y sleep |

## Puesta en marcha

- Ejecutar un patrón: `deno run -A 01-creacionales/01-builder.ts`

## Extras

- Fuentes recomendadas: https://gist.github.com/Klerith/f7f558766cb9ad8f36e471cceb5dd910
