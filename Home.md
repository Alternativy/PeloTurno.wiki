## Main branch

### To-do:

- Agregar validadores a los input del formulario html

- Un poco mas de margin entre los diferentes inputs 
- Probar un borde mas redondeado al conteiner amarillo
- Poner blur al background cancha de bafield.
- Agregar logo en el nav-bar header y cambiar tipo de fuente a 'Peloturno'.
- Nav-bar boton de menu responsive mobile (ver plantilla bootstrap)

***

## Develop branch

* Conectar React con app de firebase y base de datos Realtime.
* Enviar formulario a base de datos Realtime y guardarlo, luego generar una sesion con un codigo unico, para redirigir al usuario a ese link.
* Al abrir la pagina aparece Crear partido o Unirse a un partido.

***
### Ver referencia
[https://valoplant.gg/](https://valoplant.gg/)

***

### Sección Partido

* Input que pide ingresar nombre..
* La informacion de cada nombre de jugador se va a almacenar en la base de datos, con un color random que no se repitey un id.
* El creador del partido o admin va a poseer una clave que se almacena en su navegador (local storage o cookies), que va a identificar si posee los permisos para editar la informacion del partido, eliminar miembros, dar permisos a otros miembros. etc...
* Arriba de todo se ve el codigo de la sala y un link para copiar y compartir.
* Luego parece un recuadro con los datos del partido: lugar,fecha, hora, precio, etc.
* Debajo una lista de los jugadores de Equipo1 y Equipo2,
* Al costado un dibujo de una cancha, donde se ven circulos que representan los jugadores. (donde se permite arrastrar los circulos y dibujar sobre la cancha con un lapiz).
* Abajo de todo un chat..

***

### Boton Unirse a un partido

* Abre un modal para ingresar el id del partido y un nombre.
* Se guarda este nombre en la base de datos con un color random y se asigna a uno de los dos equipos que posea menos jugadores.
* Debajo de la seccion Partido, cada jugador tiene la opcion de 'Abandonar la sala'.
* Boton 'Pedir cambio de equipo'. Crea un aviso al lado del nombre del jugador para avisarle al admin que quiere cambiar de equipo.
* Todos los jugadores tienen la posibilidad de escribir en el chat. 
* 

