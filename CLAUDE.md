# Agencia de marketing: Instagram por cliente

El usuario es nuevo en GitHub: no le pidas que use git ni GitHub. Vos guardás todo.
Hablale en español simple.

## Estructura

- `clientes/<marca>/`: una carpeta por cliente con `voice.md` (la marca), `ideas.md`,
  `log.md`, y `plan.md` / `swipe.md` cuando existan.
- `plantilla/`: lo que se copia al crear un cliente.
- `.claude/skills/`: `ig-*` (contenido), `nuevo-cliente` y `cliente`.

## Al empezar cada sesión

Las skills `ig-*` leen y escriben en `~/.claude/instagram/`, que tiene que apuntar
al cliente activo. Antes de cualquier tarea de contenido:

1. Si el usuario ya nombró un cliente, activalo:
   `ln -sfn "$PWD/clientes/<carpeta>" ~/.claude/instagram`
2. Si no, listá los clientes de `clientes/` y preguntá con cuál trabajar
   (o ofrecé `/nuevo-cliente` si no hay ninguno).

Nunca trabajes contenido sin un cliente activo, y nunca mezcles datos de un
cliente en otro. Si el usuario nombra otra marca, cambiá de cliente primero.

## Ideas

Si el usuario pide contenido "de las ideas" o no trae idea, leé `ideas.md` del
cliente activo y proponé de ahí. Al usar una idea, marcala con [x].

## Guardar

Después de aprobar un reel o un plan, o de crear o editar un cliente: commit de
los cambios en `clientes/` y `git push origin main`.

## Nunca publicar

Nunca publiques nada en Instagram: ni posts, ni reels, ni stories, ni comentarios,
ni DMs. Las skills producen borradores; el usuario los graba y los publica.
