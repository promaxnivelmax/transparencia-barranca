# Transparencia Barrancabermeja

Observatorio ciudadano de la contratación pública de Barrancabermeja con datos abiertos de SECOP I y SECOP II. Iniciativa independiente creada por Iván Rodríguez; no es una página oficial.

- **Dirección:** https://transparencia-barranca.vercel.app
- **Publicado en:** Vercel, proyecto `transparencia-barranca`
- **Estado:** en uso, se actualiza solo todos los días

## Qué hace

- Busca contratos por nombre, cédula, NIT o número de contrato en SECOP I y II.
- Muestra indicadores, gráficos y alertas para revisar (contratación directa grande, concentración en pocos contratistas).
- Resume la contratación por entidad, por secretaría de la Alcaldía y por contratista.
- Cruza candidatos de las elecciones de 2019 (Cuentas Claras) con contratos del Distrito.
- Trae un mapa de puestos de votación y cifras de Barranca (Sisbén, desempeño municipal, empresas).

## Qué hay aquí

| Archivo o carpeta | Para qué sirve |
|---|---|
| `index.html`, `app.js`, `estilos.css` | La página y su diseño |
| `datos/` | Resúmenes ya calculados para que la página cargue rápido |
| `scripts/actualizar-datos.mjs` | Programa que baja los datos de SECOP y arma los resúmenes |
| `.github/workflows/actualizar-datos.yml` | Tarea automática de GitHub que corre ese programa cada día |

## Herramientas

- Datos abiertos de datos.gov.co (SECOP II contratos, SECOP integrado, procesos, Cuentas Claras, Divipole, DNP, Cámara de Comercio)
- GitHub Actions para la actualización diaria
- Chart.js para los gráficos y Leaflet con OpenStreetMap para el mapa
- Vercel para publicar

## Cómo se actualiza

Todos los días a las 5:17 a. m. (hora de Colombia) GitHub corre el programa de actualización. Si hay datos nuevos, los guarda en `datos/` y Vercel publica la página otra vez.

Hecho con Claude.
