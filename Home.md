# Para que ejecutar nuestro propio SDK de Android:

Para poder realizar modificaciones en la interfaz o de cualquier otro tipo y que se vean reflejadas en la librería, será necesario poder ejecutar y compilar la libreria para poder utilizarla como una dependencia mas en gradle. Para compilar el SDK de Android sera necesario seguir los siguientes pasos:

### Instalar HomeBrew:

Instalar Homebrew para instalar facilmente todos los paquetes que van a ser necesarios, por lo que habra que abrir un terminal y poner lo siguiente:

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

### Instalar JDK 8:

No se puede utilizar un JDK mas moderno, ya que dara un error a la hora de compilar el SDK con el script que viene por defecto, asi que habra que utilizar este JDK. Abrir el terminal y poner las dos siguientes lineas:

``` 
brew tap adoptopenjdk/openjdk
brew install --cask adoptopenjdk8
```

Aqui hay una URL por si acaso hubiera cualquier tipo de problema a la hora de instalar el JDK [URL](https://stackoverflow.com/questions/24342886/how-to-install-java-8-on-mac)

Tras instalar el JDK comprobar si se ha instalado correctamente y si estan las variables de entorno correctamente ajustadas con la siguientes linea en la terminal:

```
java -version
```

y el resultado que devuelva debera de ser algo tal que asi:

```
openjdk version "1.8.0_292"
OpenJDK Runtime Environment (AdoptOpenJDK)(build 1.8.0_292-b10)
OpenJDK 64-Bit Server VM (AdoptOpenJDK)(build 25.292-b10, mixed mode)
```

Si no funciona y el paquete de Java se ha instalado correctamente por parte de Homebrew, se deberan de meter las variables de entorno correctamete, para esto realizar lo siguiente en el terminal:

```
nano ~/.zshenv
```

Tras abrir nano ingresar la siguiente linea:

```
export JAVA_HOME=$(/usr/libexec/java_home)
```

Y pulsar control + x y salir y confirmar que se quiere guardar el resultado, con esto deberia de funcionar correctamente el comando de java -version que se puso arriba, si no es el caso, buscar en google otra manera de añadir las variables de entorno en mac.

### Instalar NPM:

Instalar Node deberia de ser sencillo, tan solo habra que escribir la siguiente linea en la terminal:

```
brew install node
```

y para comprobar que se ha instalado correctamente hacer:

```
npm -v
```

Tras esto y para tener actualizado todo el entorno hacer:

```
brew update
brew upgrade node
```


### Clonar el repositorio:

Acceder a git ya sea con un IDE como Sourcetree o consola y copiar el desde HTTPS o SSH, aqui esta al ruta HTTPS:

```
https://github.com/imbox-technologies/jitsi-meet.git
```

Imaginemos que se ha clonado el repositorio en el mac en la ruta: /usuarios/tuPropioUsuario/jitse-meet, crear aqui dentro las carpetas **tmp** y dentro de esta **repo** para que se pueda acceder a la ruta /usuarios/tuPropioUsuario/jitse-meet/tmp/repo.

Volver a la ruta principal de /usuarios/tuPropioUsuario/jitse-meet y ejecutar en la terminal las siguientes tres lineas una a una (puede tardar unos minutos):

```
npm install 
make 
make dev
```

### Instalar varias dependecias:

Para ejecutar el Script para compilar el SDK, habra que instalar una serie de programas, puede ser que no esten todos en esta guia y que tengan que ser añadidos, pero basicamente sabremos si nos falta algun programa cuando ejecutemos el script y observemos el error y lo busquemos en google, programas que son necesarios a priori:

#### Maven:

```
brew install maven
```

Comprobar si se ha instalado correctamente con:

```
mvn -version
```

Si hay algun problema al hacer este comando, puede ser porque no se hayan instalado correctamente las variables de entorno, aqui se pueden consultar si hay problemas [URL](https://stackoverflow.com/questions/8826881/maven-install-on-mac-os-x)

#### JQ:

```
brew install jq
brew install coreutils
```

#### COREUTILS:

```
brew install coreutils
```

Este comando no deberia de dar problemas y esta dentro del script que ejecutaremos.

#### Git:

Si no se ha intalado previamente git para la terminal habra que instalarlo:

```
brew install git
```

#### Android:

Ademas de tener instalado Android Studio y el sdk de Android, habra que hacer que el adb de Android pueda ser usado desde la terminal, por lo que habra que ponerle las variables de entorno correctamente:
```
nano $HOME/.zshrc

export PATH=$PATH:~/Library/Android/sdk/platform-tools
export ANDROID_HOME=~/Library/Android/sdk
export PATH="$HOME/.bin:$PATH"
export PATH="~/Library/Android/sdk/platform-tools":$PATH
```

Donde ~/Library/Android/sdk sera la ruta de donde tienes instalado el sdk de Android, tras hacer eso comprobar que el ADB funciona simplemente escribiebndo adb en la termianl y comprobando que no devuelve ningun error, si es asi, buscar una posible solucion en esta [URL](https://stackoverflow.com/questions/7609270/not-able-to-access-adb-in-os-x-through-terminal-command-not-found)

### Abrir Proyecto con Android Studio:

Abrir el proyecto con Android Studio, habra que abrir la ruta /usuarios/tuPropioUsuario/jitse-meet/android y dejar que se instalen todos los archivos de gradle.

### Ejecutar Script:

Tras haber hecho todo lo anterior, estamos en disposicion de ejecutar el script para compilar el SDK, para esto hay que ir a la ruta principal desde la terminal que podria ser /usuarios/tuPropioUsuario/jitse-meet y ejecutar la siguiente linea:

```
./android/scripts/release-sdk.sh ./tmp/repo
```

Tras unos minutos debera de haber terminado sin ningun tipo de error, observar bien el flujo de salida de que devuelve el comando ya que es posible que haya algun error y no este resaltado, si es asi buscar el error en Google y repetir el proceso una vez solucionado.

### Resultado Final:

El resultado final estara en la ruta /usuarios/tuPropioUsuario/jitse-meet/tmp/repo por lo que habra que copiarlo y acceder y pegarlo a la carpeta jitsiMaven que esta en Android Studio.

Tras pegar el resultado, ya se puede hacer un rebuild del proyecto y compilar a posteriori la aplicacion para tener todos los cambios que hagamos en el sdk de Jitsi dentro de nuestro proyecto IMBox.

### Webs de consulta:

Si hay un error que no se sabe solucionar, se puede ver esta web como referencia por si contiene informacion al respecto: [URL](https://www.programmersought.com/article/76856740065/)