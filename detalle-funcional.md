## Detalle funcional: Modal de ficha de película

En Cinematrix+ una de las funcionalidades más importantes es el **modal de ficha de película**, que permite al usuario acceder a información detallada sin salir del catálogo principal.

### Descripción
Al hacer click en cualquier película del catálogo, se abrirá un modal centrado que muestra:
- Imagen de cabecera difuminada.  
- Título, año, duración y género de la película.  
- Botones: **Trailer** y **Ver** (requiere iniciar sesión si el usuario no está autenticado).  
- Opción para cerrar el modal mediante la **X** o haciendo clic fuera de él.

Esta funcionalidad está diseñada para ser *accesible y responsiva*, adaptándose a móviles, tabletas y pantallas grandes.

### Pasos de uso (lista numerada)
1. El usuario selecciona la película que quiere ver.  
2. Se despliega el modal con toda la información de la película.  
3. Puede reproducir el trailer, iniciar sesión o cerrar el modal.  
4. Si inicia sesión, puede añadir la película a su watchlist personal.

### Roles involucrados
- **Usuario**: ver información, reproducir trailer, crear listas.  
- **Admin**: editar contenido de la ficha, moderar información.

Volver al README: [← README](./README.md)
