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
    Este comando sirve para desplegar todas las sesiones existentes en el equipo al que estamos conectados, normalmente deberán aparecer 2 sesiones activas, la de la máquina y la de nosotros; **(insertar captura de imagen para mejor aclaración)** esto es de utilidad, ya que nos ayuda a verificar la existencia de alguna sesión que no conozcamos.
