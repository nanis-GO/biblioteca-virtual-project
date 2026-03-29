# 📚 Sistema de Gestión de Biblioteca Personal

Este es un proyecto Fullstack que permite gestionar una colección de libros, ver detalles específicos y registrar usuarios. 
Desarrollado con **Spring Boot** y **node** para el Backend y **Angular** para el Frontend.

## 🚀 Instalación Local

### Requisitos:
* Java 17 o superior.
* Node.js (v18+) y Angular CLI.
* MySQL Server.

### Pasos:
1. **Clonar el repositorio:**
   `git clone https://github.com/tu-usuario/tu-repo.git`

2. **Configurar la Base de Datos:**
   * Crea una base de datos llamada `biblioteca`.
   * Ejecuta el script SQL: `ALTER TABLE libros ADD COLUMN sinopsis TEXT;` para asegurar la compatibilidad con descripciones largas.

3. **Ejecutar Backend:**
   * Abre el proyecto en IntelliJ o VS Code.
   * Ejecuta `mvn spring-boot:run`. El servidor iniciará en `http://localhost:8080`.

4. **Ejecutar Frontend:**
   * Entra a la carpeta del frontend: `cd frontend`.
   * Instala dependencias: `npm install`.
   * Inicia la app: `ng serve`. Abre `http://localhost:4200`.

## 🛠️ Tecnologías Usadas
* **Backend:** Java, Spring Boot, Spring Data JPA, MySQL.
* **Frontend:** Angular, TypeScript, CSS3, HTML5. 
* node

## 📖 Uso
* **Dashboard:** Visualiza tus libros actuales y progreso de lectura.
* **Registro:** Crea una cuenta nueva (asegúrate de que el backend tenga @CrossOrigin habilitado para evitar errores de red).
* **Detalle:** Haz clic en un libro para ver su sinopsis completa y autor.
