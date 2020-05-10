# Bienvenido al wiki twQ103_1920-twq103-Gestión de Almacén!

La aplicación  “Gestión de Almacén” ha sido creada con la idea de disponer de una herramienta básica para gestión de cualquier tipo de almacén, con unos pequeños cambios, pensamos que podría ser adaptada a cualquier necesidad.
Está basada en la idea de que el jefe de logística de una empresa, debe proporciona una herramienta sus empleados con la que en todo momento “sepa que material dispone, donde está y que necesidades de reposición tiene para evitar estar fuera de stock”. Debido a la estructura modular de esta aplicación estos objetivos podrían ser ampliados según necesidades en cualquier momento.
# DESARROLLO DE LA APLICACIÓN:
El desarrollo de la aplicación está basado en un diseño modular, es decir pequeños programas “independientes” que actúan sobre una base de datos única, de forma que puedan ser modificados o ampliados sin que el resto de la aplicación se resienta.
## Fases en el desarrollo:
* Definición de los datos/información necesarios (crear la base de datos).
* Creación de los menús básicos de objetivos.(menú primer y segundo nivel)
* Creación/programación de las aplicaciones de los menús de segundo nivel.

Resumiendo, la fase práctica de programación ha sido crear una serie de programas que podrían trabajan de forma independiente contra un único fichero donde se guardan los datos, y que han sido unidos en el programa

De una forma muy simple podríamos decir que el programa básicamente es un “Struct” que se guarda en un fichero txt, al cual atacan de forma independiente los distintos procedimientos que hemos creado a partir de los menús de segundo nivel.

# OBJETIVOS INICIALES DEL TRABAJO Y DESARROLLO FINAL.
En un principio los objetivos del trabajo era la creación de una aplicación en lenguaje C para la gestión de un almacén tipo, en el que se pudieran dar de alta, baja, modificación consulta de los elementos/artículos existentes en el mismo.
A excepción de la modificación y baja, creemos que lo hemos conseguido, estos objetivos no alcanzados podríamos achacarlos a la falta de tiempo y/o falta de conocimientos necesarios pese haberlo intentado.
Con el fin de compensar estas carencias hemos ampliado objetivos incluyendo:
* Seguridad por contraseña.
* Informes impresos (en ficheros txt).
* Realizar copia de seguridad bajo demanda.
* Visualizar copias de seguridad antiguas.
* Restaurar a partir de una copia de seguridad.
* Un interfaz gráfico intuitivo y atractivo.


# GUÍA DE USO:
En un principio hemos limitado a 100 elementos el programa, pero puede ser ampliado en cualquier momento.
* '#define NA 100 // Numero máximo de artículos a almacenar de nuestro vector de artículos ***se puede cambiar.'

Cuando ejecutamos el programa lo primero que aparece es la rutina de seguridad por contraseña, tenemos tres oportunidades y el programa distingue mayúsculas de minúsculas, si lo superamos nos da la bienvenida pasamos al menú principal o de primer nivel de la aplicación, si por el contrario fallamos dará un mensaje de error y saldrá de la aplicación 

* USUSARIO: UPM
* PASSWORD: 1234

Tanto el usuario como la password se pueden cambiar el programa:
* '#define USUARIO "UPM"    // usuario se puede cambiar'
* '#define CLAVE "1234"		//contraseña se puede cambiar'

![](https://github.com/aigora/twQ103_1920-twq103-gestion_almacen/blob/master/imagenes/password.png)

Una vez superada la fase de seguridad accedemos al menú principal o de primer nivel, donde nos da acceso a los menús de segundo nivel y la opción de salir de la aplicación. 
![](https://github.com/aigora/twQ103_1920-twq103-gestion_almacen/blob/master/imagenes/m_principal.png)
## MENÚ ARTÍCULOS:
![](https://github.com/aigora/twQ103_1920-twq103-gestion_almacen/blob/master/imagenes/m_articulos.png)
### Opción 10. 
Inicializar fichero almacén: tras un mensaje de advertencia color rojo (todos las acciones que pueden ser peligrosas para nuestro programa son en color rojo), el programa crea el fichero “almacen.txt”, si esta creado lo borra y lo crea de nuevo con el artículo que nos pide introducir, si no es la primera vez que inicializamos el programa será conveniente hace una copia de seguridad desde el menú 40.-Mantenimiento // 10.-Copia de seguridad, ya que es muy posible que perdamos todos nuestros datos. 
![](https://github.com/aigora/twQ103_1920-twq103-gestion_almacen/blob/master/imagenes/peligro1.png)
![](https://github.com/aigora/twQ103_1920-twq103-gestion_almacen/blob/master/imagenes/alta_art.png)
Una vez que hemos completado la ficha se crea el fichero y ya estamos en condiciones de poder trabajar con nuestra aplicación. 
### Opción 20.
Con esta opción podemos dar de alta artículos, tiene un bucle que nos invita a cargar más de un artículos.
![](https://github.com/aigora/twQ103_1920-twq103-gestion_almacen/blob/master/imagenes/alta_art.png)