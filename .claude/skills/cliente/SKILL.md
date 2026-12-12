---
name: cliente
description: >-
  Elige o cambia el cliente activo de la agencia, para que las skills ig-*
  trabajen con su marca. Usar cuando el usuario dice "cliente", "cambiar de
  cliente", "trabajemos con X", "¿qué clientes tengo?", o nombra una marca
  distinta de la activa.
---

# cliente

1. Listá las carpetas de `clientes/` (sin el README). Si no hay ninguna,
   ofrecé `/nuevo-cliente`.
2. Mostrá cuál está activo ahora: `readlink ~/.claude/instagram`.
3. Si el usuario nombró un cliente, buscá la carpeta que coincida (sin importar
   mayúsculas ni tildes). Si no nombró ninguno, preguntá con cuál trabajar.
4. Activalo: `ln -sfn "$PWD/clientes/<carpeta>" ~/.claude/instagram`.
5. Confirmá en una línea: "Trabajando con <Marca>". Si su `voice.md` está casi
   vacío, avisá que conviene completarlo antes del primer reel.
