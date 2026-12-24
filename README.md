# Mapa vivo de recursos

Mapa de entidades, grupos y servicios de apoyo en Camp de Tarragona, Barcelona, el conjunto del Estado y online. Empezó en la Escuela Voces en contracorriente (noviembre de 2026) y lo mantiene [Mareas, Lab de innovación social y digital](https://mareas.org).

**Ver el mapa:** <https://mareaslab.github.io/mapa-recursos/>

Con la colaboración de Calala Fondo de Mujeres y el Instituto de las Mujeres del Ministerio de Igualdad de España.

## Verlo en el ordenador

Es una página estática: no hay que instalar ni compilar nada. Hace falta un servidor local, porque al abrir `index.html` con doble clic el navegador no carga los datos.

```bash
python3 -m http.server 8000
```

Después, abrir <http://localhost:8000>.

## Archivos

| Ruta | Contenido |
| --- | --- |
| `index.html` | La página completa: estructura, estilos, textos (es/ca/en) y código |
| `data/recursos.json` | Los recursos. Es lo único que hay que tocar para añadir o corregir uno |
| `data/base-cat.json` | Mapa base, para cuando no carga OpenStreetMap |
| `img/` | Logos de las entidades colaboradoras |
| `fonts/`, `vendor/` | Tipografías, Leaflet 1.9.4 y Leaflet.markercluster 1.5.3 (agrupa los puntos cercanos) |

## Añadir o corregir un recurso

1. Comprobar el contacto en la web oficial de la entidad.
2. Editar su ficha en `recursos`, dentro de `data/recursos.json`. Hay que poner la `fuente` y la fecha en `comprobado`.
3. Si es nuevo, sumar su `id` en `necesidades` (los botones «¿Qué necesitas?») y en `busqueda` (las palabras del buscador).
4. Actualizar la fecha de `actualizado`.

No cambies el `id` de un recurso ya publicado: rompería los enlaces y las listas que la gente haya compartido.

## Antes de subir un cambio

- **Solo datos públicos.** Nada de perfiles personales, frases de participantes ni fichas pendientes de confirmar sin permiso por escrito.
- Nunca se publican direcciones de viviendas ni de servicios de acogida.
- Los logos de Calala y del Instituto de las Mujeres van siempre juntos y sin modificar.

## Créditos

- Mapa creado en colectivo por participantes de la Escuela Voces en contracorriente y la comunidad de Mareas.
- Mapa base: © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright).
- [Leaflet](https://leafletjs.com) (BSD-2-Clause) y [Leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster) (MIT). Tipografías Unbounded, Source Serif 4 y Space Mono (SIL OFL; las licencias están en `fonts/`).
- Los logos pertenecen a sus entidades.
