# CampusIA Biotecnología y Bioingeniería

Catálogo de apps de aprendizaje para el **Máster Universitario en Biotecnología y Bioingeniería** de la Universidad Miguel Hernández de Elche: una app por asignatura, a partir de su guía docente.

Es una iniciativa de innovación docente, no la web oficial del máster ([ficha de la UMH](https://www.umh.es/contenido/Estudios/:tit_m_235/datos_es.html), [web del máster](https://master-biotecnologia-bioingenieria.umh.es/)).

Las apps son para aprender, con experimentos simulados y datos ficticios. No sustituyen a los protocolos del laboratorio, a la formación en seguridad y bioseguridad ni al comité de ética.

## Organización

- Cada app tendrá su repositorio, `umh<código>` (por ejemplo `umh3615`), y se publicará en `https://campusia-biotecnologia-bioingenieria.github.io/umh<código>/`.
- Cada app es un solo HTML, en español (por defecto), inglés y portugués. Funciona sin clave de IA; la clave del estudiante activa un tutor estructurado según Kestin et al. (2025), [doi:10.1038/s41598-025-97652-6](https://doi.org/10.1038/s41598-025-97652-6).

## Actualizar el portal

`index.html` se genera; no se edita a mano.

```bash
python3 herramientas/build_portal.py
```

| Fichero de `datos/` | Contenido |
|---|---|
| `asignaturas.json` | Código UMH, grupo (`comun`, `opt1`, `opt2`, `tfm`), módulo, ECTS y nombre en es/en/pt |
| `profesorado.csv` | Profesorado de la ficha UMH 2026-27, rol, ORCID y su identificador de persona en la UMH |
| `publicadas.json` | Por app publicada: `url`, `repo`, `doi`, `version`, `anio`, `desc` y `titulo` (es/en/pt) y, si no firma todo el profesorado, `autores` (lista de apellidos) |

Mientras una app no está publicada, la tarjeta muestra al profesorado como profesorado, no como autor.

`fuentes/` guarda las fichas de la UMH descargadas (titulación, curso y las 18 asignaturas, en ES y EN) de las que salen estos datos.

## Criterios de los datos

- Asignaturas, códigos, ECTS, semestre y profesorado proceden de las fichas de la UMH del curso 2026-27: 2 obligatorias del módulo común (12 ECTS), 15 optativas de 3 ECTS (se eligen 6) y el TFM (30 ECTS). La web del máster habla todavía de 12 optativas; aquí se siguen las fichas.
- Las fichas dan los nombres en mayúsculas y a menudo sin tildes. Se han normalizado (mayúsculas iniciales, tildes habituales, partículas en minúscula); cada persona debe confirmar su grafía al aceptar la coautoría.
- ORCID: búsqueda en la API pública de ORCID (dic 2026). La búsqueda distingue tildes, así que se prueba cada nombre con y sin ellas. Se acepta una coincidencia única de nombre y apellidos con afiliación UMH, o con publicaciones del campo de la asignatura; la columna `confianza_orcid` indica el criterio. Solo se muestra un ORCID verificado; el resto figura como «sin verificar» (con el candidato, si lo hay) en `profesorado.csv`.
- No se incluye a quien la ficha marca como no vigente.

## Licencia

MIT. Véase [LICENSE](LICENSE).
