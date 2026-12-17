# Arquitectos del Futuro · Programa de 20 horas

Sitio estático de una página. No requiere build ni dependencias.

## Subir a Vercel

**Opción A — arrastrar la carpeta**
1. Entrar a vercel.com/new
2. Arrastrar esta carpeta completa (no solo el index.html)
3. Deploy

**Opción B — desde GitHub**
1. Subir esta carpeta a un repositorio
2. En Vercel: Add New → Project → importar el repo
3. Framework Preset: *Other*. Sin build command ni output directory.

## Contenido

- `index.html` — la página completa, con todos los estilos incorporados
- `fonts/` — Space Grotesk, Newsreader y JetBrains Mono en woff2 (140 KB)
- `vercel.json` — cache de fuentes y cabeceras de seguridad

Las tipografías están alojadas en el propio sitio, así que no depende de
Google Fonts ni de ningún CDN externo.

## Editar

Todo el contenido está en `index.html` como HTML plano. Para cambiar un
bloque del temario, buscar `<!-- BLOQUE 0X -->` y editar los `.item`.
