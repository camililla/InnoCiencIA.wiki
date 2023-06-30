Todos los comandos aquí descritos, deben ser ejecutados en la consola, estando posicionado en la carpeta donde esté alojado Git en su computador. 

## Antes de la hackatón

Lo primero es tener el repositorio clonado en su dispositivo. Para esto tienen que ocupar el comando:

`git clone 'https://github.com/camililla/InnoCiencIA'`

Esto les creará la carpeta con el repo en su dispositivo (en el lugar donde tengan instalado Git), junto con todos los archivos que hayan en el repo. 

## Para añadir cambios. 

###git add

El comando git add lo que hace es subir los cambios realizados a un "staging area". De cierta manera, mapea los cambios realizados para que después puedan ser subidos, pero *NO HACE NINGÚN CAMBIO AL REPO PROPIAMENTE TAL*. Es decir, si solo realizan un git add, en el repo no va a existir ningún cambio aún. 

Se puede ejecutar este comando de diferentes formas:

`git add .`
Este comando agrega todos los archivos que hayan presentado modificaciones al repo. 

`git add [nombre de archivo]`
Agrega solo el archivo que se nombra al repo. Útil cuando se ha trabajado en más de un archivo, pero se quiere hacer commit de solo una parte de ellos. 

###git status

Este comando permite revisar qué archivos están mapeados en el staging area, de manera de saber qué cambios se subirían en caso de hacer un commit. 

###git commit

Este comando permite subir todos los cambios guardados en el staging area a la rama que se desee. Es lo que realmente hará que los cambios subidos se reflejen en el repositorio. 

Si solo se utiliza el comando `git commit` se abrirá un editor de texto que te pedirá escribir un pequeño texto que 


