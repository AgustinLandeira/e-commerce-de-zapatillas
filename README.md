# 👟 All Shoes | E-commerce de zapatillas

![All Shoes](./screenshots/banner.png)

All Shoes es una aplicación web de comercio electrónico desarrollada con **React JS**, enfocada en la venta de zapatillas. El proyecto permite a los usuarios explorar un catálogo de productos, consultar sus detalles y gestionar un carrito de compras.

Además, cuenta con un **panel de administración privado**, desde el cual es posible gestionar el catálogo, agregar nuevos productos y eliminar productos existentes.

Para el desarrollo se utilizaron tecnologías como React, JavaScript, Firebase e ImgBB, aplicando conceptos de componentes reutilizables, manejo de estados, Context API y navegación entre páginas.

---

## 📸 Vista previa del proyecto

![Página de inicio](./screenshots/inicio.png)

![Catálogo de productos](./screenshots/catalogo.png)

---

## 🚀 Tecnologías utilizadas

| Tecnología | Descripción |
|---|---|
| React JS | Desarrollo de interfaces mediante componentes reutilizables. |
| JavaScript | Lógica y funcionalidad de la aplicación. |
| HTML5 | Estructura de las páginas. |
| CSS3 | Diseño, estilos y adaptación responsive. |
| React Router DOM | Navegación y gestión de rutas. |
| Context API | Gestión de estados globales. |
| Firebase Authentication | Autenticación del administrador. |
| Cloud Firestore | Almacenamiento y gestión de productos. |
| ImgBB | Alojamiento de imágenes de los productos. |
| Vite | Herramienta de desarrollo y compilación. |

---

## 🛍️ Funcionalidades principales

### 🏠 Página de inicio
- Página de bienvenida con diseño personalizado.
- Navegación hacia las diferentes secciones de la tienda.
- Acceso al catálogo de productos.

![Inicio de All Shoes](./screenshots/inicio.png)

### 👟 Catálogo de productos
- Visualización de todos los productos disponibles.
- Información de cada zapatilla: nombre, marca, precio, stock e imagen.
- Acceso al detalle individual de cada producto.
- Indicadores de disponibilidad según el stock.

![Listado de zapatillas](./screenshots/catalogo.png)

### 🔎 Detalle del producto
- Visualización de información específica de cada producto.
- Presentación de imagen, marca, nombre, precio y stock.
- Posibilidad de seleccionar la cantidad deseada para agregar al carrito.

![Detalle del producto](./screenshots/detalle.png)

### 🛒 Carrito de compras
- Agregar productos al carrito.
- Seleccionar y gestionar cantidades.
- Evitar duplicaciones de productos mediante la actualización de cantidades.
- Eliminar productos del carrito.
- Calcular automáticamente el total de la compra.
- Visualizar un resumen del pedido.

![Carrito de compras](./screenshots/carrito.png)

---

## 🔐 Panel de administración

La aplicación cuenta con un panel de administración privado que permite gestionar los productos de la tienda.

El acceso se realiza mediante un sistema de autenticación implementado con Firebase Authentication.

### Login de administrador

- Inicio de sesión mediante correo electrónico y contraseña.
- Validación de credenciales mediante Firebase.
- Redirección al panel de administración después de autenticarse.
- Cierre de sesión.

![Login de administrador](./screenshots/login.png)

### Dashboard administrativo

El dashboard permite acceder a las principales acciones de gestión:

- Agregar productos.
- Eliminar productos.
- Volver a la tienda.
- Cerrar sesión.

![Dashboard administrativo](./screenshots/dashboard.png)

### Agregar productos

Desde el panel administrativo es posible registrar nuevos productos mediante un formulario.

Los datos que se pueden ingresar incluyen:

- Nombre del producto.
- Marca.
- Precio.
- Stock disponible.
- Imagen del producto.

Las imágenes se alojan en ImgBB y la URL obtenida se almacena junto con los datos del producto.

Una vez registrado, el producto queda disponible en el catálogo de la tienda.

![Formulario para agregar productos](./screenshots/form-alta.png)

![Producto agregado correctamente](./screenshots/confirmacion-alta.png)

### Eliminar productos

El administrador puede consultar el listado de productos y eliminar aquellos que ya no desea mantener en el catálogo.

La eliminación se realiza sobre la base de datos y, una vez completada la operación, se actualiza el estado de React para reflejar los cambios sin necesidad de recargar la página.

![Listado administrativo de productos](./screenshots/listado-eliminacion.png)
![Mensaje de confirmacion de la eliminacion del producto](./screenshots/mensaje_eliminacion.png)

### Modificar productos

Esta funcionalidad se encuentra pendiente de desarrollo.

La idea es incorporar una opción que permita editar los datos de los productos existentes, incluyendo nombre, marca, precio, stock e imagen, directamente desde el panel administrativo.

---

## 🏗️ Organización del proyecto

El proyecto utiliza una arquitectura basada en componentes, separando la lógica de negocio de la presentación visual.

Entre los principales conceptos aplicados se encuentran:

- **Componentes reutilizables:** permiten compartir estructuras y elementos visuales.
- **Containers:** gestionan estados, solicitudes y lógica de cada sección.
- **Context API:** administra estados globales como el carrito y la autenticación.
- **Services:** centralizan las operaciones relacionadas con los productos y Firebase.
- **React Router DOM:** permite gestionar la navegación entre las diferentes páginas.
- **Hooks:** utilización de `useState`, `useEffect`, `useContext` y otros hooks de React para gestionar el comportamiento de la aplicación.

---

## 🔥 Servicios externos

### Firebase

Firebase se utiliza para implementar servicios de backend.

Sus principales usos dentro del proyecto son:

- **Firebase Authentication:** autenticación del administrador.
- **Cloud Firestore:** almacenamiento, consulta y eliminación de productos.

### ImgBB

ImgBB se utiliza como servicio externo para alojar las imágenes de los productos.

El funcionamiento consiste en cargar la imagen, obtener su URL y asociarla al producto correspondiente en la base de datos.

Esto permite mostrar las imágenes en el catálogo y en las páginas de detalle sin almacenar directamente los archivos de imagen en Firestore.

---

## 💻 Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
```

### 2. Ingresar al directorio

```bash
cd all-shoes
```

### 3. Instalar las dependencias

```bash
npm install
```

### 4. Ejecutar el proyecto

```bash
npm run dev
```

Vite iniciará el servidor de desarrollo y mostrará la dirección local desde la cual se puede acceder a la aplicación.

---

## 📌 Próximas mejoras

Algunas funcionalidades y mejoras contempladas para futuras versiones:

- [ ] Modificar productos existentes desde el dashboard.
- [ ] Incorporar confirmación antes de eliminar un producto.
- [ ] Mejorar las validaciones de los formularios.
- [ ] Incorporar filtros y búsqueda de productos.
- [ ] Mejorar el proceso de compra y checkout.
- [ ] Agregar notificaciones visuales para confirmar operaciones exitosas o informar errores.

---

## 👨‍💻 Autor

**All Shoes** es un proyecto desarrollado como parte de mi aprendizaje y crecimiento en el desarrollo web, poniendo en práctica conocimientos de React JS, JavaScript, Firebase y desarrollo de interfaces.

**Tecnologías, aprendizaje y desarrollo web.**