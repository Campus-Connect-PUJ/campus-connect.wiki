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
`$ git checkout -b feature/myfetaure develop`

`Switched to a new branch "feature/myfetaure"` 

### Finalizar una rama feature
`$ git checkout develop`

`Switched to branch 'develop'`

`$ git merge --no-ff feature/myfetaure`

`Updating ea1b82a..05e9557`

`(Summary of changes)`

`$ git branch -d feature/myfetaure`

`Deleted branch feature/myfetaure (was 05e9557).`

`$ git push origin develop`

## Ramas release

Como las ramas feature, las ramas release también tienen que surgir de la rama develop. Contienen el código de la versión que se va a liberar próximamente. Es un paso previo y preparatorio para la versión definitiva de producción. En ella se incluye todo el código de develop necesario para el lanzamiento. Puede que contenga algún error pequeño que se debe de arreglar en este momento para no incluirlo en producción. Una vez finalizada la rama, esta se debe incluir tanto en la rama develop como en la rama master.

Convención de nombres: deben de seguir la siguiente convención: release-*, sustituyendo el * por el número de versión (1.1, 2.3, 4.7, etc)

### Crear rama release
`$ git checkout -b release-1.2 develop`

`Switched to a new branch "release-1.2"`

`(Hacer las modificaciones necesarias)`

`$ git commit -a -m "Release version 1.2 of the project"`

`[release-1.2 74d9424] Release version 1.2 of the project`

`1 files changed, 1 insertions(+), 1 deletions(-)`

### Finalizar una rama release
Primero debemos actualizar la rama master.
`$ git checkout master`

`Switched to branch 'master'`

`$ git merge --no-ff release-1.2`

`Merge made by recursive.`

`(Summary of changes)`

`$ git tag -a 1.2`

A continuación, debemos guardar esos cambios en la rama develop.

`$ git checkout develop`

`Switched to branch 'develop'`

`$ git merge --no-ff release-1.2`

`Merge made by recursive.`

`(Summary of changes)`

Una vez integrada la rama tanto en master como en develop eliminaremos la rama en el repositorio local.

`$ git branch -d release-1.2`

`Deleted branch release-1.2 (was ff452fe).`

## Ramas hotfix

Estas ramas surgen de la rama master. Contienen una versión de producción con un error que se desea arreglar urgentemente. Una vez arreglado el error, se incluye el contenido de esta rama en las ramas master y develop para subsanar el error. Además, hay que marcar la versión arreglada de producción con un tag en la rama master.

Convención de nombres: deben de seguir la siguiente convención: hotfix-*, sustituyendo el * por el número de la revisión (1.1.5, 2.3.1, 4.7.9, etc)

![Ramas hotfix](https://cleventy.com/wp-content/uploads/2020/03/hotfix-branches-250x337.png)

### Crear una rama hotfix

`$ git checkout -b hotfix-1.2.1 master`

`Switched to a new branch "hotfix-1.2.1"`

`(Hacer las modificaciones necesarias)`

`$ git commit -a -m "Bumped version number to 1.2.1"`

`[hotfix-1.2.1 41e61bb] Bumped version number to 1.2.1`

`1 files changed, 1 insertions(+), 1 deletions(-)`

### Finalizar una rama hotfix
Primero debemos actualizar la rama master y etiquetarla.

`$ git checkout master`

`Switched to branch 'master'`

`$ git merge --no-ff hotfix-1.2.1`

`Merge made by recursive.`

`(Summary of changes)`

`$ git tag -a 1.2.1`

A continuación debemos incluir el hotfix en develop también.

`$ git checkout develop`

`Switched to branch 'develop'`

`$ git merge --no-ff hotfix-1.2.1`

`Merge made by recursive.`

`(Summary of changes)`

Una vez integrada la rama tanto en master como en develop eliminaremos la rama en el repositorio local.

`$ git branch -d hotfix-1.2.1`

`Deleted branch hotfix-1.2.1 (was abbe5d6).`


Tomado de: [Qué es Git flow y cómo funciona ](https://cleventy.com/que-es-git-flow-y-como-funciona/)

# Uso en el proyecto Campus Connect 
Tomando en cuenta lo descrito anteriormente se procederá a explicar la implementación de esto en el proyecto Campus Connect. 

## Rama master
En esta rama se encontrarán las _versiones estables del proyecto_. **No** todos los integrantes del proyecto podrán hacer cambios sobre esta rama. Por cada una de los sprints debería existir al menos un commit en esta rama. 

## Rama develop  
La rama develop contendrá _los commits presupuestados para la siguiente versión_. Se compondrá de los merge de las ramas de apoyo para conformar asi uno de los commits de la rama master. _El nombre de la rama develop será "develop-*" cambiando el * por el número de la versión de develop que se está trabajando_. Cuando los cambios en esta rama ya sean consistentes y se obtenga una versión estable se procede a realizar el merge con la rama master. 

## Ramas de apoyo 
Para simplificar un poco el uso de las ramas de apoyo descritas anteriormente se decide utiliza dos tipos de ramas de esta categoria: las ramas feature y las ramas hotfix; las cuales se explicarán a continuación.  

### Rama feature 
Esta será el tipo de rama sobre el cual se realice la mayor cantidad de trabajo. _En esta se encontrarán cada uno de los commits realizados por cada integrante del grupo sobre una funcionalidad en específico_. 

**Se creará una rama por funcionalidad** y, al realizar el merge con la rama de develop correspondiente, dicha rama de feature no se volverá a utilizar. _La nomenclatura de este tipo de ramas será de la forma "ft-*" reemplazando * por el nombre de la funcionalidad definida en reuniones posteriores_. 

Importante resaltar que cada rama de funcionalidad creada debe ser subida al repositorio en Github, si se desea contar con una rama de trabajo local puede tener cualquier otro nombre pero se debe subir el trabajo realizado a la rama tipo feature definida para ese trabajo. _El integrante asignad@ es el responsable de la creación de la rama correspondiente_ y de avisar cuando se pueda realizar el merge a la rama develop correspondiente.  

### Rama hotfix 
Las ramas hotfix serán usadas sobre la rama master para corregir errores pequeños de forma rápida. _La nomenclatura de estas ramas será "hf-*" cambiando el * por un nombre describiendo el error corregido_. Cada rama de este tipo solo contará con los commits necesarios para corregir el error definido. Si el error requiere un trabajo mayor se debe crear una rama tipo feature y arreglar la funcionalidad en esa rama para que sea agregada en la siguiente versión de la aplicación. 