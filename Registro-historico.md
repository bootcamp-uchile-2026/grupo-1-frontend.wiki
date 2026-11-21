# StyleNow | Registro histórico

Esta página conserva el contexto de la wiki original. Para el estado actual del frontend, consulta la [portada](/bootcamp-uchile-2026/grupo-1-frontend/wiki) y la página [Backlog y alcance](/bootcamp-uchile-2026/grupo-1-frontend/wiki/Backlog-y-alcance).

## Contexto inicial

La aplicación web de StyleNow ha sido diseñada para resolver uno de los mayores desafíos del comercio electrónico de moda: la desconfianza del usuario al comprar vestuario en línea sin experimentar físicamente el producto.

A través de un prototipo interactivo desarrollado en HTML, CSS y JavaScript, la plataforma busca ofrecer una primera experiencia fácil de usar y con información clara.

## Registro de cambios

### 15 de octubre de 2026: migración a React

Se integra la migración a React en `develop` mediante el [PR #84](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/pull/84).

- Rama de origen: `feature/turn-to-react`
- Autor: Ignacio Paz

### 1 de octubre de 2026: inicio de la migración a React

Se crea la rama `feature/turn-to-react` desde `develop`.

- Rama de origen: `feature/turn-to-react`
- Autor: Ignacio Paz
- Issue: [#80 Pasar el proyecto a un entorno React](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/issues/80)

### 29 de agosto de 2026: entrega del Hito 1

Se crea la rama `release/hito-1` desde `develop` y se realiza el PR a `main` para integrar los cambios del Hito 1.

- Rama de origen: `release/hito-1`
- Autor: ana-munoz
- Commit registrado: `de002bd1feb2820df647a384672c949e43efbafd`

### 28 de agosto de 2026: instrucciones de instalación en el README

Se agregan instrucciones para instalar y ejecutar el proyecto.

- Rama de origen: `ana-munoz-patch-1`
- Autor: ana-munoz
- Commit: [79eaaa5](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/79eaaa51f08f3cfd09d1ab23033786a92f03bbb4)

### 28 de agosto de 2026: revisión de estructura HTML

Se revisan los archivos HTML para comprobar que mantengan la misma estructura.

- Rama de origen: `fix/html-audit`
- Autor: ana-munoz
- Commit: [c12cf83](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/c12cf836b172f50b94579d67ad661bd5fbb18b3a)

### 28 de agosto de 2026: ajustes de la subnavbar

Se corrigen los estilos de interacción de los botones del encabezado, se reordena la subnavbar y se ajusta la navegación de Ayuda.

- Rama de origen: `fix/subnavbar`
- Autor: ana-munoz
- Commit: [7193870](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/7193870fec8ea534b25e1c501ed6660193f645d7)

### 28 de agosto de 2026: ajustes de estilos del carrito

Se corrige el contenedor del carrito para mostrar las líneas junto a los espacios reservados para imágenes.

- Rama de origen: `fix/carrito-compras`
- Autor: ana-munoz
- Commit: [0681b92](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/0681b92befb389f4a84ec9fbe4fc3161511901e4)

### 28 de agosto de 2026: renombre de PDP a detalle-producto

Se reemplaza la sigla PDP por `detalle-producto` en el código.

- Rama de origen: `fix/rename-pdp`
- Autor: ana-munoz
- Commit: [e24fa00](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/e24fa001e23d0c16c443d0fb2846547752ec054d)

### 28 de agosto de 2026: eliminación de un elemento sobrante en Inicio

Se elimina un elemento extra de la sección `highlights-bar`.

- Rama de origen: `fix/home-highlight`
- Autor: Ipaz-hub
- Commit: [ecd1e4f](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/ecd1e4f2c760d4f7b7d1be1e70e5f4384b5d7c2f)

### 27 de agosto de 2026: actualización final del README (HT-01)

Se completa la actualización del README correspondiente a la tarea HT-01.

- Rama de origen: `ECohenB-patch-1`
- Autor: Emariana Cohen
- Commit: [f429ca4](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/f429ca42712699c1f9b02d8e7a2328767273c7a0)

### 27 de agosto de 2026: comentarios en componentes.js

Se añaden comentarios para explicar el funcionamiento de `componentes.js`.

- Rama de origen: `chore/componentes-comentados`
- Autor: ana-munoz
- Commit: [a454f5e](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/a454f5e5bc61286dc68edd1295d2f7f3a886b38d)

### 27 de agosto de 2026: reversión de una actualización del README

Se revierte el PR #51, sobre la introducción del proyecto y GitHub Flow, porque no cumplía las convenciones de nombres de ramas y commits.

- Rama de origen: `revert-51-ECohenB-patch-1`
- Autor: ana-munoz
- Commit: [ecd7321](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/ecd732195610ab01e315d26b739af060babc380f)

### 27 de agosto de 2026: introducción del proyecto y GitHub Flow

Se incorpora al README una introducción al proyecto y una explicación del flujo de trabajo.

- Rama de origen: `ECohenB-patch-1`
- Autor: Emariana Cohen
- Commit: [d933cf9](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/d933cf99a65f75221b7e4a3d68b53e80d8220d0f)

### 27 de agosto de 2026: reorganización de estilos

Se reorganiza el CSS para reducir duplicaciones y facilitar el mantenimiento. Los estilos de cada vista quedan en `css/views/`, los estilos compartidos en `css/base.css` y los del encabezado y pie de página en `css/header-footer.css`.

- Rama de origen: `fix/refactoring`
- Autor: ana-munoz
- Commit: [f7cb179](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/f7cb1793f1cd520597b3175a703b0edaa4d7ce7d)

### 27 de agosto de 2026: navegación a la ficha de producto y al carrito

Se conectan ambas vistas al sistema de navegación y se ajustan sus estilos.

- Rama de origen: `feat/HU-02-navi-carrito-pdp`
- Autor: ana-munoz
- Commit: [64ba46c](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/64ba46cea350e1f92bf73577caa29257cdd20708)

### 27 de agosto de 2026: descripción del proyecto en el README

Se añaden una descripción y detalles generales del proyecto.

- Rama de origen: `ECohenB-patch-1`
- Autor: Emariana Cohen
- Commit: [d16149c](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/d16149c872db2753d6fd84e6110a836491694892)

### 27 de agosto de 2026: acceso al catálogo desde la navbar

Se conecta el ítem «Catálogo» con su vista.

- Rama de origen: `feat/HU-02-navi-catalogo`
- Autor: ana-munoz
- Commit: [8c04a37](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/8c04a37474771337909fb2c5ba07263248cfd18d)

### 27 de agosto de 2026: imágenes para el README

Se crea la carpeta `assets` con imágenes para el README como parte de la tarea HT-01.

- Rama de origen: `assets`
- Autor: Emariana Cohen
- Commit: [6080e9c](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/6080e9cabd4f236321380db9811d25bed2b9a687)

### 27 de agosto de 2026: botón de catálogo en el encabezado

Se agrega el botón de catálogo y se ajusta la clase CSS `.img-placeholder`. El registro original asocia el cambio a HU-01.

- Rama de origen: `feature/HU-10-header-footer-update`
- Autor: Emariana Cohen
- Commit: [8aeb13f](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/8aeb13f30665e830ee3d11dd20353e458a6bb297)

### 27 de agosto de 2026: vista de catálogo

Se implementa la pantalla de catálogo.

- Rama de origen: `feat/HU-07-catalogo`
- Autor: ana-munoz
- Commit: [eb8e09a](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/eb8e09a35703de1c0ab16a86cf3b23ab7d4d577b)

### 27 de agosto de 2026: inicio de la documentación del frontend

Se comienza a documentar el repositorio en el README.

- Rama de origen: `ECohenB-patch-1`
- Autor: Emariana Cohen
- Commit: [8b5f233](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/8b5f233dc6ca4d57e79ddf607eea14db4e5b2b49)

### 26 de agosto de 2026: ficha de producto en baja fidelidad

Se implementa la vista de la ficha de producto (PDP).

- Rama de origen: `feature/HU-07-PDP`
- Autor: Emariana Cohen
- Commit: [d464c31](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/d464c317b21342614507872e2a76b65d0d230d37)

### 26 de agosto de 2026: carrito en baja fidelidad

Se implementa la vista del carrito de compras.

- Rama de origen: `feature/HU-03-carrito`
- Autor: Emariana Cohen
- Commit: [9788b91](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/9788b91dbbd36a6066fc6565349252f7f2f1ad74)

### 26 de agosto de 2026: subnavbar (HU-05)

Se implementa la subnavbar para Cambios y Devoluciones.

- Rama de origen: `feat/HU-05-subnavbar`
- Autor: ana-munoz
- Commit: [74ac40d](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/74ac40d62251a7f7265452100d7b1a116c67d1ad)

### 25 de agosto de 2026: componentes compartidos y navegación a Comunidad

Se refactorizan el encabezado y el pie de página, y se conecta la navegación a Comunidad (HU-02).

- Rama de origen: `feat/HU-02-navegacion`
- Autor: ana-munoz
- Commit: [26fab99](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/26fab9954a0d20297eb5bb548d17688e8b770b15)

### 25 de agosto de 2026: pantalla de Inicio (HU-01)

Se implementa la pantalla de Inicio.

- Rama de origen: `feature/HU-01-home`
- Autor: Ipaz-hub
- Commit: [28602fb](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/28602fb790aa846b9ec21f363b43ca4ce44f3cff)

### 25 de agosto de 2026: vista de Cambios y Devoluciones (HU-05)

Se implementa la vista de Cambios y Devoluciones.

- Rama de origen: `feat/HU-05-cambios-y-devoliciones`
- Autor: ana-munoz
- Commit: [d902fa3](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/d902fa34625a4d15bc1096e91cbbc930459c897b)

### 25 de agosto de 2026: encabezado y pie de página en baja fidelidad (HU-01)

Se añaden el HTML y el CSS de los componentes compartidos.

- Rama de origen: `feature/HU-01-header-footer`
- Autor: Emariana Cohen
- Commit: [6d5e251](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/6d5e2519772acc5a41c3dcef1947f3d719f47a83)

### 25 de agosto de 2026: vista de Comunidad (HU-04)

Se implementan la vista y los estilos de Comunidad. También se agrega `.DS_Store` a `.gitignore`.

- Rama de origen: `features/HU-04-comunidad`
- Autor: ana-munoz
- Commit: [9db0323](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/9db03230eadb1c7810df5a600be8b88c6eff73c3)

### 24 de julio de 2026: inicialización del repositorio

Se inicializa el repositorio del taller.

- Rama de origen: `develop`
- Autor: carlosmarind
- Commit: [476f039](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/commit/476f03952a5591e5f8250f143e578cd0e7a7152e)