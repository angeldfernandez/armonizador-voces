# Armonizador de voces

App web para el celular: grabas o subes una melodía cantada, eliges la tonalidad y genera otras voces dentro de la escala (2da, 3ra, 4ta, 5ta, 6ta y octava, arriba o abajo).

## Cómo funciona

- **Detección de notas:** algoritmo YIN sobre el audio, con filtro de mediana.
- **Tonalidad:** se sugiere con perfiles de Krumhansl y se puede cambiar (mayor, menor natural, menor armónica, dórico, mixolidio).
- **Voces:** cada nota se ajusta a la escala y se mueve por grados diatónicos (en Do mayor, la 3ra de Re es Fa).
- **Sonido:** tu propia voz transpuesta con TD-PSOLA (conserva el timbre) o un sintetizador guía.
- **Exportación:** WAV estéreo.

Todo corre en el navegador, en un solo archivo `index.html`, sin servidor ni dependencias.

## Usarlo

Abre `index.html` desde una dirección **https** (por ejemplo GitHub Pages) para poder grabar con el micrófono. En cualquier caso puedes subir una grabación en M4A, MP3 o WAV.
