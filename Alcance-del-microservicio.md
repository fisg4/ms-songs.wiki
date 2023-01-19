El microservicio de Canciones (ms-songs) es el responsable de gestionar todas las peticiones de búsqueda de canciones (*Song*) de los usuarios de la aplicación. En concreto, se podrán servir datos que persisten en el sistema o que proceden de otros servicios externos. También se gestionan los "likes" (*Like*) que cada una de estas canciones recibe por parte de los usuarios, información esencial a la hora de conectar a usuarios entre sí.

## Schemas

### Song

```
{
  title: { type: string },
  artists: { type: string },
  releaseDate: { type: Date },
  albumCover: { type: string },
  audioUrl: { type: string },
  videoUrl: { type: string },
  lyrics: { type: string },
  spotifyId: { type: string },
  likes: { type: [ObjectId] },
  id: { type: ObjectId }
}
```

### Like

```
{
  song: { type: ObjectId },
  user: { type: Object },
  date: { type: Date },
  id: { type: ObjectId }
}
```

## Endpoints

**Main endpoint**: /music/api/[version: v1, v2,...]

### Songs

**Class endpoint**: /songs

* GET /songs
* GET /songs?title
* GET /songs/:id
* GET /songs/spotify?title
* POST /songs
* POST /songs/ticket
* PUT /songs/:id
* DELETE /songs/:id

### Likes

**Class endpoint**: /likes

* GET /likes/:userID
* GET /likes/:songID
* POST /likes
* DELETE /likes/:id

## Integración con APIs internas
**Canciones** se conecta directamente con las APIs de Soporte y Usuarios. Estas integraciones se realizan en los siguientes casos:

* Un usuario encuentra un videoclip erróneo dentro de una canción. El usuario realiza una propuesta de cambio insertando una url válida ([POST ticket](https://github.com/fisg4/ms-songs/blob/main/routes/songs.js#L130) a Canciones). Este solo debe insertar la nueva url, e internamente el microservicio de canciones setea el resto de atributos necesarios para enviar un ticket a Soporte.
  * (Support) [POST ticket](https://github.com/fisg4/ms-songs/blob/main/services/support.js#L4)

* Un usuario encuentra una canción que le gusta y quiere mostrarlo a través de un "like". Al clicar en el botón del corazón, se realiza la petición [POST like](https://github.com/fisg4/ms-songs/blob/main/routes/likes.js#L43) a Canciones. Internamente se realiza una petición al servicio de Usuarios para comprobar que el id de usuario que llega pertenece a un usuario real de la base de datos de Usuarios.
  * (Users) [GET user](https://github.com/fisg4/ms-songs/blob/main/services/users.js#L4)

## Integración con API externa
**Canciones** consume la API de Spotify para obtener datos de las canciones y guardarlas en la base de datos del microservicio. Concretamente, cuando un usuario busca una canción en el sistema y no la encuentra en la base de datos de Canciones, tiene la opción de realizar la misma búsqueda en el respositorio de canciones de Spotify. Una vez el usuario encuentra la canción deseada, puede añadirla al sistema mediante un botón (+). Al clicar el botón de añadir, se realiza la petición [POST song](https://github.com/fisg4/ms-songs/blob/main/routes/songs.js#L104) a Canciones con los datos extraídos de Spotify.
* (Spotify) [GET songs](https://github.com/fisg4/ms-songs/blob/main/services/spotify.js#L39)