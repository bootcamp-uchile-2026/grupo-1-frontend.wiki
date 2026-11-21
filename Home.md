# StyleNow | Wiki Frontend

StyleNow es una tienda web de moda y accesorios del Grupo 1 del Bootcamp DCC 2026. Esta wiki documenta las entregas y relaciona el backlog con lo que se puede demostrar en el frontend.

## Dónde encontrar cada cosa

| Si buscas… | Consulta |
| --- | --- |
| Instalar y ejecutar el proyecto | [README de `develop`](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/blob/develop/README.md) |
| Saber qué se implementó y qué queda pendiente | [Backlog y alcance](/bootcamp-uchile-2026/grupo-1-frontend/wiki/Backlog-y-alcance) |
| Consultar o actualizar una tarea | [GitHub Project `grupo-1`](https://github.com/orgs/bootcamp-uchile-2026/projects/1) · [Issue padre del trabajo web #107](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/issues/107) |
| Revisar entregas y cambios anteriores | [Registro histórico](/bootcamp-uchile-2026/grupo-1-frontend/wiki/Registro-historico) · [Releases](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/releases) |

## Qué se puede demostrar en `develop`

- **Explorar el catálogo:** Abrir Inicio, elegir una categoría y entrar en una ficha de producto. Las categorías y los productos vienen de JSON Server local.
- **Usar el carrito:** Agregar un producto, cambiar la cantidad, quitarlo y recargar para comprobar que el estado se conserva en el navegador.
- **Simular una compra:** Completar el checkout con datos ficticios. Con un formulario válido y un carrito no vacío, aparece una confirmación y se vacía el carrito. No se crea un pedido ni se procesa un pago.
- **Probar el acceso y la ayuda:** El login compara datos de prueba en el navegador; no autentica contra un servidor. La página de cambios y devoluciones informa, pero no gestiona solicitudes.

**Recorrido sugerido:** Inicio → Hombre → Camisa oxford (`/listados/hombre/2`) → Carrito → Finalizar compra. Levanta los dos servicios del catálogo y Vite según las instrucciones del README antes de hacer la demo.

## Hitos del frontend

| Hito | Alcance y evidencia |
| --- | --- |
| Hito 1 | Prototipo navegable en HTML, CSS y JavaScript. Ver [Entregables del Hito 1](/bootcamp-uchile-2026/grupo-1-frontend/wiki/Entregables-Hito-1) y [estructura de carpetas](/bootcamp-uchile-2026/grupo-1-frontend/wiki/HITO-1-%E2%80%90-Estructura-de-carpetas). |

| Hito 2 | Migración del frontend a React. Ver [PR #84](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/pull/84) y [release `hito-2`](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/releases/tag/hito-2). |

| Hito 3 | Preparación de la entrega y flujo de compra de demostración en `develop`. Ver [PR #128](https://github.com/bootcamp-uchile-2026/grupo-1-frontend/pull/128) y [Backlog y alcance](/bootcamp-uchile-2026/grupo-1-frontend/wiki/Backlog-y-alcance). El PR integrado documenta un avance de la rama, no una publicación oficial del hito. |
