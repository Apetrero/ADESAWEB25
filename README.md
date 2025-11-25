# Cinematrix+

## Descripción del proyecto
Cinematrix+ es una **plataforma de streaming** enfocada en cine independiente y clásicos restorados, con una interfaz limpia y recomendaciones por taste-profile.  
Ofrece listas, fichas técnicas, trailers y una sección de *originales* del proyecto.
Logo:
<p>
<img src="images/cinematrix+.jpg" alt="Boceto interfaz" width="300">
</p>

## Ejemplos de webs de streaming

- [Netflix](https://www.netflix.com/)  
- [Disney+](https://www.disneyplus.com/)  
- [HBO Max](https://www.hbomax.com/)  
- [Amazon Prime Video](https://www.primevideo.com/)  
- [Filmin](https://www.filmin.es/)

## Público objetivo
Usuarios *cinéfilos* de 16-45 años interesados en cine independiente, estudiantes de cine y pequeñas productoras.

## Funcionalidades principales
- Reproducción de vídeo con subtítulos y calidad adaptativa.
- Listas personales y watchlists.
- Fichas técnicas con imagen difuminada y botones de **Ver** / **Trailer**.
- Sistema de login básico y roles (usuario / admin).
- Recomendaciones por algoritmo simple.

### Frontend
- HTML5, CSS3 (Flex/Grid), JavaScript (vanilla)  
- React (opcional en fases avanzadas)  

### Backend
- Base de datos: MySQL 
- Autenticación JWT (Opcional si me da tiempo y comprendo bien su funcionamiento)

> "Películas para quien ama el cine, no para quien ama las calorías de los algoritmos."

**Tecnologías clave:** **HTML**, **CSS**, **JavaScript**, *Node.js*, *SQLite/Postgres*.

### Estructura rápida de carpetas
- `index.html`  
- `css/`  
- `js/`  
- `images/`  

#### Ejemplo: fragmento HTML (bloque de código)
```html
<button class="btn-primary" onclick="openModal('pelicula-01')">Enviar</button>
