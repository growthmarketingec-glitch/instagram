# Proyecto de Instagram

Espacio de trabajo para crear contenido de Instagram con Claude Code.

## Crédito

Las skills de `.claude/skills/ig-*` y la plantilla `plantilla/voice.md` vienen de
[Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill)
(commit `d03c56bb598be770c60b201f94237e5d1a4268a6`), de Jake Schincariol,
publicado bajo licencia MIT. Ver [LICENSE](LICENSE).

## Estructura

- `clientes/<marca>/`: una carpeta por cliente (marca en `voice.md`, `ideas.md`, `log.md`, planes).
- `plantilla/`: lo que se copia al crear un cliente.
- `.claude/skills/`: las skills `ig-*`, más `/nuevo-cliente` y `/cliente`.
- `CLAUDE.md`: instrucciones para Claude en cada sesión.

## Uso

1. Abrí una sesión de Claude Code en la nube con este repo.
2. Cliente nuevo: `/nuevo-cliente Panadería Sol`. Claude te pregunta por la marca y la guarda.
3. Elegir cliente: `/cliente Panadería Sol` (o simplemente nombralo).
4. Pedí contenido: `/ig-reel <idea>`, `/ig-plan`, `/ig-caption`, `/ig-carousel`, `/ig-story`...

Claude guarda todo en GitHub solo. Nada se publica en Instagram: vos grabás y publicás.
