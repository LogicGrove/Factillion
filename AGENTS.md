# Factillion

## Proyecto

- Factillion es un juego de Verdad o Mentira para móvil. Lee `idea.md` para conocer la idea original.
- El modo individual usa 15 afirmaciones. En el duelo se alternan siete turnos por jugador.
- En grupo juegan de 3 a 30 personas en el mismo móvil. En cada ronda cambia el autor. Los demás responden en privado y los votos se revelan juntos. El filtro de palabras funciona en el navegador.
- En `STATEMENTS`, añade solo afirmaciones verificables con explicación y enlace a su fuente. Las afirmaciones escritas en grupo se atribuyen a su autor.

## Stack (v1)
- `index.html` único: HTML5 + CSS + JS vanilla, mobile-first.
- Despliegue estático en GitHub Pages desde `main`. El uso de Rust mediante WebAssembly queda como decisión pendiente en `idea.md`.
- No hay `Cargo.toml`, `package.json`, `Makefile` ni CI.

## Comandos exactos
- Ver local: `python -m http.server 8765` → abrir `http://localhost:8765/index.html`
- Desplegar: subir `index.html` a rama `main`, habilitar GitHub Pages en Settings → Pages (source: main / root).
- No hay tests ni lint todavía.

## Gotchas
- `.gitignore` es Rust-target oriented (`target/`, `debug`, `*.pdb`) pero la app es HTML/JS — reconciliar al elegir tooling.
- GPL v3: cualquier código agregado hereda copyleft; no agregar dependencias ni snippets propietarios sin verificar compatibilidad.

## Flujo cuando se agregue código
1. Escribir/modificar `index.html` (único archivo).
2. `python -m http.server` → verificar en móvil.
3. Subir a `main` → GitHub Pages.
4. Luego agregar tests/lint y actualizar este archivo si aparecen.
