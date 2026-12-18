# SVARD: Guia para acceso a una maquina a través de terminal Ubuntu usando remmina.
## **METODOS DE ACCESO**
  Para generar los accesos a la máquina de preferencia es necesario tener previamente instalado el sistema operativo        ***Linux***, en nuestro caso es ***Ubuntu***, en la máquina que vamos a usar para conectarnos a la otra máquina.

  Una vez ya instalado en nuestro equipo el sistema operativo, usaremos los siguientes pasos:
  ## Pasos para el acceso
  - Paso 1: Abre la terminal de Windows Power Shell.
  - Paso 2: Cambia la distribución de la terminal a Ubuntu. Tal como se muestra en la imagen.
    
    <img width="951" height="513" alt="image" src="https://github.com/user-attachments/assets/065fb041-7ab7-4d59-b5ce-e1b8f2adb509" />
    
    Al final te tendrá que aparecer asi:
    
    <img width="731" height="417" alt="image" src="https://github.com/user-attachments/assets/264ec197-d317-41ed-8b6a-36786913f220" />

  - Paso 3: Ya en la terminal ingresa los siguientes comandos:
    ```bash
    ssh <usuario>@<direccion_ip>
    ```
    Este comando sirve para conectar nuestra máquina a una sesión del equipo receptor. Dependiendo el equipo, pedirá que ingresemos un password de administrador para hacer una correcta conexión, pero una vez ya hecho eso posteriormente ingresaremos el siguiente comando:
    ```bash
    sudo loginctl list-sessions
    ```
    Este comando sirve para desplegar todas las sesiones existentes en el equipo al que estamos conectados, normalmente deberán aparecer 2 sesiones activas, la de la máquina y la de nosotros

    <img width="610" height="122" alt="image" src="https://github.com/user-attachments/assets/fdb0231c-fe51-4e16-9096-af4c75185eeb" />
    
     Esto es de utilidad, ya que nos ayuda a verificar la existencia de alguna sesión que no conozcamos. Para este caso, los números que aparecen hasta el inicio son la sesiones que tiene activas, además en el apartado de STATE indica el estado de las sesiones de hecho, en la parte de abajo te indica el número de sesiones.

     <img width="251" height="40" alt="image" src="https://github.com/user-attachments/assets/aabb56fb-0c89-40e7-8d05-3a5e199e19e7" />

    En esta parte podemos usar dos comandos para eliminar o cerrar las sesiones del equipo que estamos ingresando, el primero nos ayuda a cerrar sesión por sesión y es:
     ```bash
     sudo loginctl terminate-session <name>
     ```
    Sí tenemos duda en saber que sesión cerrar este comando nos ayuda a saber que sesión es de nosotros, pero para nuestro fin necesitaremos cerrar ambas.
    
    <img width="713" height="206" alt="image" src="https://github.com/user-attachments/assets/b60da6ee-888d-474c-a3a2-3cb53cd00aac" />

    El otro comando que podemos ayudar a cerrar todas las sesiones es similar al comando anterior solo que aquí modificaremos lo siguiente, el comando a usar será:
    ```bash
    sudo loginctl terminate_user <name>
    ```
    Este comando es definitivo para cerrar todas las sesiones.

    <img width="735" height="135" alt="image" src="https://github.com/user-attachments/assets/2c773781-61a6-4165-b25d-cfadcc11c160" />

    Al final nos regresa al estado inicial. Una vez realizado esto:

  - Paso 4: En la terminal correr remmina.
    Simplemente colocamos el siguiente comando en la terminal linux:
    ```bash
    remmina
    ```
    <img width="1895" height="636" alt="image" src="https://github.com/user-attachments/assets/c5a81e28-d9a8-4398-aed9-a8b0cbedc428" />
    
    <img width="655" height="438" alt="image" src="https://github.com/user-attachments/assets/6df0e569-be6e-475f-a3d0-b946c2a40a27" />

    En el apartado que dice RDP, vamos a colocar la dirección IP de la maquina a la que nos queremos conectar, y nos pedira colocar el nombre del usuario y la contraseña:
    
    <img width="397" height="170" alt="image" src="https://github.com/user-attachments/assets/be83ae4e-ae89-4618-86df-58c9cc45aaec" />

Y listo eso sería todo ya estamos conectados en la máquina usando ***remmina*** desde una terminal ***Linux*** de otra maquina.

<img width="1060" height="677" alt="image" src="https://github.com/user-attachments/assets/ae54890f-88e4-4bbd-8270-a274aaef7f48" />

    





