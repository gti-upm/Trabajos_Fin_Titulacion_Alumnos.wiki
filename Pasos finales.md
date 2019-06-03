<h1>Pasos finales</h1>

A continuación se detallan una serie de pasos a seguir con el fin de tener organizado y localizado todo el material utilizado en el TFT. Deben realizarse **antes del día de la defensa**.

# 1 Subir código a GitHub y fichero de configuración del entorno virtual

Primero, generar un archivo de configuración del entorno virtual creado en Anaconda para la ejecución del código: 

1. Desde una ventana de comandos, entrar en entorno virtual y generar un archivo de configuración `.yml` con los paquetes instalados, mediante el commando: `conda env export > environment.yml`.
2. Copiarlo o moverlo en la raíz del proyecto (junto con el fichero README.md).

Respecto al código, se asume que ya existe un repositorio en GitHub con el nombre del proyecto, donde se han ido subiendo los cambios en el código a lo largo de la realización del TFG. Si no es así, contactar con el tutor.

1. Utilizar el fichero .gitignore para evitar subir archivos innecesarios (especialmente archivos voluminosos).
2. Actualizar el repositorio con la versión final.
3. Modificar el archivo README.md del proyecto para que contenga:
   1. Breve descripción del proyecto.
   2. Sistema operativo donde se ha probado y librerías utilizadas.
   3. Breve descripción de la base datos y su estructura.
   4. Descripción de los pasos a seguir o comandos para ejecutar el sistema en sus diferentes etapas (training, testing, etc.).

Se recomienda ver otros proyectos de GitHub como ejemplo.

# 2 Subir bases de datos, modelos entrenados, memoria y presentación a Lima

Para acceder al servidor de archivos Lima, ir a [https://lima.gti.ssr.upm.es,](https://lima.gti.ssr.upm.es/) hacer *log in* con el usuario y la contraseña del GTI, y acceder a la carpeta con el nombre del proyecto. La estructura de dicha carpeta debe ser la siguiente: 

* `databases/`: debe contener las bases de datos utilizados y / o creadas. Dividir la base de datos en varias subcarpetas y comprimirlas (en formato zip), de manera que cada archivo comprimido no ocupen más de 512MB. Puede que la base datos ya esté divida, por ejemplo, por usuarios, por clases, por experimentos, etc. En ese caso, comprimir cada una de esas carpetas, siempre y cuando no ocupen más de lo especificado antes.

* `models/`: debe contener el mejor modelo entrenado (archivos json y hd5). 

* `TFG / TFM`: debe contener la memoria del TFG / TFM en Word y pdf.

* `Presentación`:  debe contener la presentación en formato PowerPoint.

* `github_files`: debe contener los archivos de apoyo a la wiki de github.

   

