<h1>Redacción de documentos académicos y científicos</h1>

__Índices__

- [Estructura de la memoria](#Estructura-de-la-memoria)
  - [Ejemplos de TFT](#Ejemplos-de-tft)
- [Indicaciones para escribir las distintas subsecciones de la memoria](#Indicaciones-para-escribir-las-distintas-subsecciones-de-la-memoria)
  - [Estado del arte](#Estado-del-arte)
  - [Descripción del sistema o algoritmo](#Descripción-del-sistema-o-algoritmo)
  - [Experimentos y resultados](#Experimentos-y-resultados)
- [Normas de estilo](Normas-de-estilo)
  - [General](#General)
  - [Títulos de sección o capítulos](#Títulos-de-sección-o-capítulos)
  - [Figuras y tablas](#Figuras-y-tablas)
  - [Bibliografía y citas bibliográficas](#Bibliografía-y-citas-bibliográficas)
  - [Índice del documento, de figuras y tablas](#Índice-del-documento,-de-figuras-y-tablas)
- [Redacción en Word](#Redacción-en-Word)
  - [Cómo formatear los títulos de sección o capítulo](#Cómo-formatear-los-títulos-de-sección-o-capítulo)
  - [Cómo referenciar figuras y tablas en Word](#Cómo-referenciar-figuras-y-tablas-en-Word)
  - [Insertar salto de sección en página impar](#Insertar-salto-de-sección-en-página-impar)

# Estructura de la memoria

- Portada
- Abstract
- Índice
- Índice de figuras y tablas (opcional)
- Glosario (opcional)
- Capítulo 1: Introducción
  - Relevancia de la aplicación/solución
  - Problemas que existen 
  - Cómo otros trabajos abordan los problemas (muy resumido, ya que esta información se describirá en detalle en el estado del arte)
  - Propuesta (cómo tu desarrollo/solución es mejor que el resto y descripción muy resumida).
  - Contribuciones.
  - Descripción de secciones/capítulos del resto del documento
- 2 Capítulo: Estado del arte
- 3 Capítulo: Descripción del sistema/algoritmo
- 4 Capítulo: Resultados
  - Métricas
  - Bases de datos
  - Resultados cualitativos
  - Resultados cuantitativos
- Capítulo 5: Conclusiones
- Referencias
- Anexos (opcional)

## Ejemplos de TFT

* [Ejemplos de TFT](https://lima.gti.ssr.upm.es/index.php/s/nD5IW9kK0ia1NLY)

# Indicaciones para escribir las distintas subsecciones de la memoria

## Estado del arte

- Un estado del arte NO es una descripción de artículos o trabajos. Lo correcto es comparar y discutir los trabajos más relevantes, buscando sus puntos comunes, especialmente las ventajas y desventajas. Como parte de dicha comparación, los trabajos se describen muy brevemente (2 o 3 líneas). Dicha comparación, viene mediada por una clasificación de los trabajos en sus aspectos comunes y diferentes. Ejemplos de criterios de clasificación es: por técnicas, por hardware utilizado, por esquemas de procesado, etc.
- El estado del arte tiene que estar orientado para resaltar la idea del trabajo realizado. Idealmente, el estado del trabajo del arte debería concluir en alguna de estas formas:
  - A diferencia de los trabajos anteriores, en este proyecto se propone un sistema ... que mejora los problemas comentados / que carece de las limitaciones antes mencionadas / es el único trabajo que propone o trata ...

## Descripción del sistema o algoritmo

- En esta sección, se realiza primero una breve descripción del sistema o algoritmo, comentado las entradas, módulos (o etapas) y salidas. Incluir además una imagen con un diagrama de bloques del sistema o algoritmo. A continuación se describe en profundidad cada módulo o etapa en diferentes subsecciones.
- No se describe, ni se explica, el código, sino la idea, el algoritmo. 

## Experimentos y resultados

- En esta sección, se describe:
  - Las métricas utilizas.
  - Las bases de datos utilizadas.
  - Los resultados cualitativos. 
  - Los resultados cuantitativos 
- Comentar con detalle las imágenes y tablas de resultados, seleccionando aquellas información que queráis destacar.

# Normas de estilo

## General

- Estilo de escritura impersonal. Evitar primera persona del singular y plural.
  - Ejemplo incorrecto: "we proposed a novel system...".
    - Corrección: "a novel system is proposed..."
  - Ejemplo incorrecto: "these techniques will be applied in our problem".
    - Corrección: "these techniques will be applied in the present problem".
- Empezar cada capítulo en una nueva página impar. Ver [Insertar salto de sección en página impar](#Insertar-salto-de-sección-en-página-impar).
- Definir las siglas de un acrónimo la primera vez que aparecen.
  - Ejemplo: "...one that applies Singular Value Decomposition (SVD) to the dataset with...".
- Si la memoria se escribe en español, evitar términos/palabras anglosajonas. Si a pesar de todo, se quiere usar una palabra inglesa (no se encuentra una traducción válida o no es muy usada en español), escribirla en cursiva o entre comillas.

## Títulos de sección o capítulos

* Formatear los títulos de sección/capítulo con el estilo "Título" y lista numerada jerárquica, para que se numeren automáticamente y se pueda crear el índice automáticamente. Ver [Cómo formatear los títulos de sección o capítulo](#Cómo-formatear-los-títulos-de-sección-o-capítulo).

## Figuras y tablas

- Todas las figuras y tablas deben tener un título numerado (caption), describiendo muy brevemente el contenido. 

- Todas las figuras y tablas tienen que referenciarse (referencia cruzada) y comentarse en detalle en el texto principal. Ver [Cómo referenciar figuras y tablas en Word](#Cómo-referenciar-figuras-y-tablas-en-word).

- El texto incluido en una figura o tabla tiene que tener un tamaño mínimo correspondiente al tamaño del texto base del resto del documento.

- Las figuras y tablas deben estar colocadas preferentemente en la parte superior de una página.

- Errores relacionados típicos:

  - No referenciar las figuras y tablas en el texto principal.
  - Formatear el título de la figura/tabla como texto plano. Debe estar formateado como "Título".
  - Ejemplo con errores:

  ![1558083662370](../../../../../OneDrive%20-%20Universidad%20Polit%C3%A9cnica%20de%20Madrid/_Escritorio-T/Docencia/TFT/Trabajos_Fin_Titulacion_Alumnos.wiki/images/1558083662370.png)

  - Ejemplo sin errores:

  ![1558083691227](../../../../../OneDrive%20-%20Universidad%20Polit%C3%A9cnica%20de%20Madrid/_Escritorio-T/Docencia/TFT/Trabajos_Fin_Titulacion_Alumnos.wiki/images/1558083691227.png)

## Bibliografía y citas bibliográficas

* La bibliografía y las citas bibliográficas se deben crear mediante el procedimiento específico contemplado en Word, no manualmente. Ver por ejemplo: [Crear una bibliografía, citas y referencias]([https://support.office.com/es-es/article/crear-una-bibliograf%C3%ADa-citas-y-referencias-17686589-4824-4940-9c69-342c289fa2a5](https://support.office.com/es-es/article/crear-una-bibliografía-citas-y-referencias-17686589-4824-4940-9c69-342c289fa2a5)[https://support.office.com/es-es/article/crear-una-bibliograf%C3%ADa-citas-y-referencias-17686589-4824-4940-9c69-342c289fa2a5](https://support.office.com/es-es/article/crear-una-bibliografía-citas-y-referencias-17686589-4824-4940-9c69-342c289fa2a5)).

## Índice del documento, de figuras y tablas

* El índice del documento (también llamado tabla de contenidos), de figuras y tablas se deben crear mediante el procedimiento específico contemplado en Word, no manualmente. [Insertar una tabla de contenido](<https://support.office.com/es-es/article/insertar-una-tabla-de-contenido-882e8564-0edb-435e-84b5-1d8552ccf0c0>)

# Redacción en Word

## Cómo formatear los títulos de sección o capítulo

- Seleccionar el texto del título de sección / capítulo.

![1558096764129](../../../../../OneDrive%20-%20Universidad%20Polit%C3%A9cnica%20de%20Madrid/_Escritorio-T/Docencia/TFT/Trabajos_Fin_Titulacion_Alumnos.wiki/images/1558096764129.png)

- Aplicar formato "Título".

![1558096863179](../../../../../OneDrive%20-%20Universidad%20Polit%C3%A9cnica%20de%20Madrid/_Escritorio-T/Docencia/TFT/Trabajos_Fin_Titulacion_Alumnos.wiki/images/1558096863179.png)

- Aplicar formato de lista jerárquica.

![1558096969818](../../../../../OneDrive%20-%20Universidad%20Polit%C3%A9cnica%20de%20Madrid/_Escritorio-T/Docencia/TFT/Trabajos_Fin_Titulacion_Alumnos.wiki/images/1558096969818.png)

## Cómo referenciar figuras y tablas en Word

- Insertar título en imagen / tabla:

  - Click derecho ratón sobre la image/tabla-->Insertar título.

  ![1558083336117](../../../../../OneDrive%20-%20Universidad%20Polit%C3%A9cnica%20de%20Madrid/_Escritorio-T/Docencia/TFT/Trabajos_Fin_Titulacion_Alumnos.wiki/images/1558083336117.png)

  - Seleccionar rótulo y escribir título:

  ![1558083588308](../../../../../OneDrive%20-%20Universidad%20Polit%C3%A9cnica%20de%20Madrid/_Escritorio-T/Docencia/TFT/Trabajos_Fin_Titulacion_Alumnos.wiki/images/1558083588308.png)

- Insertar referencia de la figura / tabla en el texto:

  - Insertar--> Referencia cruzada.

![1558083144778](../../../../../OneDrive%20-%20Universidad%20Polit%C3%A9cnica%20de%20Madrid/_Escritorio-T/Docencia/TFT/Trabajos_Fin_Titulacion_Alumnos.wiki/images/1558083144778.png)

## Insertar salto de sección en página impar

- Seleccionar el final del texto de un capítulo / sección.
- Insertar salto de sección en página impar (diferente a un salto de página).

![1558097515457](../../../../../OneDrive%20-%20Universidad%20Polit%C3%A9cnica%20de%20Madrid/_Escritorio-T/Docencia/TFT/Trabajos_Fin_Titulacion_Alumnos.wiki/images/1558097515457.png)

