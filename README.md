# Mis pendientes

Aplicación web personal para organizar tareas, ideas y metas.

## Funciones
- Vistas de día, semana y mes.
- Filtros por Sinergia, Personal, Arte y Vida.
- Creación, edición de fecha, finalización y eliminación de tareas.
- Banco de ideas y programación de ideas como tareas.
- Metas de largo y mediano plazo con acciones y progreso.
- Indicadores de pendientes y avance semanal.
- Diseño adaptable a móvil y escritorio, con tema claro/oscuro.

## Publicación
El sitio se publica automáticamente en GitHub Pages cada vez que se actualiza la rama `main`, mediante GitHub Actions.

## Almacenamiento
Esta versión funciona sin servicios externos y guarda la información en `localStorage` del navegador. Por eso, los datos permanecen en el mismo navegador y dispositivo; no se sincronizan automáticamente entre dispositivos ni entre navegadores. Borra los datos del navegador solo si tienes una copia de seguridad.

## Desarrollo
Es una web estática: abre `index.html` en un navegador o sirve la carpeta con cualquier servidor estático.

Actualización de publicación: se vuelve a ejecutar el despliegue tras habilitar GitHub Pages.
