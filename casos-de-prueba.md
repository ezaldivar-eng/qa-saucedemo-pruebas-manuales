# Casos de prueba - SauceDemo

App: https://www.saucedemo.com
Navegador: Brave v 1.99.56
Fecha: 02/12/2026

## Login

| ID | Descripción | Pasos | Resultado esperado | Estado |

| TC-01 | Login con credenciales válidas | 1. Abrir la página 2. Ingresar `standard_user` y la contraseña válida 3. Clic en Login | Se muestra el catálogo de productos | Pendiente |

| TC-02 | Login con contraseña incorrecta | 1. Abrir la página 2. Ingresar `standard_user` y una contraseña inventada 3. Clic en Login | Mensaje: "Epic sadface: Username and password do not match any user in this service"; no se entra | Pendiente |

| TC-03 | Login con campos vacíos | 1. Abrir la página 2. Dejar usuario y contraseña vacíos 3. Clic en Login | Mensaje "Epic sadface: Username is required" | Pendiente |

| TC-04 | Login con usuario bloqueado | 1. Abrir la página 2. Ingresar `locked_out_user` y la contraseña válida 3. Clic en Login | Mensaje: "Epic sadface: Sorry, this user has been locked out."; no se entra | Pendiente |

| TC-05 | Cerrar sesión | 1. Iniciar sesión con `standard_user` 2. Abrir el menú lateral (ícono de hamburguesa) 3. Clic en Logout | Se regresa a la pantalla de login | Pendiente |

## Carrito

| ID | Descripción | Pasos | Resultado esperado | Estado |
|----|-------------|-------|--------------------|--------|

## Checkout

| ID | Descripción | Pasos | Resultado esperado | Estado |
|----|-------------|-------|--------------------|--------|