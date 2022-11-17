El microservicio de Canciones (ms-songs) es el responsable de gestionar todas las peticiones de búsqueda de canciones (*Song*) de los usuarios de la aplicación. En concreto, se podrán servir datos que persisten en el sistema o que proceden de otros servicios externos. También se gestionan los "likes" (*Like*) que cada una de estas canciones recibe por parte de los usuarios, información esencial a la hora de conectar a usuarios entre sí.

El microservicio ms-songs forma parte de la siguiente arquitectura:

![arch-microservices](https://user-images.githubusercontent.com/18377908/202404554-4a922dd9-a15a-4ab1-b878-77d6e8ad1476.png)

## Schemas

### Song

```
{
  id: { type: number },
  title: { type: string },
  genre: { type: string },
  date: { type: Date },
  lyrics: { type: string },
  url: { type: string } 
}
```

### Like

```
{
  id: { type: number },
  user: { type: User },
  song: { type: Song }
}
```

## Endpoints

**Main endpoint**: /music/api/[version: v1, v2,...]

### Songs

**Class endpoint**: /songs

* GET /songs
* GET /songs/:id
* GET /songs?title
* POST /songs
* PUT /songs/:id
* DELETE /songs/:id

### Likes

**Class endpoint**: /likes

* GET /likes/:userID
* GET /likes/:songID
* POST /likes
* DELETE /likes/:id
