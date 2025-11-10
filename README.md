# Consigna3-Ciberseguridad

# Write-up: Creación de ambiente de pruebas en Ciberseguridad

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

Primero lo que hice fue entrar al localhost y entrar a la sección de feedbacks. Después entré al devTools (command+option+i en mac o f12) y verifiqué que estuviera grabando, después hice el feedback y se ve en la pestaña del network que se hizo efectivamente la consulta (poniendo un rating de 5 estrellas como ejemplo):

![Comando docker ps](feedback1.png)

Después copié la petición:

![Comando docker ps](feedback2.png)

La importé a mi Postman y modifiqué el body para que el rating cambie a 0 estrellas:

![Comando docker ps](feedback3.png)

Una vez que haya mandado el request y me haya dado **OK**, lo verifico yendo al sitio denuevo:
![Comando docker ps](feedback4.png)

###  2. Desafío J2: Login Admin

_"Log in with the administrator’s user account."_

Primero lo que hice fue irme a la sección de login, e inteté un SQL Injection:

![Comando docker ps](loginAdmin1.png)

Después de hacer click en el LOGIN me aparece el mensaje de éxito:

![Comando docker ps](loginAdmin2.png)

###  3. Desafío J3: Login Bjoern

_"Log in with Bjoern’s OWASP user account (bjoern@owasp.org) with the original answer to his security question."_

Fui a la sección de login devuelta (hice logout porque habia entrado como admin antes) y puse que olvidé la contraseña, de ahí puse su mail, y si te fijas en sus redes sociales, aparece el nombre de su mascota que es Zaya, así que usas ese nombre en la sección de *secutiry question* y cambias la contraseña por una cualquiera:

![Comando docker ps](loginBjoern.png)

###  5. Desafío J4: Admin Registration

_"Register as a user with administrator privileges."_

Voy a la sección del LOGIN y a la sección _not yet a costumer?_ y relleno todos los campos:

![Comando docker ps](adminReg1.png)

Luego una vez que cliqueo Register, me fijo en un post de users y le copio el cURL y lo importo en el postman donde modifico el body para que tenga el rol de admin:

![Comando docker ps](adminReg2.png)

Verifico que se haya completado el desafío:

![Comando docker ps](adminReg3.png)

###  4. Desafío J6: View Basket

_"View another user's shopping basket."_

Inicié sesión y agregué algunos productos a mi carrito, una vez tuve productos, entré al DevTools y me fijé que haya alguna petición GET a algo como **/rest/basket/[número]**:

![Comando docker ps](viewBasket1.png)

Una vez lo encontré, cope el cURL y lo pegué a mi postman pero cambiando el número del basket en la url (el mío era el 1 como se ve en la foto anterior).
![Comando docker ps](viewBasket2.png)

Una vez le hago send, verifico que el desafío se haya completado.

![Comando docker ps](viewBasket3.png)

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
    ![Comando docker ps](feedback1.png)

------------------------------------------------------------------------


## Conclusión

