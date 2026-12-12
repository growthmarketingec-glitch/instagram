---
name: nuevo-cliente
description: >-
  Da de alta un cliente nuevo de la agencia: crea su carpeta en clientes/, carga
  su marca en voice.md, lo deja como cliente activo y lo guarda en GitHub. Usar
  cuando el usuario dice "nuevo cliente", "agregá un cliente", "tengo una marca
  nueva", "crear proyecto para X".
---

# nuevo-cliente

1. **Nombre.** Si el usuario no lo dio, preguntá el nombre de la marca. Armá el
   nombre de carpeta en minúsculas, sin tildes ni espacios (ej: "Panadería Sol"
   → `panaderia-sol`). Si `clientes/<carpeta>` ya existe, avisá y no lo pises.
2. **Copiá la plantilla:** `cp -r plantilla clientes/<carpeta>`.
3. **Cargá la marca.** Hacé UNA sola pregunta con todo junto, en lenguaje simple:
   - a qué se dedica el negocio y qué vende
   - a quién le habla (lo más concreto posible)
   - cuenta de Instagram
   - cómo habla la marca (formal, cercana, divertida...), palabras que usa y que nunca usaría
   - números o resultados reales que se puedan decir
   - temas prohibidos o cosas que no se pueden prometer
   - ideas que ya tenga para contenido
   Si pega posts o captions de la marca, inferí la voz de ahí. Completá
   `clientes/<carpeta>/voice.md` con lo que respondió (en el idioma del cliente);
   lo que no sepas dejalo vacío, nunca lo inventes. Las ideas van a `ideas.md`.
4. **Activalo:** `ln -sfn "$PWD/clientes/<carpeta>" ~/.claude/instagram`.
5. **Guardalo:** `git add clientes/<carpeta>`, commit "Nuevo cliente: <Marca>" y
   `git push origin main`.
6. Confirmá en dos líneas: cliente creado y activo, y qué puede pedir ahora
   (`/ig-reel <idea>`, `/ig-plan`, `/ig-caption`...).
