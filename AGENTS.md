# AGENTS.md — 01-patrones

Ejemplos de patrones de diseño en TypeScript ejecutados con Deno.

## Stack

- TypeScript
- Deno

## Comandos

| Comando | Uso |
|---|---|
| `deno run -A 01-creacionales/01-builder.ts` | Ejecutar un patrón |

## Estructura

| Ruta | Contenido |
|---|---|
| `01-creacionales/` | builder, factory, abstract factory, prototype, singleton... |
| `02-estructurales/` | adapter, bridge, composite, decorator, facade, flyweight, proxy |
| `03-comportamiento/` | chain, command, iterator, mediator, memento, observer, state, strategy, template, visitor |
| `helpers/` | Colores y sleep |

## Arquitectura

- Cada archivo es autocontenido; `N.2-*.ts` suele ser la práctica del patrón `N`.

## Convenciones

- Imports con extensión `.ts`.
- Se puede usar Bun en lugar de Deno.

Más detalle en [README.md](./README.md).
