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

***

### Firebase Authentication

Para identificar a un usuario que accede desde un navegador, puedes utilizar cookies o Local Storage para almacenar su identificador único generado automáticamente por Firebase, que se puede obtener utilizando la API de Firebase Authentication.

La forma en que lo haces dependerá del tipo de autenticación que estás utilizando en tu aplicación. Si estás utilizando la autenticación de Firebase, puedes utilizar el objeto firebase.auth().currentUser.uid para obtener el identificador único del usuario actualmente autenticado. Este identificador único se puede utilizar como clave para almacenar información del usuario en la base de datos en tiempo real, y también se puede almacenar en una cookie o Local Storage para identificar al usuario en su navegador.

Por ejemplo, puedes utilizar el siguiente código para almacenar el identificador único del usuario en una cookie:

`javascript`
`Copy code`
`firebase.auth().onAuthStateChanged(function(user) {`
  `if (user) {`
    `document.cookie = "firebase_uid=" + user.uid;`
  `} else {`
    `document.cookie = "firebase_uid=";`
  `}`
`});`

Este código utiliza el método onAuthStateChanged de Firebase Authentication para escuchar los cambios en el estado de autenticación del usuario. Si hay un usuario autenticado, se almacena su identificador único en una cookie llamada "firebase_uid".

Alternativamente, puedes utilizar Local Storage para almacenar el identificador único del usuario en el navegador. Por ejemplo, puedes utilizar el siguiente código para almacenar el identificador único en Local Storage:

javascript
Copy code
firebase.auth().onAuthStateChanged(function(user) {
  if (user) {
    localStorage.setItem("firebase_uid", user.uid);
  } else {
    localStorage.removeItem("firebase_uid");
  }
});
Este código utiliza el mismo método onAuthStateChanged para escuchar los cambios en el estado de autenticación del usuario, y si hay un usuario autenticado, se almacena su identificador único en Local Storage utilizando el método setItem.

De esta manera, puedes utilizar cookies o Local Storage para almacenar el identificador único del usuario en su navegador y utilizarlo para identificar al usuario en tu aplicación. Es importante tener en cuenta que las cookies y Local Storage tienen diferentes consideraciones de seguridad, y deberás evaluar cuál es la mejor opción para tu caso específico.

