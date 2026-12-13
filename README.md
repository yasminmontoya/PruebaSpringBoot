# Prueba Spring Boot: Grupo del Llano

Prueba técnica con Spring Boot: una API REST para administrar personas, usuarios y empresas, con inicio de sesión por JWT y un panel web sencillo.

## Funcionalidades

- Inicio de sesión que devuelve un token JWT.
- Contraseñas guardadas con hash Argon2.
- CRUD de personas y usuarios.
- Consulta de empresas.
- Panel web en `src/main/resources/static` (login, registro, listado, crear, editar y ver).

## API

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/login` | Inicia sesión |
| GET / POST | `/api/personas` | Lista o crea personas |
| GET / PUT / DELETE | `/api/personas/{id}` | Consulta, actualiza o elimina una persona |
| GET / POST | `/api/usuarios` | Lista o crea usuarios |
| DELETE | `/api/usuarios/{id}` | Elimina un usuario |
| GET | `/api/empresas` | Lista las empresas |

## Tecnologías

Java 11 · Spring Boot 2.6 (Web, Data JPA) · MySQL · JWT (jjwt) · Argon2 · Lombok · Maven

## Base de datos

El script para crear las tablas está en [`base de datos.txt`](base%20de%20datos.txt): Empresa, Persona, Usuario, Rol, Módulo, Acción, Log y sus relaciones.

## Cómo ejecutarlo

1. Crea la base de datos en MySQL con el script de `base de datos.txt`.
2. Ajusta la conexión en `src/main/resources/application.properties`.
3. Ejecuta:
   ```bash
   ./mvnw spring-boot:run
   ```
4. Abre `http://localhost:8080/`.

## Autora

Yasmin Montoya · [GitHub](https://github.com/yasminmontoya)
