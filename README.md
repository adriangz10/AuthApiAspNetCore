# API de Autenticación con ASP.NET Core

Esta es una API de autenticación simple construida con ASP.NET Core 8. Proporciona puntos finales para el registro y el inicio de sesión de usuarios, utilizando JWT (JSON Web Tokens) para la autenticación.

## Prerrequisitos

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Un servidor SQL Server (como SQL Server Express o LocalDB).

## Configuración

1.  **Clona el repositorio** (o descarga el código fuente).
2.  **Configura la cadena de conexión:**
    -   Abre el archivo `appsettings.json`.
    -   Modifica la `DefaultConnection` para que apunte a tu base de datos de SQL Server.

    **Ejemplo para LocalDB:**
    ```json
    "DefaultConnection": "Server=(localdb)\mssqllocaldb;Database=DB_Login;Trusted_Connection=True;TrustServerCertificate=True;"
    ```

3.  **Configura los ajustes de JWT:**
    -   En `appsettings.json`, modifica la sección `Jwt` con tu propia clave secreta, emisor y audiencia.

    ```json
    "Jwt": {
      "Key": "tu_clave_secreta_super_larga_y_segura",
      "Issuer": "tu_emisor",
      "Audience": "tu_audiencia"
    }
    ```

4.  **Aplica las migraciones de la base de datos:**
    -   Abre una terminal en la raíz del proyecto y ejecuta el siguiente comando para crear la base de datos y las tablas.
    ```bash
    dotnet ef database update
    ```

## Cómo ejecutar la aplicación

-   Ejecuta el siguiente comando en la terminal:
    ```bash
    dotnet run
    ```

## Puntos Finales de la API (Endpoints)

La URL base para los siguientes puntos finales es la que se muestra en tu terminal (ej. `http://localhost:5234`).

### Registrar un Usuario

-   **Endpoint:** `POST /auth/register`
-   **Descripción:** Crea un nuevo usuario en la base de datos.
-   **Cuerpo de la solicitud (Body):** `application/json`
    ```json
    {
        "username": "nombredeusuario",
        "password": "tucontraseña"
    }
    ```
-   **Respuesta exitosa (200 OK):**
    ```json
    {
        "message": "User registered successfully"
    }
    ```

### Iniciar Sesión

-   **Endpoint:** `POST /auth/login`
-   **Descripción:** Autentica a un usuario y devuelve un token JWT.
-   **Cuerpo de la solicitud (Body):** `application/json`
    ```json
    {
        "username": "nombredeusuario",
        "password": "tucontraseña"
    }
    ```
-   **Respuesta exitosa (200 OK):**
    ```json
    {
        "token": "ey..."
    }
    ```

### Acceder a Datos Protegidos

-   **Endpoint:** `GET /auth/protected`
-   **Descripción:** Un punto final de ejemplo que requiere autenticación.
-   **Cabecera (Header):**
    -   `Authorization`: `Bearer <tu-token-jwt>`
-   **Respuesta exitosa (200 OK):**
    ```json
    {
        "data": "This is protected data"
    }
    ```
