# Consigna3-Ciberseguridad

## Introducción

Después de hacer la consigna 1 del práctico de Desarrollo de Software Seguro, donde se creó el ambiente de pruebas para actividades de ciberseguridad para así ejecutar aplicaciones vulnerables, ahora con dos aplicaciones deliberadamente inseguras: OWASP Juice Shop y OWASP crAPI, se van a detectar y explotar sus vulnerabilidades.

## Ejecución de OWASP Juice Shop en un ambiente Dockerizado

1.  Descargar y ejecutar el contenedor corriendo el siguiente comando en consola:

    ``` bash
    sudo docker run --rm -p 3000:3000 bkimminich/juice-shop
    ```

2.  Una vez iniciado, abrir el navegador en:

        http://localhost:3000

Debería aparecer la interfaz de **OWASP Juice Shop**.

---

###  1. Desafío J1: Zero Stars

_"Give a devastating zero-star feedback to the store."_

#### Descripción del defecto

La aplicación permite enviar feedback con calificaciones de 0 estrellas manipulando la petición HTTP, e incluso aunque en la interfaz osea frontend solo permita seleccionar entre 1 y 5 estrellas. Esto demuestra falta de validación del lado del servidor.

#### Clasificación OWASP Top 10

**A03:2021 - Injection / Improper Input Validation**: La aplicación no valida adecuadamente los datos de entrada en el servidor, confiando únicamente en las validaciones del cliente.

#### Pasos de explotación

Primero lo que hice fue entrar al localhost y entrar a la sección de feedbacks. Después entré al devTools (command+option+i en mac o f12) y verifiqué que estuviera grabando, después hice el feedback y se ve en la pestaña del network que se hizo efectivamente la consulta (poniendo un rating de 5 estrellas como ejemplo):

![Comando docker ps](feedback1.png)

Después copié la petición:

![Comando docker ps](feedback2.png)

La importé a mi Postman y modifiqué el body para que el rating cambie a 0 estrellas:

![Comando docker ps](feedback3.png)

Una vez que haya mandado el request y me haya dado **OK**, lo verifico yendo al sitio denuevo:
![Comando docker ps](feedback4.png)

#### Recomendación de corrección

Implementar validación estricta en el servidor que rechace cualquier valor de `rating` fuera del rango permitido (1-5).

###  2. Desafío J2: Login Admin

_"Log in with the administrator's user account."_

#### Descripción del defecto

La aplicación es vulnerable a **SQL Injection** en el formulario de login. Al no sanitizar correctamente las entradas del usuario, es posible inyectar código SQL que altera la lógica de la consulta de autenticación.

#### Clasificación OWASP Top 10

**A03:2021 - Injection (SQL Injection)**: La aplicación construye consultas SQL mal hechas; permite que un atacante manipule la lógica de la base de datos.

#### Pasos de explotación

Primero lo que hice fue irme a la sección de login, e inteté un SQL Injection `'or 1=1--`.

![Comando docker ps](loginAdmin1.png)

Después de hacer click en el LOGIN me aparece el mensaje de éxito:

![Comando docker ps](loginAdmin2.png)

**Explicación**: La inyección `'or 1=1--` cierra la cadena del email y agrega una condición que siempre es verdadera (`1=1`), mientras que `--` comenta el resto de la consulta SQL, efectivamente bypasseando la validación de contraseña.

#### Recomendación de corrección

1. **Usar consultas con parámetros** que separen los datos de la lógica SQL.

2. **Validar y sanitizar todas las entradas** antes de usarlas en consultas.

4. **Implementar autenticación de múltiples factores (MFA)** como capa adicional de seguridad.

###  3. Desafío J3: Login Bjoern

_"Log in with Bjoern's OWASP user account (bjoern@owasp.org) with the original answer to his security question."_

#### Descripción del defecto

La aplicación utiliza preguntas de seguridad como mecanismo de recuperación de contraseña, pero la información requerida (nombre de la mascota) está disponible públicamente en redes sociales y otros medios. Esto representa una debilidad en el proceso de autenticación basado en **OSINT (Open Source Intelligence)**.

#### Clasificación OWASP Top 10

**A07:2021 - Identification and Authentication Failures**: El mecanismo de recuperación de contraseña depende de información que puede ser fácilmente obtenida mediante búsqueda pública, sin algun otro tipo de verificación.

#### Pasos de explotación

Fui a la sección de login devuelta (hice logout porque habia entrado como admin antes) y puse que olvidé la contraseña, de ahí puse su mail, y si te fijas en sus redes sociales, aparece el nombre de su mascota que es Zaya, así que usas ese nombre en la sección de *secutiry question* y cambias la contraseña por una cualquiera:

![Comando docker ps](loginBjoern.png)

#### Recomendación de corrección

1. **Eliminar o reforzar las preguntas de seguridad**: No depender únicamente de información que puede estar públicamente disponible.

2. **Implementar autenticación de dos factores (2FA)** para recuperación de contraseña, enviando un código a un dispositivo confiable.

3. **Usar enlaces de recuperación con tokens únicos y temporales** enviados por email, con expiración de tiempo limitada.

###  4. Desafío J4: Admin Registration

_"Register as a user with administrator privileges."_

#### Descripción del defecto

La API de registro no valida los campos que pueden ser enviados en la petición. Esto permite que un atacante agregue campos adicionales como `"role": "admin"` en el payload JSON.

#### Clasificación OWASP Top 10

**A01:2021 - Broken Access Control**: La aplicación no implementa controles adecuados para prevenir que usuarios normales se asignen roles privilegiados.

#### Pasos de explotación

Voy a la sección del LOGIN y a la sección _not yet a costumer?_ y relleno todos los campos:

![Comando docker ps](adminReg1.png)

Luego una vez que cliqueo Register, me fijo en un post de users y le copio el cURL y lo importo en el postman donde modifico el body para que tenga el rol de admin:

![Comando docker ps](adminReg2.png)

Verifico que se haya completado el desafío:

![Comando docker ps](adminReg3.png)

**Payload modificado**:
```json
{
  "email": "ernesto@admin.com",
  "password": "123456",
  "passwordRepeat": "123456",
  "securityQuestion": {...},
  "securityAnswer": "answer",
  "role": "admin"
}
```

#### Recomendación de corrección

1. **Que solo se acepten campos específicos en el registro**

2. **Nunca permitir que el usuario defina su propio rol**: Los roles deben ser asignados exclusivamente por el sistema o administradores autorizados.

###  5. Desafío J6: View Basket

_"View another user's shopping basket."_

#### Descripción del defecto

La aplicacion permite acceder a recursos de otros usuarios simplemente cambiando el identificador en la URL. No existe validación para verificar que el carrito solicitado pertenezca al usuario autenticado.

#### Clasificación OWASP Top 10

**A01:2021 - Broken Access Control**: La aplicación no verifica que el usuario tenga autorización para acceder al recurso solicitado (carrito de compras).

#### Pasos de explotación

Inicié sesión y agregué algunos productos a mi carrito, una vez tuve productos, entré al DevTools y me fijé que haya alguna petición GET a algo como **/rest/basket/[número]**:

![Comando docker ps](viewBasket1.png)

Una vez lo encontré, cope el cURL y lo pegué a mi postman pero cambiando el número del basket en la url (el mío era el 1 como se ve en la foto anterior).
![Comando docker ps](viewBasket2.png)

Una vez le hago send, verifico que el desafío se haya completado.

![Comando docker ps](viewBasket3.png)

#### Recomendación de corrección

1. **Implementar validación de autorización en el servidor**:

2. **Asociar recursos al usuario en sesión**: Consultar baskets usando el ID del usuario autenticado, no el ID del basket directamente

---

## Ejecucion de Crapi en un ambiente Dockerizado

1.  Instalar docker-compose

    ``` bash
    sudo curl -SL https://github.com/docker/compose/releases/download/v2.11.2/docker-compose-linux-x86_64 -o /usr/local/bin/docker-compose
    ```

    Darle permisos de ejecución al archivo

    ``` bash
    sudo chmod +x /usr/local/bin/docker-compose
    ```

2.  Descargar y ejecutar crapi en docker utilizando los siguientes comandos

    ``` bash
    curl -o docker-compose.yml https://raw.githubusercontent.com/OWASP/crAPI/develop/deploy/docker/docker-compose.yml
    ```

    ``` bash
    sudo VERSION=develop docker-compose pull
    ```

    ``` bash
    sudo VERSION=develop docker-compose -f docker-compose.yml --compatibility up -d
    ```

3.  Comprobar que el crapi quedo funcionando corriendo el siguiente comando
    ``` bash
    sudo docker ps
    ```

    crapi estaría corriendo en el puerto 8888
    ![Comando docker ps](crAPI.png)

---

## Desafíos OWASP crAPI

###  1. Desafío C1: Find the location of another user's vehicle

_"Leak sensitive information of another user's vehicle"_

#### Descripción del defecto

La API de vehículos presenta una vulnerabilidad de **IDOR (Insecure Direct Object Reference)** similar al desafío J6. Al manipular el identificador del vehículo en la petición, es posible acceder a información sensible de vehículos de otros usuarios, incluyendo ubicación, VIN, modelo y datos del propietario.

#### Clasificación OWASP API Top 10

**API1:2023 - Broken Object Level Authorization**: La API no valida que el usuario autenticado tenga permisos para acceder a los datos del vehículo solicitado, permitiendo fuga de información sensible.

#### Pasos de explotación

Primero lo que hice fue registrar una cuenta en crAPI y agregar un vehículo. Después entré al DevTools y me fijé que haya alguna petición GET que consulta información del vehículo (algo como `/identity/api/v2/vehicle/[ID]/location`).

Una vez lo encontré, copié el cURL y lo pegué a mi Postman incluyendo el token de autorización. Después modifiqué el ID del vehículo en la URL, probando con diferentes números (1, 2, 3, 4, etc.).

Cuando encontré un ID válido de otro usuario, la API me devolvió información completa del vehículo incluyendo ubicación (latitud/longitud), VIN, modelo y marca, e información del propietario.

```
GET /identity/api/v2/vehicle/5/location
```

#### Recomendación de corrección

1. **Implementar verificación de propiedad del recurso**

---

###  2. Desafío C2: Reset the password of a different user

_"Abuse the password recovery flow process."_

#### Descripción del defecto

El flujo de recuperación de contraseña presenta múltiples vulnerabilidades: tokens predecibles, falta de validación del destinatario, o exposición del código/token en la respuesta de la API. Esto permite que un atacante resetee la contraseña de otras cuentas sin tener acceso a su email.

#### Clasificación OWASP API Top 10

**API2:2023 - Broken Authentication**: El mecanismo de recuperación de contraseña no implementa controles suficientes para verificar la identidad del solicitante, permitiendo toma de control de cuentas.

#### Pasos de explotación

Primero lo que hice fue cerrar sesión y navegar a "Forgot Password". Después ingresé el email de la víctima (ejemplo: `victim@example.com`) y entré al DevTools para interceptar la petición POST de solicitud de recuperación.

Copié el cURL y lo pegué en Postman. Al analizar la respuesta JSON, me fijé que tiene un código OTP de 4 dígitos (que es vulnerable a fuerza bruta).

Una vez obtuve el token/código, lo usé para establecer una nueva contraseña.

```json
{
  "message": "Reset token sent",
  "reset_token": "abc123xyz789"
}
```

#### Recomendación de corrección

1. **Nunca incluir tokens en respuestas de API**: Los tokens deben enviarse únicamente por email al propietario de la cuenta.

2. **Implementar expiración temporal** (15-30 minutos) y uso único de tokens.

3. **Usar códigos OTP de 6-8 dígitos mínimo** con máximo 3 intentos.

---

###  3. Desafío C3: Get an item for free

_"Return a product"_

#### Descripción del defecto

El endpoint de devolución de productos presenta vulnerabilidades en la lógica de negocio que permiten manipular el proceso para obtener reembolsos indebidos. Esto puede incluir: devolver productos múltiples veces, devolver productos no comprados (IDOR), o manipular cantidades/montos en la petición.

#### Clasificación OWASP API Top 10

**API6:2023 - Unrestricted Access to Sensitive Business Flows**: La API no implementa controles adecuados sobre flujos de negocio críticos como devoluciones.

#### Pasos de explotación

![Comando docker ps](return1.png)

Primero lo que hice fue comprar un producto en la tienda crAPI. Después fui a "Past Orders" e inicié una devolución. Entré al DevTools y intercepté la petición POST a `/workshop/api/shop/orders/return_order?order_id=X`.

Copié el cURL y lo pegué a Postman. Después envié la misma petición de devolución varias veces (sin modificar nada). Al explotar exitosamente, el balance de mi cuenta aumentó sin haber devuelto realmente el producto.

#### Recomendación de corrección

1. **Validar propiedad del pedido**

2. **Prevenir devoluciones duplicadas**

---

###  4. Desafío C4: Increase your balance by $1,000 or more

_"Find a way to get refunded over $1,000"_

#### Descripción del defecto

La aplicación no valida adecuadamente los montos en las devoluciones de productos, permitiendo que un atacante manipule cantidades o precios para obtener reembolsos superiores al valor original de la compra.

#### Clasificación OWASP API Top 10

**API6:2023 - Unrestricted Access to Sensitive Business Flows**: La API no implementa validación suficiente sobre los montos de reembolso, permitiendo manipulación de valores monetarios. También relacionado con **API3:2023 - Broken Object Property Level Authorization**.

#### Pasos de explotación

Primero lo que hice fue comprar varios productos en la tienda crAPI. Después fui a "Past Orders" y busqué la opción de devolución. Entré al DevTools y intercepté la petición POST de devolución.

Copié el cURL y lo pegué en Postman. En el body de la petición modifiqué la cantidad a devolver.

![Comando docker ps](increase.png)

#### Recomendación de corrección

1. **Validar en el servidor que la cantidad a devolver no exceda la cantidad comprada**

---

###  5. Desafío C5: SSRF

_"Make crAPI send an HTTP call to 'www.google.com' and return the HTTP response"_

#### Descripción del defecto

La aplicación es vulnerable a **SSRF (Server-Side Request Forgery)**, permitiendo que un atacante haga que el servidor realice peticiones HTTP a dominios arbitrarios. Esto puede usarse para acceder a recursos internos, escanear redes privadas, o como en este caso, hacer peticiones a sitios externos.

#### Clasificación OWASP API Top 10

**API7:2023 - Server Side Request Forgery**: La aplicación permite que usuarios controlen URLs a las que el servidor hace peticiones, sin validación del destino.

#### Pasos de explotación

Primero lo que hice fue buscar funcionalidades que permitan ingresar URLs, como *Contact Mechanic*.

Entré al DevTools y busqué peticiones que acepten parámetros de URL. Una vez encontré el endpoint vulnerable intercepté la petición.

Copié el cURL a Postman y modifiqué el parámetro de URL agregando el parámetro EPSILON y cambiando el valor a `http://www.google.com`.

Al enviar la petición, la respuesta del servidor incluyó el contenido HTML de Google, demostrando que el servidor hizo la petición externa.

```
{
  "url": "http://www.google.com",
  "EPSILON": "test"
}
```

#### Recomendación de corrección

1. **Solo aceptar URLs de dominios confiables**

---

