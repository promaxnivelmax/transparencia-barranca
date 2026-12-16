# Transparencia Barranca

Sitio web informativo que consulta y presenta datos públicos de contratación y gobernanza relacionados con Barrancabermeja.

## Funciones implementadas

- Presentación de datos municipales y de contratación.
- Actualización periódica de datos mediante GitHub Actions.
- Visualización de candidatos, secretarías y resúmenes.
- Actualización automatizada desde fuentes públicas configuradas en el código.

## Tecnologías

| Área | Tecnología |
|---|---|
| Interfaz | HTML, CSS y JavaScript |
| Automatización | Node.js y GitHub Actions |
| Datos | Archivos JSON versionados |

## Actualización de datos

El workflow `.github/workflows/actualizar-datos.yml` ejecuta el script `scripts/actualizar-datos.mjs` y guarda los cambios generados en `datos/`.

## Ejecución local

```bash
node scripts/actualizar-datos.mjs
```

## Estado

Proyecto activo con actualización diaria configurada. El contenido debe revisarse para confirmar vigencia y procedencia de las fuentes públicas.

## Autoría

Iván Rodríguez
