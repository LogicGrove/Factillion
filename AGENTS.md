# Factillion

Status: proyecto iniciado. Repo con `index.html` único (HTML/CSS/JS), `.gitignore` (Rust), `LICENSE` (GPL v3), `README.md` (una línea). `idea.md` (untracked) es el spec del producto.

## Proyecto (de idea.md)
Web en un solo archivo `index.html`, para móvil. Juego True/Lie de 1 o 2 jugadores. Al empezar se elige cantidad de jugadores. Sale una afirmación; se elige Verdad o Mentira. Pantalla verde si acierta, roja si falla, con explicación. 2 jugadores: se turnan con "Pásale el móvil al otro jugador". Final: marcador, título según aciertos, botón de revancha. Sin imágenes externas. Usar solo datos verificables, nunca inventar afirmaciones.

## Stack (v1)
- `index.html` único: HTML5 + CSS + JS vanilla, mobile-first.
- Despliegue: GitHub Pages (sitio estático). Rust no aplicado en v1: Pages no ejecuta Rust en servidor y un single-file no lo requiere. Preferencia de idea.md (Rust) registrada como decisión pendiente, no aplicada.
- No hay `Cargo.toml`, `package.json`, `Makefile` ni CI.

## Comandos exactos
- Ver local: `python -m http.server 8765` → abrir `http://localhost:8765/index.html`
- Desplegar: subir `index.html` a rama `main`, habilitar GitHub Pages en Settings → Pages (source: main / root).
- No hay tests ni lint todavía.

## Gotchas
- `.gitignore` es Rust-target oriented (`target/`, `debug`, `*.pdb`) pero la app es HTML/JS — reconciliar al elegir tooling.
- GPL v3: cualquier código agregado hereda copyleft; no agregar dependencias ni snippets propietarios sin verificar compatibilidad.
- No inventar afirmaciones: solo datos verificables en `STATEMENTS`.

## Flujo cuando se agregue código
1. Escribir/modificar `index.html` (único archivo).
2. `python -m http.server` → verificar en móvil.
3. Subir a `main` → GitHub Pages.
4. Luego agregar tests/lint y actualizar este archivo si aparecen.