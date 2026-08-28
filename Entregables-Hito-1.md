# Hito 1: Prototipo Navegable StyleNow [29/08/2026]

Esta página detalla el estado actual, la arquitectura de navegación y las pantallas implementadas para la entrega del **Hito 1** de la aplicación web de **StyleNow**. 

El prototipo web ha sido construido utilizando **html**, **css** y **javaScript**, este último permitiendo un primer acercamiento a la definición de componentes dentro del proyecto. Las vistas se basan en los wireframes de baja fidelidad entregados por el equipo UX/UI, y la navegación en base al sitemap entregado también por el equipo. La aplicación web buscó reflejar lo más idéntico posible el diseño de los wireframes de baja fidelidad, por lo que no se cuenta aún con contenido real en las vistas.

## Estructura de carpetas

```
grupo-1-frontend/
  ├── .gitignore
  ├── LICENSE
  ├── README.md
  ├── index.html
  ├── PDP.html
  ├── carrito.html
  ├── catalogo.html
  ├── comunidad.html
  ├── cambios-y-devoluciones.html
  ├── header.html
  ├── footer.html
  ├── componentes.js
  ├── assets/
  │   └── img/
  │       └── HeaderFooter.png
  └── css/
      ├── base.css
      ├── header-footer.css
      └── views/
          ├── home.css
          ├── pdp.css
          ├── carrito.css
          ├── catalogo.css
          ├── comunidad.css
          └── cambios-y-devoluciones.css
```

## Componentes desarrollados
En este hito, el equipo front hizo un primer acercamiento a la identificación e implementación de "componentes reutilizables" en las diferentes vistas, acordando que los componentes **Header** y **Footer** cumplen con estas características.

### Componente 1: Header 
* **Nombre:** header.html (archivo `./header.html`)
* **Archivo css:** `header-footer.css` (`./css/header-footer.css`)
* **Objetivo:** Concentrar en un puro archivo la sección de header de la plataforma.
*   **Descripción de Interacciones:**
    *   **Botón con placeholder de imagen:** Visible en todas las pantallas, al hacer clic redirige a la vista Home (`index.html`).
    *   **Botón Catálogo en navbar:** Redirige al catálogo de productos de la plataforma.
    *   **Botón Looks en navbar:** Redirige a la vista Looks de la plataforma, NO fue implementado en este hito.
    *   **Botón Comunidad en navbar:** Redirige a la vista Comunidad de de la plataforma.
    *   **Botón Ayuda en navbar:** Despliega sub-navbar de la plataforma donde se muestran las opciones: "Contacto", "Preguntas Frecuentes" y "Cambios y Devoluciones".
*   **Visual:** 
<img width="1225" height="211" alt="image" src="https://github.com/user-attachments/assets/9f5071b7-e2fa-44e7-b163-b893729b3414" />

### Componente 2: Footer 
* **Nombre:** footer.html (archivo `./footer.html`)
* **Archivo css:** `header-footer.css` (`./css/header-footer.css`)
* **Objetivo:** Concentrar en un puro archivo la sección de footer de la plataforma.
*   **Descripción de Interacciones:**
    *   No cuenta con interacciones disponibles para este hito.
*   **Visual:**
<img width="1217" height="111" alt="image" src="https://github.com/user-attachments/assets/4f2ae7ab-902d-44bb-89a9-9ae9f0bf971c" />

## Vistas desarrolladas

### Home
* **Nombre:** index.html (archivo `./index.html`)
* **Archivo css:** `home.css` (`./css/views/home.css`)
* **Objetivo:** Vista principal de la plataforma que muestra productos en tendencia, nuevas colecciones, entre otros.
*   **Descripción de Interacciones:**
    *   No cuenta con interacciones disponibles para este hito.
*   **Visual:**
<img width="1209" height="1279" alt="image" src="https://github.com/user-attachments/assets/198cb9ed-6b77-4e5c-aa9f-3e27a9b520a8" />

### Catálogo
* **Nombre:** catalogo.html (archivo `./catalogo.html`)
* **Archivo css:** `catalogo.css` (`./css/views/catalogo.css`)
* **Objetivo:** Mostrar los productos disponibles en la tienda, con filtros disponibles para acotar la búsqueda y botones para filtrar por orden. Además, permite ingresar a ver la ficha de un producto en particular.
*   **Descripción de Interacciones:**
    *   Producto listado: al hacer click en uno de los productos listados en el Catálogo, redirige a la vista `PDP.html`.
*   **Visual:**
<img width="1130" height="1039" alt="image" src="https://github.com/user-attachments/assets/2f21cd1f-ce25-42de-a525-f33bca2abab5" />

### Ficha del producto
* **Nombre:** PDP.html (archivo `./PDP.html`)
* **Archivo css:** `PDP.css` (`./css/views/PDP.css`)
* **Objetivo:** Mostrar el detalle de un producto seleccionado, indicando su talla, color, opciones para agregar al carrito, etc.
*   **Descripción de Interacciones:**
    *   No cuenta con interacciones para este hito.
*   **Visual:**
<img width="914" height="922" alt="image" src="https://github.com/user-attachments/assets/3def61a8-84da-4197-a331-3ac235232725" />

### Carrito
* **Nombre:** carrito.html (archivo `./carrito.html`)
* **Archivo css:** `carrito.css` (`./css/views/carrito.css`)
* **Objetivo:** Mostrar los productos agregados al carrito de compras, para efectuar una compra.
*   **Descripción de Interacciones:**
    *   No cuenta con interacciones para este hito.
*   **Visual:**
<img width="920" height="923" alt="image" src="https://github.com/user-attachments/assets/e75de3a5-e6ea-4c1e-861e-b9421a80a4d2" />

### Cambios y Devoluciones
* **Nombre:** cambios-y-devoluciones.html (archivo `./cambios-y-devoluciones.html`)
* **Archivo css:** `cambios-y-devoluciones.css` (`./css/views/cambios-y-devoluciones.css`)
* **Objetivo:** Mostrar información relacionada a los cambios y devoluciones de productos que tenga estipulada la tienda.
*   **Descripción de Interacciones:**
    *   No cuenta con interacciones para este hito.
*   **Visual:**
<img width="918" height="925" alt="image" src="https://github.com/user-attachments/assets/e6c71688-0937-4f9d-b17b-80005dd3c378" />

### Comunidad
* **Nombre:** comunidad.html (archivo `./comunidad.html`)
* **Archivo css:** `comunidad.css` (`./css/views/comunidad.css`)
* **Objetivo:** Mostrar información relacionada a reviews de los distintos clientes, posts en redes sociales que etiqueten a la tienda.
*   **Descripción de Interacciones:**
    *   No cuenta con interacciones para este hito.
*   **Visual:**
<img width="1130" height="887" alt="image" src="https://github.com/user-attachments/assets/eaee0689-849b-48ec-87af-91e04c25c3d8" />


## Archivos adicionales utilizados
### `base.css`
* **Objetivo:** Definir un estilo general que utilizan todas las páginas, como los colores, tamaño de la vista, márgenes de cada componente incluído en el .css, estilo de placeholder para imagenes dummy, entre otros.
* **Archivo css:** `./css/base.css`

### `Components.js`
* **Objetivo:** es el encargado de que se muestre el header y el footer en todas las vistas, invocando los archivos `header.html`y `footer.html` en cada una mediante la incorporación de un `script`.

Además, permite que la sub-navbar que se despliega desde el botón `Ayuda` sea accionable, habilitando el clic en la sección "Cambios y Devoluciones".
```
// carga un archivo HTML (url) y lo inyecta dentro del elemento con id = contenedorId
async function cargarHeaderFooter(url, contenedorId) {
    const response = await fetch(url); // pide el archivo HTML al servidor
    const contenido = await response.text(); // convierte la respuesta a texto plano (HTML)
    document.getElementById(contenedorId).innerHTML = contenido; // inserta el HTML en el contenedor
}

async function init() {
    // carga el header y el footer esperando a que cada uno termine antes de seguir
    await cargarHeaderFooter('header.html', 'header-component');
    await cargarHeaderFooter('footer.html', 'footer-component');


    const navAyuda = document.querySelector('.nav-ayuda'); // botón/link "Ayuda" del navbar
    const navDropdown = document.querySelector('.nav-dropdown'); // contenedor del dropdown de Ayuda
    const subnavbar = document.querySelector('.subnavbar'); // menú desplegable que se muestra/oculta

    // evento para mostrar/ocultar el subnavbar al hacer click en Ayuda
    navAyuda.addEventListener('click', (evento) => {
        evento.preventDefault(); // evita que el link navegue a otra página
        evento.stopPropagation(); // evita que el click también dispare el listener del document (línea 24)
        subnavbar.classList.toggle('activo'); // agrega o quita la clase 'activo' para mostrar/ocultar
    });

    // al hacer click fuera del subnavbar, se cierra
    document.addEventListener('click', (evento) => {
        if (!navDropdown.contains(evento.target)) { // si el click fue fuera del dropdown de Ayuda
            subnavbar.classList.remove('activo'); // se oculta el subnavbar
        }
    });
}
init(); // ejecuta todo apenas se carga el script
```