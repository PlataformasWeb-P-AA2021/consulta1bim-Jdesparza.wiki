<h1 align="center"> 

    Gestores NoSQL - Neo4j

</h1>

## ¿Quién y para que se usa Neo4j?

Neo4j es una base de datos NoSQL orientada a grafos, es decir que almacena la información en estructuras tipo grafos formadas por nodos y aristas. Y debido a eso diferentes empresas internacionales utilizan Neo4j con diferentes objetivos, como **Ebay** que la usa para la logística de los servicios de entrega (planificación de itinerarios), o **IBM** que la utiliza para el análisis de impacto o recomendaciones en tiempo real en base a los datos.

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_1.png">
</p>

Además, cabe recalcar que existen tres versiones de Neo4J tales como:

* **Community** (de uso libre)
* **Enterprise**
* **Government**

## Arquitectura

Actualmente existen dos arquitecturas diferentes e independientes, para desplegar una base de datos (BD) basada en Neo4j, las cuales son:

* **High Available Cluster**: Fue la primera arquitectura ofrecida por Neo4j, en donde un clúster está compuesto de una instancia principal (máster) y cero o más instancias secundarias (slave), en donde cada una de estas tienen una copia completa de la BD creada en Neo4j. Además de esto se comunican entre ellas para coordinarse y conocer su estado; aquí cabe recalcar que las secundarias comunican con la principal para actualizar sus datos. Sin embargo si la instancia principal deja de estar operativa el resto de instancias votan para determinar cuál va a ser, de entre ellas, la nueva instancia principal.

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_2.png">
</p>

* **Casual Cluster**: Fue introducida en la versión 3.1 de Neo4j, con la finalidad de dotar de una mayor escalabilidad a la BD y una mayor eficiencia de las operaciones de lectura mediante la deslocalización de los nodos, que pueden estar distribuidos en diferentes espacios geográficos y actualmente esta cuenta con dos componentes que son: **Core Servers** que se encarga de salvaguardar los datos, siguiendo el protocolo [Raft](https://raft.github.io/) y **Read replicas** que se encargan de escalar la carga de trabajo de las operaciones de lectura y cada determinado tiempo (milisegundos) lanzan una petición asíncrona a un Core Server para recibir una copia actual de los datos. Aquí cabe mencionar que cuando un cliente efectúa determinadas operaciones de escritura, al realizar una operación de lectura el mismo puede ver los datos que ha escrito, a través de un nuevo componente llamado Casual Consistency.

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_3.png">
</p>

## Modelo de datos

Como ya hemos dicho anteriormente Neo4j es una BD orientada a grafos, las cuales cabe mencionar que se componen de dos elementos que son los **nodos** que representan entidades con un concepto de identidad único y las **relaciones** que representan conexiones o interacciones entre los diferentes nodos, y por lo tanto los nodos como las relaciones pueden contener propiedades, pero solo los nodos pueden tener etiquetas (ninguna o varios) que se utilizan para agruparlos. A continuación se mostrara un ejemplo de BD en Neo4j:

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_4.png">
</p>

**Nota**: En el ejemplo anterior, podríamos definir dos etiquetas: una llamada “personas” (en naranja), que asignaríamos a Laro y Valvanuz, y otra llamada “libros” (en morado), que asignaríamos al nodo restante.

## Criterios de diseño

El proceso de modelado consiste en crear una estructura gráfica que exprese las preguntas que queremos hacer de nuestro dominio, por ello se debe:

1. Identificar las preguntas del dominio.

2. Identificar las entidades y las relaciones que aparecen en estas preguntas.

3. Traducirlas en expresiones **Cypher**.

y en general se debe tener en cuenta que:

* Los nombres comunes se convierten en etiquetas: "usuario" y “libro”.

* Los verbos se convierten en nombres de relación: “leído“, que pueden contener propiedades que indiquen la intensidad de la relación.

* Un nombre propio (nombre de una persona) que se refiere a una instancia (nodo) y sus características se definirán como propiedades.

* Los nombres comunes que se pueden generalizar (personas incluye usuarios, administradores y supervisores) se les asignará una etiqueta.

## Cypher - Lenguaje de consulta y manipulación de datos

Cypher es un lenguaje desarrollado por Neo4j para la creación de BD así como para realizar operaciones de inserción, modificado, borrado y consulta de los datos. Además de lo anterior mencionado, cabe recalcar que Cypher es una lenguaje declarativo inspirado en SQL y orientado a la descripción de patrones en grafos.

### Tipos de datos

Dentro de Cypher, existen dos grupos diferentes de tipos de datos, los cuales son:

* Básicos: 

  * Booleano: puede tomar como valores verdadero o falso.

  * Integer: entero de 64 bits (equivalente al tipo long en Java).

  * Float: coma flotante de 64 bits (equivalente al tipo double en Java).

  * String: valor de tipo texto.

  * List: lista de elementos ordenados (equivalente al tipo list en Java).

  * Map: mapa de pares clave/valor (equivalente al tipo map en Java).

* De estructura:

  * Node: almacena un nodo del grafo con sus propiedades.

  * Relationship: almacena una relación del grafo con sus propiedades.

  * Path: almacena una ruta en el grafo.

### Cypher: crear un nodo con CREATE

La operación CREATE permite crear nuevos nodos.

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_5.png">
</p>

### Cypher: crear relaciones con CREATE y MATCH

La operación CREATE también permite crear relaciones entre nodos, para lo cual las diferentes operaciones CREATE han de ejecutarse juntas para poder acceder a las variables temporales que apuntan a los diferentes nodos creados.

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_6.png">
</p>

### Cypher: consultas con el operador MATCH


* El operador MATCH permite hacer consultas con condiciones sobre los datos de los nodos y sus relaciones. A continuación se muestra un ejemplo en donde se retornara los nodos etiquetados como "persona" y no etiquetados:

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_7.png">
</p>

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_8.png">
</p>

* Al igual que en el SELECT de SQL, la operación MATCH en Cypher permite indicar qué propiedades se quieren mostrar

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_9.png">
</p>

* De igual forma, la operación MATCH en Cypher tiene una cláusula WHERE para expresar condiciones.

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_10.png">
</p>

Por lo general cabe recalcar que se pueden realizar varias consultas y operaciones de SQL en MATCH y de la misma forma se puede hacer uso de sus operadores tales como **OR**, **AND**, **XOR**, **IN**, etc. 

### Cypher: el operador SET

El operador SET puede utilizarse para añadir nuevas propiedades a un nodo, aunque también se puede usar para eliminar propiedades.

* Forma de añadir una nueva propiedad:

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_11.png">
</p>

* Forma de eliminar una propiedad:

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_12.png">
</p>

### Cypher: el operador REMOVE

El operador REMOVE puede usarse para eliminar propiedades, aunque también permite eliminar etiquetas de un nodo.

* Forma de eliminar una propiedad:

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_13.png">
</p>

* Forma de eliminar una etiqueta:

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_14.png">
</p>

### Cypher: el operador DELETE

El operador DELETE puede usarse para eliminar nodos, sin embargo hay que tener en cuenta que para eliminar un nodo primero se debe eliminar sus relaciones, para lo cual es preferible usar el **DETACH** junto al DELETE, para así de esta forma eliminar las dos cosas a la vez.

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_15.png">
</p>

### Cypher: constraints

También Cypher tiene la cualidad de permitirte definir constraints:

* **De unicidad**: Los valores de una propiedad o de un conjunto de ellas no pueden repetirse en nodos que compartan una etiqueta.

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_16.png">
</p>

* **De existencia**: Obliga a que la propiedad exista en todos los nodos con la misma etiqueta.

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_17.png">
</p>

* **De clave** (Node Key): Obliga a que una propiedad o un conjunto de estas existan y sean únicas.

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_18.png">
</p>

### Cypher: índices

Cypher también puede ser usado para definir índices con la cualidad de agilizar consultas:

* **Simples**: Sólo una propiedad es parte del índice. 

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_19.png">
</p>

* **Compuestos**: Varias propiedades forman parte del índice.

<p align="center"> 
    <img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-Jdesparza/blob/main/img/Neo4j_20.png">
</p>

## Ventajas y desventajas de Neo4j

* Ventajas:
  
  * Modelo muy natural para representar datos conectados.

  * Implementa consultas referidas a la estructura en grafo, gracias al uso de algoritmos basados en grafos.

  * Es altamente disponible (HA) y tolerante a la partición (AP), lo que puede hacer que devuelva datos fuera de sync.

* Desventajas:

  * El modelo de datos no está estandarizado.

  * Falta de herramientas para ETL, modelado, etc.

  * Replicación de grafos completos, no de subgrafos (sharding).

## Conclusiones

* El gestor NoSQL Neo4j al ser una base de datos orientada a grafos, nos da la facilidad de encontrar relaciones entre los datos y de la misma forma extraer su verdadero valor.

* Aunque es un gestor de base de datos No SQL, nos da la facilidad de usar consultas y operaciones SQL para añadir mas propiedades a un nodo, y de la misma forma eliminarlos, lo cual vuelve mas flexible el trabajo dentro de la base de datos.