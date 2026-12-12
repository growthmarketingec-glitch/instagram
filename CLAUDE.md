# Proyecto de Instagram

## Al empezar cada sesión

Las skills `ig-*` (en `.claude/skills/`) buscan sus archivos en `~/.claude/instagram/`.
Antes de cualquier otra cosa, ejecutá:

```bash
ln -sfn "$PWD/instagram" ~/.claude/instagram
```

Así `voice.md`, `log.md`, `plan.md` y `swipe.md` quedan dentro de este repo.

## Después de aprobar un reel o un plan

Cuando el usuario apruebe un reel o un plan, hacé commit de los cambios en `instagram/` y push a `main`.

## Nunca publicar

Nunca publiques nada en Instagram: ni posts, ni reels, ni stories, ni comentarios, ni DMs.
Las skills producen borradores; el usuario los graba y los publica.
