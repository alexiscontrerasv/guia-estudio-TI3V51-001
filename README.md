# Guía de estudio — TI3V51-001

Repositorio con una **guía HTML autocontenida** para repaso de *Arquitectura y almacenamiento de datos* (Data Warehouse, OLTP/OLAP, calidad de datos, DW / Data Mart / Data Lake, modelado dimensional, SQL de laboratorio).

La versión publicada se gestiona según el [CHANGELOG.md](CHANGELOG.md); la release estable actual es **1.0.0**.

## Contenido de la guía

| Sección | Tema |
|--------|------|
| 01 | ¿Qué es un Data Warehouse? |
| 02 | OLTP vs OLAP |
| 03 | Calidad e integridad de datos |
| 04 | DW, Data Mart y Data Lake |
| 05 | Modelado dimensional (estrella, copo de nieve, constelación) |
| 06 | SQL del laboratorio |
| 07 | Preguntas de práctica (interactivo) |
| 08 | Tarjetas de memoria (interactivo) |

El índice usa **enlaces internos** (`#s1` … `#s8`) para saltar a cada bloque.

## Cómo usarla

- **Sin servidor:** abre `index.html` en un navegador reciente (Chrome, Edge, Firefox o Safari).
- **Con servidor local (opcional):** sirve la carpeta del proyecto con cualquier servidor estático para evitar restricciones de algunos entornos al abrir archivos locales.

No hay dependencias npm ni build; solo HTML, CSS embebido y JavaScript ligero en el mismo archivo.

## Estructura del proyecto

```
.
├── index.html      # Guía completa (estilos + marcado + scripts)
├── README.md       # Este archivo
└── CHANGELOG.md    # Historial de versiones
```

## Requisitos

- Navegador con soporte razonable de HTML5, CSS Grid y JavaScript ES5+.

## Licencia y contexto académico

Material orientado al curso **TI3V51-001** en INACAP (*Arquitectura de Datos*). Ajusta autores o licencia aquí si el ramo o la institución lo exigen.
