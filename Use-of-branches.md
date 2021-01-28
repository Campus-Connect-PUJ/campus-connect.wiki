Como programadores, rara vez trabajamos en solitario en un proyecto de gran envergadura. Lo normal es que nos acompañen otros desarrolladores que colaborarán con nosotros mano a mano. A veces nos encontramos con situaciones como tener que trabajar en funcionalidades nuevas, arreglar bugs críticos, acabar una iteración y tener que juntar todas las funcionalidades que se han desarrollando hasta el momento, o incluso dejar lo que estábamos haciendo para seguir con otra tarea más importante o probar implementaciones.

Estas situaciones descritas anteriormente pueden llegar a ser un calvario si un equipo de desarrollo carece de algún sistema de organización en su repositorio de control de versiones.

Es ahí donde entra en juego la metodología Git flow, que como su nombre indica, es un flujo de trabajo aplicado a un repositorio Git.

Cabe aclarar que para el desarrollo de este proyecto el uso de los comandos "git flow" no serán utilizados. Sin embargo, se estructurará el manejo del repositorio bajo la filosofía de estos procesos. 

# Ramas principales

Todo proyecto, por defecto, debería tener al menos dos ramas infinitas para su desarrollo. Esta metodología define que deben existir dos ramas principales:
* master
* develop
![Ramas principales](https://cleventy.com/wp-content/uploads/2020/03/main-branches-250x377.png)

## Rama master
Contiene cada una de las versiones estables del proyecto. Cualquier commit subido a esta rama debe estar preparado para que se pueda incluir en producción.

## Rama develop
Contiene el código de desarrollo de la siguiente versión planificada del proyecto. En ella se incluirán cada una de las nuevas características que se desarrollen.

# Ramas de apoyo

Junto a las ramas master y develop, existe un conjunto de ramas de apoyo, que como hemos descrito anteriormente, su objetivo es el permitir el desarrollo en paralelo entre los miembros del equipo, la resolución de problemas en producción de forma rápida, etc. A diferencia de las ramas principales, estas están limitadas en tiempo. Serán eliminadas eventualmente. Los diferentes tipos de ramas que se usarán son:

* feature
* release
* hotfix

![Ramas de apoyo](https://cleventy.com/wp-content/uploads/2020/03/git-model-1.png)

## Ramas feature

Estas ramas tienen que surgir de la rama develop. Cada una de estas ramas almacenan código de desarrollo con nuevas características. Típicamente existen solamente en los repositorios locales de los desarrolladores y no en el repositorio origen. Una vez terminado su desarrollo, se incorporarán nuevamente a la rama develop, que contendrá la última versión de código en desarrollo.

Convención de nombres: estas ramas se pueden nombrar de cualquier forma, excepto master, develop, release-*, o hotfix-*.

![Ramas feature](https://cleventy.com/wp-content/uploads/2020/03/feature-branches-136x365.png)

### Crear una rama feature
`$ git checkout -b feature/myfetaure develop
Switched to a new branch "feature/myfetaure"` 

### Finalizar una rama feature
`$ git checkout develop
Switched to branch 'develop'
$ git merge --no-ff feature/myfetaure
Updating ea1b82a..05e9557
(Summary of changes)
$ git branch -d feature/myfetaure
Deleted branch feature/myfetaure (was 05e9557).
$ git push origin develop`

## Ramas release

Como las ramas feature, las ramas release también tienen que surgir de la rama develop. Contienen el código de la versión que se va a liberar próximamente. Es un paso previo y preparatorio para la versión definitiva de producción. En ella se incluye todo el código de develop necesario para el lanzamiento. Puede que contenga algún error pequeño que se debe de arreglar en este momento para no incluirlo en producción. Una vez finalizada la rama, esta se debe incluir tanto en la rama develop como en la rama master.

Convención de nombres: deben de seguir la siguiente convención: release-*, sustituyendo el * por el número de versión (1.1, 2.3, 4.7, etc)

### Crear rama release
`$ git checkout -b release-1.2 develop
Switched to a new branch "release-1.2"
(Hacer las modificaciones necesarias)
$ git commit -a -m "Release version 1.2 of the project"
[release-1.2 74d9424] Release version 1.2 of the project
1 files changed, 1 insertions(+), 1 deletions(-)`

