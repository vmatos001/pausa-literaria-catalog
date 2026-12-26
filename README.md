# Pausa Literaria — Catálogo

Catálogo público de libros y frases que alimenta automáticamente a **Pausa Literaria TV** (Android TV y Fire TV Stick).

- **`source: "biblioteca"`** — Libros de tu servidor OPDS con portadas optimizadas en `covers/`.
- **`source: "descubrir"`** — Recomendaciones nuevas de **Open Library Trending** (año / histórico) con portadas verificadas.

## Cómo editar o agregar un libro

Edita `books.json` directamente desde GitHub:

```json
{
  "id": "libro-nuevo",
  "title": "Título del libro",
  "author": "Autor",
  "category": "Ficción",
  "source": "descubrir",
  "hook": "Frase atractiva que invite a empezar a leer este libro hoy.",
  "coverUrl": "https://covers.openlibrary.org/b/id/123456-L.jpg"
}
```

Los televisores descargan los cambios automáticamente cada 6 horas o al pulsar **Actualizar catálogo** en Ajustes.
