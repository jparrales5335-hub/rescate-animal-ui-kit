# Rescate Animal — UI Kit

Biblioteca de componentes visuales reutilizables para un sistema de control de rescates y adopciones animales. Desarrollada con **HTML5 y CSS3 puro**, sin frameworks CSS.

## Archivos

- `index.html`: página de demostración de los componentes.
- `style.css`: variables, estilos, estados interactivos y reglas adaptables.
- `README.md`: guía de uso.

## Cómo ejecutar

1. Descarga o clona este repositorio.
2. Abre la carpeta del proyecto en Visual Studio Code.
3. Abre `index.html` en el navegador (también puedes usar la extensión Live Server).
4. Comprueba la vista en escritorio y reduce el ancho para revisar el diseño móvil.

## Componentes disponibles

### Variables del Design System

Las variables globales están definidas en `:root` en `style.css`. Por ejemplo:

```css
:root {
  --color-primary: #7047c8;
  --color-secondary: #18a9b8;
  --color-success: #23865b;
  --color-error: #c84353;
  --color-warning: #d58a19;
}
```

Para cambiar la identidad visual, modifica estos valores y los componentes que los utilizan se actualizarán.

### Botones

Utiliza la clase base `.button` junto con una variante:

```html
<button class="button button-primary">Guardar</button>
<button class="button button-secondary">Ver detalles</button>
<button class="button button-danger">Eliminar</button>
```

Los botones incluyen estados `:hover` y `:focus-visible`.

### Formularios

Asigna la clase `.form-field` a una etiqueta que contenga un `input` o `select`:

```html
<label class="form-field">
  Nombre del animal
  <input type="text" placeholder="Ej. Luna">
</label>
```

Los campos tienen estilos de foco para facilitar la navegación y reconocer el elemento activo.

### Tarjetas

La clase `.animal-card` define el contenedor. Dentro se pueden reutilizar `.animal-visual`, `.animal-info`, `.animal-title` y `.animal-description`. Cambia el contenido para mostrar otro animal.

### Badges

Combina `.badge` con una variante según la urgencia o el estado:

```html
<span class="badge badge-high">Urgencia alta</span>
<span class="badge badge-medium">Urgencia media</span>
<span class="badge badge-low">Urgencia baja</span>
<span class="badge badge-success">Adoptado</span>
```

## Accesibilidad y diseño adaptable

- Se utiliza `lang="es"`, etiquetas semánticas y textos descriptivos.
- Los controles tienen estados de foco visibles.
- Los colores se gestionan mediante variables CSS.
- `box-sizing: border-box` se aplica globalmente.
- Las media queries adaptan las columnas y la navegación a pantallas pequeñas.
- Se respeta la preferencia del sistema para reducir movimiento.

## Tecnologías

- HTML5
- CSS3
- Git y GitHub para el control de versiones


