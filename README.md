# Pausa Literaria — Catálogo

Catálogo público de libros y frases que alimenta automáticamente a **Pausa Literaria TV** (Android TV y Fire TV Stick).

## Cómo editar o agregar un libro

Edita el archivo `books.json` directamente desde GitHub:

```json
{
  "id": "libro-nuevo",
  "title": "Título del libro",
  "author": "Autor",
  "category": "Ficción",
  "hook": "Frase atractiva que invite a empezar a leer este libro hoy.",
  "coverUrl": "https://ejemplo.com/portada.jpg"
}
```

- Puedes usar cualquier URL pública en `coverUrl` (`https://...`), o subir una imagen en `covers/` y poner `"coverPath": "covers/mi-portada.jpg"`.
- Los televisores descargan los cambios automáticamente cada 6 horas o al pulsar **Actualizar catálogo** en Ajustes.
