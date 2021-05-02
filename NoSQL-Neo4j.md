<h1 align="center"> 

    Gestores NoSQL - Neo4j

</h1>

## ¿Quién y para que se usa Neo4j?

Neo4j es una base de datos NoSQL orientada a grafos, es decir que almacena la información en estructuras tipo grafos formadas por nodos y aristas. Y debido a eso diferentes empresas internacionales utilizan Neo4j con diferentes objetivos, como **Ebay** que la usa para la logística de los servicios de entrega (planificación de itinerarios), o **IBM** que la utiliza para el análisis de impacto o recomendaciones en tiempo real en base a los datos.

Además, cabe recalcar que existen tres versiones de Neo4J tales como:

* **Community** (de uso libre)
* **Enterprise**
* **Government**

## Arquitectura

Actualmente existen dos arquitecturas diferentes e independientes, para desplegar una base de datos (BD) basada en Neo4j, las cuales son:

* **High Available Cluster**: Fue la primera arquitectura ofrecida por Neo4j, en donde un clúster está compuesto de una instancia principal (máster) y cero o más instancias secundarias (slave), en donde cada una de estas tienen una copia completa de la BD creada en Neo4j. Además de esto se comunican entre ellas para coordinarse y conocer su estado; aquí cabe recalcar que las secundarias comunican con la principal para actualizar sus datos. Sin embargo si la instancia principal deja de estar operativa el resto de instancias votan para determinar cuál va a ser, de entre ellas, la nueva instancia principal.

* **Casual Cluster**: Fue introducida en la versión 3.1 de Neo4j, con la finalidad de dotar de una mayor escalabilidad a la BD y una mayor eficiencia de las operaciones de lectura mediante la deslocalización de los nodos, que pueden estar distribuidos en diferentes espacios geográficos y actualmente esta cuenta con dos componentes que son: **Core Servers** que se encarga de salvaguardar los datos, siguiendo el protocolo [Raft](https://raft.github.io/) y **Read replicas** que se encargan de escalar la carga de trabajo de las operaciones de lectura y cada determinado tiempo (milisegundos) lanzan una petición asíncrona a un Core Server para recibir una copia actual de los datos.
