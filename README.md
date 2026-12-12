# Proyecto de Instagram

Espacio de trabajo para crear contenido de Instagram con Claude Code.

## Crédito

Las skills de `.claude/skills/ig-*` y la plantilla `instagram/voice.md` vienen de
[Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill)
(commit `d03c56bb598be770c60b201f94237e5d1a4268a6`), de Jake Schincariol,
publicado bajo licencia MIT. Ver [LICENSE](LICENSE).

## Estructura

- `.claude/skills/ig-*` — las skills (reel, caption, carousel, story, plan, audit, etc.).
- `instagram/voice.md` — tu perfil de voz. Completalo primero: todas las skills lo leen.
- `instagram/log.md` — historial de reels aprobados.
- `CLAUDE.md` — instrucciones para Claude en cada sesión.

## Uso

1. Al abrir una sesión, enlazá la carpeta (Claude lo hace solo, según `CLAUDE.md`):

   ```bash
   ln -sfn "$PWD/instagram" ~/.claude/instagram
   ```

2. Pedí un reel:

   ```
   /ig-reel <idea>
   ```

   Ejemplo: `/ig-reel bajamos el tiempo de propuestas de 5 horas a 20 minutos con una plantilla`

   Devuelve hooks puntuados, el guion hablado, el texto en pantalla y una hoja de
   tiempos. Al responder "yes", se agrega al historial en `instagram/log.md`.

Nada se publica en Instagram: vos grabás y publicás.
