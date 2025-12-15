# cinemapedia_220547

---

### **Nombre del Estudiante:** Jesús Emmanuel Arroyo Rangel
### **Matrícula:** 220547
### **Asignatura:** Desarrollo de Aplicaciones Móviles
### **Docente:** Marco Antonio Ramírez Hérnandez
---
## 🔍 Práctica 08: Implementación de Búsquedas (Search Delegate)


---

## 📝 Descripción General de la Práctica 08

El objetivo de esta práctica es añadir la funcionalidad de **búsqueda de películas** a **Cinemapedia**. Para lograrlo, se implementará el **Search Delegate** de Flutter, que proporciona una interfaz de búsqueda moderna. Se consumirá el *endpoint* de búsqueda de la *API* de TheMovieDB, incorporando buenas prácticas como el uso de un **Debouncer** para optimizar las peticiones y **Streams** para manejar el flujo de entrada de texto del usuario.

---

## ⚙️ Actividades a Realizar (Práctica 08)

### 1. Clonación y Estructura

* Clonar el Proyecto anterior o crear el ramal pertinente (`Practica-08`).

### 2. Implementación del Search Delegate

* Implementar la clase que extiende de **`SearchDelegate`** como motor de búsquedas y definir los mecanismos de visualización de resultados (e.g., `buildSuggestions`, `buildResults`).

### 3. Modificación de Datasources, Repositorios y Providers

* Modificar los **Datasources** para permitir el consumo del *endpoint* de búsquedas (`/search/movie`).
* Modificar los **Repositorios** y crear los **Providers** necesarios para vincular los resultados de la búsqueda con la interfaz de usuario.

### 4. Implementación del Debouncer y Streams

* Implementar un **`Debouncer`** para esperar un tiempo posterior al tipado de la consulta antes de enviar la petición al *API*, optimizando los recursos.
* Implementar **Streams** (o `StreamControllers`) para controlar el flujo de escritura en la caja de búsqueda y notificar al **Provider** de búsqueda.

### 5. Estilizaciácticas para la **reutilización de *widgets* (DRY)**, especialmente para la presentación de los resultados de búsqueda.

### Capturas 
Muestra la lista de las peliculas relacionada con las palabras escritas en la barra de busqueda.

<img src="img/image.png" width="400" height="800" alt="Texto alternativo">
<img src="img/image1.png" width="400" height="800" alt="Texto alternativo">ón y Widgets

* Implementar la estilización de los resultados a través de los **Builders** para mostrar *widgets* (e.g., tarjetas de película con póster y título).


---
### Conclusión 

En esta práctica se logró integrar exitosamente la funcionalidad de búsqueda de películas en la aplicación Cinemapedia, haciendo uso del Search Delegate de Flutter como una solución moderna, intuitiva y alineada con las buenas prácticas de desarrollo. La conexión con el endpoint de búsqueda de TheMovieDB permitió obtener resultados dinámicos y relevantes conforme el usuario interactúa con la barra de búsqueda.

La implementación del Debouncer y el manejo de Streams resultaron clave para optimizar el rendimiento de la aplicación, ya que reducen el número de peticiones innecesarias al API y garantizan una experiencia de usuario más fluida. Asimismo, la correcta adaptación de Datasources, Repositorios y Providers fortaleció la arquitectura del proyecto, manteniendo una clara separación de responsabilidades y facilitando la escalabilidad del sistema.


