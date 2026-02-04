# Taller Persistencia

## Enlaces de interés

- [BookstoreBack](https://github.com/Uniandes-isis2603/bookstore-back) -> Repositorio de referencia para el Back
elegimos para el caso de genero y pelicula la relacion de ManytoMany debido a que en el uml del ejercicio podemos ver en la cardinalidad de ambos extremos el asterisco, lo cyal significa que los generos tienen muchas peliculas y las peliculas tienen muchos generos. de director a movie y viceversa tenemos una relacion one to many y many to one debido a la cardinalidad donde vemos que un director puede manejar muchas peliculas pero una las peliculas solo pueden tener un director. en el caso de movie y script vemos que las peliculas pueden tener unicamente un script.
MAPPED BY funciona para resaltar el dueño de esa relacion. ademas funciona bien en la app para que no cree una relacion que ya existe. por ejemplo, en el caso del director y la pelicula. al hacer la tabla la pelicula tendra solo un id del directior, si fuera al reves serian muchos id de peliculas y no seria util