# Labels para triage automático de issues

Este es el set fijo de labels que usa `.github/workflows/claude-issue-triage.yml`
para clasificar issues automáticamente. El workflow **solo** puede elegir labels
de esta lista — no crea labels nuevos.

Las categorías **Área** se corresponden con las piezas de arquitectura descritas
en `CLAUDE.md` (game loop, colisión/render, input, scoring).

| Categoría  | Labels                                                                                   |
| ---------- | ----------------------------------------------------------------------------------------- |
| Tipo       | `bug`, `feature`, `enhancement`, `docs`, `question`, `refactor`                            |
| Área       | `area:gameplay`, `area:rendering`, `area:input`, `area:scoring`, `area:ui`, `area:build`   |
| Prioridad  | `priority:high`, `priority:medium`, `priority:low`                                        |
| Tamaño     | `size:S`, `size:M`, `size:L`                                                              |
| Estado     | `needs-info`                                                                               |

## Crear los labels en el repo (ejecutar una sola vez)

```bash
# Tipo
gh label create "bug"          --color d73a4a --description "Algo no funciona como debería" --force
gh label create "feature"      --color a2eeef --description "Nueva funcionalidad" --force
gh label create "enhancement"  --color a2eeef --description "Mejora sobre algo existente" --force
gh label create "docs"         --color 0075ca --description "Documentación" --force
gh label create "question"     --color d876e3 --description "Pregunta o duda" --force
gh label create "refactor"     --color fbca04 --description "Reestructuración de código sin cambiar comportamiento" --force

# Área
gh label create "area:gameplay"  --color 5319e7 --description "Loop de juego, piezas, colisión, locking, líneas" --force
gh label create "area:rendering" --color 5319e7 --description "Canvas / draw / drawNext" --force
gh label create "area:input"     --color 5319e7 --description "Teclado / controles" --force
gh label create "area:scoring"   --color 5319e7 --description "Puntaje, niveles, dropInterval" --force
gh label create "area:ui"        --color 5319e7 --description "HTML/CSS, layout, elementos de interfaz" --force
gh label create "area:build"     --color 5319e7 --description "Workflows, tooling, no relacionado al juego en sí" --force

# Prioridad
gh label create "priority:high"   --color b60205 --description "Bloqueante o rompe el juego" --force
gh label create "priority:medium" --color d93f0b --description "Importante pero no bloqueante" --force
gh label create "priority:low"    --color 0e8a16 --description "Cosmético o menor" --force

# Tamaño
gh label create "size:S" --color c5def5 --description "Cambio pequeño, pocas líneas" --force
gh label create "size:M" --color c5def5 --description "Cambio moderado, una función o pocas" --force
gh label create "size:L" --color c5def5 --description "Cambio grande, varias funciones/archivos" --force

# Estado
gh label create "needs-info" --color eeeeee --description "Falta información para poder diagnosticar" --force
```

Verificar con:

```bash
gh label list
```
