# ROVENT

**ROVENT** es una tienda web de equipamiento deportivo creada como proyecto colaborativo para la **Hackathon #1** del Grupo 10.

La plataforma presenta una experiencia visual moderna para explorar productos deportivos por categoría, consultar su descripción y precio, y administrar un carrito de compras persistente. El proyecto está enfocado en rendimiento, usabilidad y diseño adaptable.

## Vista previa

- Sitio publicado: [https://mrd3kro.github.io/hackaton-grupo-10/](https://mrd3kro.github.io/hackaton-grupo-10/)
- Repositorio: [LauraGarciaAngel/rovent-hackathon](https://github.com/LauraGarciaAngel/rovent-hackathon)

## Participación en la Hackathon #1

Este proyecto fue desarrollado durante la **Hackathon #1** como iniciativa del **Grupo 10**. El equipo trabajó de forma colaborativa desde la planificación visual hasta la implementación de la interfaz y las funcionalidades de tienda.

El reto permitió integrar diseño responsive, componentes de interfaz, manejo de datos en JavaScript y persistencia en el navegador. El resultado es una experiencia de e-commerce demostrativa que simula la navegación y administración de un carrito de compras.

## Funcionalidades

- Catálogo dinámico con 30 productos deportivos.
- Navegación por secciones: inicio, catálogo, equipo y tecnología.
- Clasificación de productos por categoría, deporte y marca.
- Agregar productos al carrito.
- Aumentar o disminuir la cantidad de cada producto.
- Eliminar productos individualmente o vaciar todo el carrito.
- Cálculo automático del subtotal en pesos colombianos (`COP`).
- Persistencia del carrito mediante `localStorage`.
- Carrito lateral tipo offcanvas con Bootstrap.
- Diseño adaptable para dispositivos móviles, tablets y escritorio.
- Enlaces a los perfiles de GitHub del equipo.
- Elementos de accesibilidad, como enlace de salto al contenido y etiquetas `aria`.

## Stack tecnológico

### Frontend

- **HTML5:** estructura semántica de la tienda y sus componentes.
- **CSS3:** sistema visual personalizado, variables de color, diseño responsive y estilos de interacción.
- **JavaScript:** catálogo de productos, renderizado dinámico y lógica del carrito.
- **Bootstrap 5.3.3:** cuadrícula responsive, navegación, botones y componente offcanvas.
- **Font Awesome 6.5.1:** iconografía de interfaz.
- **Google Fonts:** tipografías _Bebas Neue_ e _Inter_.

### Datos y persistencia

- El catálogo se administra desde un arreglo de objetos en `app.js`.
- El estado del carrito se guarda en el navegador con `localStorage`.
- Las cantidades y totales se calculan directamente en el cliente.
- No utiliza una API ni una base de datos externa.

### Despliegue

- El proyecto está publicado mediante **GitHub Pages**.

## Integrantes del Grupo 10

| Integrante | GitHub |
| --- | --- |
| Leoneider Gonzalez | [MrD3kro](https://github.com/MrD3kro) |
| Laura Garcia | [Lazu24](https://github.com/LauraGarciaAngel) |
| Leidy Gonzalez | [Gleidy725](https://github.com/Gleidy725) |
| Nicolas Peñuela | [Noko-MT](https://github.com/Noko-MT) |

## Estructura del proyecto

```text
rovent-hackathon/
├── assets/
│   ├── Rovent.png
│   ├── Rovent.svg
│   ├── cover-img.jpg
│   └── icon.ico
├── app.js
├── index.html
├── styles.css
└── README.md
```

## Ejecución local

No requiere instalación de dependencias ni procesos de compilación.

1. Clona el repositorio:

   ```bash
   git clone https://github.com/LauraGarciaAngel/rovent-hackathon.git
   ```

2. Accede a la carpeta del proyecto:

   ```bash
   cd rovent-hackathon
   ```

3. Abre `index.html` directamente en el navegador o ejecuta la tienda con una extensión de servidor local, como Live Server.

## Alcance actual

ROVENT es un prototipo funcional de tienda deportiva para fines educativos y demostrativos. El flujo de pago está simulado y actualmente muestra un aviso indicando que el procesamiento de pagos todavía no está disponible.
