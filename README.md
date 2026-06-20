# API de Control de Estudiantes 🚀

Esta es una API REST funcional desarrollada con **Node.js** y **Express** para la gestión simulada de registros de estudiantes.

## 🛠️ Tecnologías Utilizadas
* **Node.js:** Entorno de ejecución para JavaScript.
* **Express:** Framework web para construir los endpoints.
* **JavaScript (ES6):** Lógica del servidor y manipulación de arreglos.

## 📂 Endpoints Disponibles
* `GET /`: Mensaje de bienvenida.
* `GET /estudiantes`: Obtener el listado de todos los estudiantes.
* `GET /estudiantes/:estudianteId`: Buscar un estudiante por su ID único.
* `POST /estudiantes`: Registrar un nuevo estudiante (requiere body JSON).
* `PATCH /estudiantes/:estudianteId`: Actualizar el correo de un estudiante.
* `PUT /estudiantes/:estudianteId`: Actualización completa de los datos de un estudiante.
* `DELETE /estudiantes/:estudianteId`: Eliminar un estudiante del registro.

## 📦 Instalación y Uso
1. Clonar este repositorio.
2. Instalar las dependencias del proyecto:
   ```bash
   npm install