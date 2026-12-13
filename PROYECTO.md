# ZuriHZ

<!-- El tracker. Fuente de verdad del ESTADO del proyecto. El detalle histórico vive en Engram. -->

> **Estado**: `activo`
> <!-- estado: idea | activo | pausado | completo | archivado -->
>
> **Prioridad**: `P2`
> <!-- prioridad: P0=ahora, P1=pronto, P2=después, P3=archivo -->
>
> **Categoría**: `produccion`
> <!-- categoría: produccion | en-desarrollo | desktop | experimentos | aprendizaje | proyectos-games | utilidades | Pruebas | archivados -->
>
> **Engram project tag**: `ZuriHZ` — debe coincidir con la etiqueta en Engram

| | |
|---|---|
| **Carpeta** | `G:\ProyectosWebsSDD\produccion\ZuriHZ` |
| **Repo** | `https://github.com/ZuriHZ/ZuriHZ` |
| **Deploy** | GitHub Profile README (main) |
| **Iniciado** | `2025-01-11` |
| **Último trabajo** | `2026-12-13` |

---

## 1. Idea

> Qué es esto y por qué existe. Dos o tres frases. Si no se puede explicar en esto, el proyecto no está definido todavía.

El README de perfil de GitHub es una landing: lo primero que ve alguien que entra a `github.com/ZuriHZ`. Existe para convertir visitas en contactos, no para acumular badges.

**Problema que resuelve**: un perfil sin jerarquía no comunica seniority ni criterio. Los repos sueltos no cuentan la historia.

**Para quién**: reclutadores técnicos, leads de equipo y devs que llegan desde un PR o un issue.

**Qué NO es** (alcance excluido a propósito): no es el portfolio (`hassamdev.vercel.app`), no es el blog, no es un CV. Acá se muestra stack por nivel, case studies resumidos y analytics. Nada de trofeos, streaks ni gráficos 3D.

---

## 2. Estado en una línea

> Lo único que lees si no tenés tiempo. Ej: "auto-updater estable en v1.2.5, falta firmar builds para Windows."

Rediseño v2: README, banner, capturas y snake listos; pendiente merge del PR.

---

## 3. Stack

| Capa | Elección | Por qué |
|---|---|---|
| Formato | Markdown + HTML inline | GitHub lo renderiza tal cual, sin build |
| Automatización | GitHub Actions | El snake se regenera solo, sin intervención |
| Badges | shields.io | Estables, cacheables y con `for-the-badge` |
| Iconos de stack | skillicons.dev | Una sola request para 12 iconos |
| Analytics | github-readme-stats (self-hosted en Vercel) | El servicio público rate-limitea; el propio responde |
| Snake | Platane/snk (`svg-only@v3`) + crazy-max/ghaction-github-pages@v4 | SVGs livianos publicados en la branch `output` |
| Imágenes | ffmpeg (crop, scale, WebP) | Está en PATH; ImageMagick/cwebp no |

---

## 4. Qué se hizo

> Log cronológico. **Nuevo arriba.** Una línea por entregable, no por commit.
> El detalle de cada punto vive en Engram (`project: ZuriHZ`).

- `2026-12-13` — **Auditoría + rediseño v2**: detectado activity graph en 402 (eliminado), README reescrito en 5 secciones, matriz de stack por nivel, banner WebP (1800px, 58KB), capturas WebP de 3 proyectos, workflow `snake.yml`, links canónicos corregidos y metadata de repos → Engram `#981`

---

## 5. Qué se va a hacer

> Lo que sigue. Escribilo ANTES de cerrar la sesión, es lo que te va a leer la próxima vez.

1. **[P0]** Mergear el PR de `feat/readme-v2` a `main` — alcance: README v2 visible en `github.com/ZuriHZ` (hecho = merge sin conflictos).
2. **[P1]** Correr el workflow Snake en `main` y verificar que `output/github-snake.svg` y `output/github-snake-dark.svg` respondan 200 — depende de P0.
3. **[P1]** Arreglar `twitter:creator` del portfolio: hoy dice `@zurihz`, el handle real es `@zuri_hz` — depende de P0.
4. **[P2]** Mejorar descripciones y topics de los repos públicos que aún no tienen metadata.
5. **[P2]** Pinear 4–6 repos a mano (la API no lo permite).

---

## 6. Tareas

> Checklist operable. Marcá `[x]` al terminar. Si algo queda `[ ]` para siempre, está mal puesto: o es P0/P1 de la sección 5, o no era tarea.

### Ahora
- [ ] Mergear PR `docs: redesign profile README`
- [ ] Correr el workflow Snake y verificar las URLs del branch `output`
- [ ] Pinear 4–6 repos desde la UI de GitHub

### Después
- [ ] Subir social preview del repo (solo por UI)
- [ ] Revisar que el banner se vea bien en mobile

### Hecho (movido desde "Ahora")
- [x] Eliminar el activity graph roto (402) — `2026-12-13`
- [x] Rediseñar el README con jerarquía por secciones — `2026-12-13`
- [x] Optimizar banner y capturas a WebP — `2026-12-13`
- [x] Agregar workflow de contribution snake — `2026-12-13`

---

## 7. Decisiones

> Solo las que constan. Formato corto: contexto → decisión → por qué. Si no tiene "por qué", no es una decisión, es un hecho.

### `2026-12-13` — Nombre público: Hassam Zuriel
- **Contexto**: el README anterior decía "Hassam Lagos"; LinkedIn y el portfolio dicen otra cosa.
- **Decisión**: usar **Hassam Zuriel** en todo el perfil.
- **Por qué**: coherencia entre portfolio, LinkedIn y GitHub. El nombre es la primera señal de credibilidad.
- **Alternativas descartadas**: mantener "Lagos" — contradice las otras propiedades del mismo dueño.
- **Afecta a**: `README.md`

### `2026-12-13` — Stack por nivel y categoría, no por badges
- **Contexto**: 15 badges planos no dicen nada sobre profundidad real.
- **Decisión**: tres tablas (Frontend, Backend, Herramientas) con filas Core / Muy usadas / Usadas / Probando.
- **Por qué**: comunica criterio y honestidad. Cualquiera lista 40 tecnologías; pocos dicen qué dominan.
- **Alternativas descartadas**: badges de shields por tecnología — ruido visual, cero información.
- **Afecta a**: `README.md`

### `2026-12-13` — Analytics self-hosted, sin activity graph ni trofeos
- **Contexto**: `github-readme-activity-graph.vercel.app` devuelve 402; los servicios públicos de stats rate-limitean.
- **Decisión**: usar `zurihz-stats.vercel.app` (github-readme-stats propio) + snake. Nada más.
- **Por qué**: si una imagen puede romperse, no va. El perfil no puede depender de un servicio que cobra o cae.
- **Alternativas descartadas**: trophies y streak stats — decorativos y frágiles.
- **Afecta a**: `README.md`, `.github/workflows/snake.yml`

---

## 8. Trampas y errores conocidos

> Lo que costó tiempo. Escribilo apenas te trabás, no cuando lo descubriste hace 3 semanas.

| Síntoma | Causa real | Solución |
|---|---|---|
| Imagen de actividad rota (402) | `github-readme-activity-graph.vercel.app` pasó a requerir pago | Eliminada; no volver a usarla |
| Cambios de README no se ven en el perfil | GitHub renderiza el profile README solo desde la branch default (`main`) | Mergear a `main` es obligatorio; no existe `develop` acá |
| Snake en 404 después del merge | El branch `output` lo crea el workflow en su primera corrida sobre `main` | Esperar la corrida o disparar `workflow_dispatch` |
| Líneas de blockquote colapsadas en una sola | Markdown dentro de `>` pierde los saltos | Usar listas o `<br/>` explícito |
| Colores de stats ignorados | El servicio usa `title_color`, `icon_color`, `text_color`, `bg_color` | Pasar hex sin `#` y `bg_color=00000000` para fondo transparente |

**No volver a hacer**:
- Poner badges de servicios públicos con límite de rate sin monitorearlos.
- Escribir bio y nombre distinto en cada plataforma.

---

## 9. Comandos

```bash
# Servir el README renderizado (preview)
gh api -X POST /markdown -f mode=gfm -f text="$(cat README.md)" > preview.html

# Chequear links del README (200 esperados; LinkedIn devuelve 999 a bots)
grep -oE 'https?://[^)"< ]+' README.md | sort -u

# Tamaños de imágenes
ls -lh images images/projects

# Banner: recorte + WebP
ffmpeg -y -i images/Zuribanner2.jpg -vf "crop=3555:1400:0:300,scale=1800:-1" -c:v libwebp -quality 82 images/banner.webp

# Capturas: escalar + WebP
ffmpeg -y -i input.png -vf "scale=1200:-1" -c:v libwebp -quality 82 images/projects/out.webp

# Disparar el snake sin esperar el cron
gh workflow run snake.yml --ref main
```

**Variables de entorno** (solo nombres, nunca valores): ninguna. El workflow usa `secrets.GITHUB_TOKEN` provisto por Actions.

---

## 10. Despliegue

> Solo si aplica. Si es web: dominio, proveedor, cómo se despliega, variables, migraciones.
> Si es desktop: cómo se firma, auto-updater, canal.

| | |
|---|---|
| Plataforma | GitHub (render del profile README) + branch `output` para las imágenes |
| Comando de deploy | `git push origin main` (el README) · `gh workflow run snake.yml` (las imágenes) |
| Variables secrets | `GITHUB_TOKEN` (automático en Actions) |
| Migraciones | No aplica |
| Rollback | `git revert <sha>` en `main`; el branch `output` se regenera solo |

---

## 11. Recursos

- Documentación oficial: [Managing your profile README](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme)
- Issues / PRs importantes: PR de rediseño v2 (`feat/readme-v2`)
- Referencia externa:
  - [Platane/snk](https://github.com/Platane/snk) — action del snake
  - [crazy-max/ghaction-github-pages](https://github.com/crazy-max/ghaction-github-pages) — publica el branch `output`
  - [github-readme-stats](https://github.com/anuraghazra/github-readme-stats) — self-hosted en `zurihz-stats.vercel.app`
  - [skillicons.dev](https://skillicons.dev) · [shields.io](https://shields.io)

---

## 12. Engram

```bash
engram search "ZuriHZ" --project "ZuriHZ"
```

- **Tag**: `ZuriHZ`
- **Última sesión**: `2026-12-13`
- **Observaciones**: `981`

> Si el `Tag` de arriba no coincide con el `Engram project tag` del header, algo se desincronizó. Re-sincronizá con `engram export` + revisar.
