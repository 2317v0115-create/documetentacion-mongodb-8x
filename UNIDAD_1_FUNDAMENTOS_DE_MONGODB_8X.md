# UNIDAD 1: ARQUITECTURA MODERNA, FUNDAMENTOS Y MODELO DOCUMENTAL (MONGODB 8.x)

**Versión de Referencia:** MongoDB Enterprise / Community Server 8.0+ (`mongod` v8.0.x)  
**Cliente Estándar:** `mongosh` (MongoDB Shell v2.3+ basado en motor V8)  
**Motor de Almacenamiento:** WiredTiger 8.x (Arquitectura de ultra-bajo *overhead* y alto *throughput*)  
**Protocolo de Transporte:** MongoDB Wire Protocol (`OP_MSG` sobre TCP/TLS 1.3)
Alumna: Norma Cristobal Martinez 
Docente: Said Jair Guerra Escudero
---

## Bloque 1: Paradigma NoSQL y el Desajuste de Impedancia

### 1.1 Contexto Histórico y el Problema de la Escalabilidad

Durante más de tres décadas, los Sistemas de Gestión de Bases de Datos Relacionales (RDBMS), fundamentados en el modelo matemático relacional propuesto por Edgar F. Codd en 1970 (*"A Relational Model of Data for Large Shared Data Banks"*), constituyeron el estándar indiscutible para la persistencia de datos empresariales. Su arquitectura interna se diseñó bajo las severas restricciones de hardware de las décadas de 1970 y 1980, donde el almacenamiento magnético en disco mecánico era el recurso económico más costoso (medido en miles de dólares por megabyte) y la memoria RAM de acceso aleatorio se medía en kilobytes o unos pocos megabytes.

Esta restricción física impulsó el desarrollo riguroso de la teoría de la **Normalización Relacional** (Primera, Segunda, Tercera Forma Normal y Forma Normal de Boyce-Codd — 3FN/BCNF), cuyo objetivo primordial era eliminar cualquier duplicación física de bytes almacenando cada atributo atómico una única vez y reconstruyendo las entidades lógicas de negocio en tiempo de ejecución mediante el operador algebraico de reunión (`JOIN`).

Sin embargo, a mediados de la década de 2000, el advenimiento de la computación en la nube elástica, las plataformas web interactivas con decenas de millones de usuarios concurrentes, las redes sociales globales, el Internet de las Cosas (IoT) y las cargas de trabajo de Inteligencia Artificial expusieron cuatro limitaciones estructurales insuperables en el paradigma relacional monolítico:

1. **Rigidez de Esquema (*Schema-on-Write*):** En un RDBMS tradicional, cada tabla exige una definición estática de columnas, tipos de datos y restricciones antes de poder insertar la primera tupla. En entornos modernos de desarrollo ágil e integración continua (CI/CD) donde se despliegan cambios varias veces al día, modificar la estructura de una tabla en producción con miles de millones de registros (`ALTER TABLE ADD COLUMN` o cambios de tipo de dato) implica adquirir bloqueos exclusivos de metadatos (*Metadata Locks*), reescribir páginas físicas completas en disco y coordinar ventanas de mantenimiento costosas o complejas herramientas de migración externa (*online schema change* con tablas sombra y triggers).
2. **Barrera del Escalamiento Vertical (*Scale-Up*) frente al Horizontal (*Scale-Out*):** Los motores RDBMS clásicos fueron concebidos para ejecutarse sobre un único nodo SMP (*Symmetric Multiprocessing*) con memoria compartida. Cuando la capacidad de procesamiento, memoria o IOPS de dicho nodo se satura, la única vía nativa es migrar hacia hardware más potente (escalamiento vertical), cuyo coste crece de forma exponencial hasta alcanzar límites físicos infranqueables. Distribuir un RDBMS clásico a través de decenas de servidores *commodity* (escalamiento horizontal) rompe las garantías ACID o degrada drásticamente el rendimiento debido a la necesidad de ejecutar protocolos de confirmación de dos fases (*Two-Phase Commit* — 2PC) y bloqueos distribuidos sobre la red para resolver operaciones `JOIN` entre nodos remotos.
3. **Incapacidad Nativa para Datos Polimórficos y Semiestructurados:** Las aplicaciones modernas consumen y producen flujos de datos heterogéneos (eventos de telemetría de sensores con distintos firmwares, catálogos de comercio electrónico donde cada categoría posee atributos radicalmente distintos, perfiles de usuario enriquecidos, grafos de conocimiento y vectores de *embeddings* para IA). Forzar estas estructuras dentro de tablas planas conduce a antipatrones destructivos como el modelo **EAV (*Entity-Attribute-Value*)** —que destruye el optimizador de consultas y obliga a realizar múltiples `SELF-JOIN`— o tablas con cientos de columnas `NULL` dispersas.
4. **Latencia de Serialización y Desajuste de Memoria:** Los motores relacionales almacenan filas en páginas orientadas a tuplas planas, mientras que los lenguajes de programación modernos operan sobre grafos de objetos jerárquicos en memoria RAM. La traducción continua entre ambos mundos consume entre el 25% y el 40% de los ciclos de CPU de los servidores de aplicaciones.

### 1.2 Teorema CAP y su Reinterpretación en el Teorema PACELC

En el diseño de sistemas distribuidos de almacenamiento, el **Teorema CAP** (formulado inicialmente como conjetura por Eric Brewer en el año 2000 y demostrado formalmente por Seth Gilbert y Nancy Lynch del MIT en 2002) establece que es imposible para un sistema de cómputo distribuido garantizar simultáneamente las siguientes tres propiedades:

* **Consistencia Lineal ($\mathbf{C}$ - *Consistency*):** Toda operación de lectura recibe el valor de la escritura más reciente completada en el sistema, o bien un error. Todos los nodos observan exactamente el mismo estado de los datos en el mismo instante físico global.
* **Disponibilidad Total ($\mathbf{A}$ - *Availability*):** Toda petición enviada a un nodo no fallido recibe una respuesta válida (no errónea), sin garantizar que dicha respuesta contenga la versión más reciente de los datos.
* **Tolerancia a Particiones de Red ($\mathbf{P}$ - *Partition Tolerance*):** El sistema continúa operando a pesar de que la red física entre subconjuntos de nodos pierda paquetes, introduzca latencias arbitrarias o se divida completamente en islas incomunicadas (*Network Split*).

Dado que en cualquier arquitectura distribuida real sobre redes físicas (switches, tarjetas de red, cables submarinos, zonas de disponibilidad en la nube) las particiones de red (**P**) son fenómenos físicos inevitables, el diseñador de sistemas no puede renunciar a **P**. En consecuencia, ante una partición de red, la arquitectura debe optar estrictamente por ser **CP** (sacrificar disponibilidad en la partición minoritaria para preservar la consistencia global) o **AP** (mantener disponibilidad aceptando escrituras en ambas particiones, lo que genera divergencia de datos y requiere mecanismos posteriores complejos de resolución de conflictos como *Last-Write-Wins* mediante relojes físicos no sincronizados o estructuras CRDTs).

No obstante, el Teorema CAP presenta una limitación teórica importante: **guarda absoluto silencio sobre el comportamiento del sistema cuando la red funciona con normalidad** (ausencia de particiones). En el 99.99% del tiempo operativo, la red no está particionada, pero existe una tensión fundamental entre la latencia de respuesta y la consistencia fuerte debido al tiempo físico de propagación de paquetes entre nodos (velocidades de red y sincronización en disco). Para resolver esta ambigüedad, Daniel Abadi (Yale University, 2012) formuló el **Teorema PACELC**:

> *"En caso de partición (**P**), cómo el sistema elige entre disponibilidad (**A**) y consistencia (**C**); de lo contrario (**E** - *Else*), cuando el sistema opera normalmente sin particiones, cómo elige entre latencia (**L** - *Latency*) y consistencia (**C**)."*

```mermaid
flowchart TD
    Start([Operación en Clúster Distribuido MongoDB 8.x]) --> Partition{¿Existe Partición de Red P?}
    
    Partition -- "Sí (Modo P: Fallo de Red)" --> ChoiceP{Prioridad Arquitectónica}
    ChoiceP -- "Consistencia (CP)" --> MongoCP["<b>MongoDB es estrictamente CP</b><br/>La partición con Quórum (Mayoría) sigue operando.<br/>La partición minoritaria rechaza escrituras<br/>para prevenir Split-Brain."]
    ChoiceP -- "Disponibilidad (AP)" --> CassandraAP["Sistemas AP (ej. Dynamo / Cassandra)<br/>Aceptan escrituras en ambos lados<br/>generando estados divergentes."]
    
    Partition -- "No (Modo E: Operación Normal)" --> ChoiceE{Configuración por Operación<br/>writeConcern / readConcern}
    ChoiceE -- "Consistencia Fuerte (EC)" --> MongoEC["<b>Modo EC (Consistencia sobre Latencia)</b><br/>w: 'majority', readConcern: 'linearizable'<br/>Mayor latencia por confirmación de Quórum."]
    ChoiceE -- "Ultra-Baja Latencia (EL)" --> MongoEL["<b>Modo EL (Latencia sobre Consistencia)</b><br/>w: 1, readConcern: 'local'<br/>Respuesta inmediata desde memoria RAM del Primario."]
```

#### Clasificación de MongoDB bajo PACELC: Sistema `PC / EC` Configurable a `PC / EL`

1. **Ante Particiones (`PC`):** MongoDB es arquitectónicamente un sistema **CP**. Mediante su protocolo de consenso derivado de Raft, si un Replica Set de 5 nodos sufre una partición de red que divide los nodos en un grupo de 3 y un grupo de 2, el grupo de 3 posee la mayoría estricta ($Q = 3$) y elige o mantiene un nodo Primario capaz de aceptar escrituras. El grupo minoritario de 2 nodos detecta que no puede alcanzar el quórum de mayoría; si el antiguo Primario quedó aislado en esa minoría, **dimite automáticamente (*Step Down*)** degradándose a Secundario de solo lectura y rechazando cualquier escritura nueva. De este modo, MongoDB elimina por diseño el fenómeno catastrófico de *Split-Brain* (dos nodos Primarios aceptando escrituras contradictorias simultáneamente).
2. **En Operación Normal (`EC` / `EL`):** Cuando no existen particiones, MongoDB proporciona una granularidad excepcional que permite al arquitecto decidir operación por operación entre consistencia fuerte (**EC**, utilizando `writeConcern: { w: "majority" }` y `readConcern: "majority"` o `"linearizable"`) o latencia mínima (**EL**, utilizando `writeConcern: { w: 1 }` y `readConcern: "local"`).

### 1.3 El Desajuste de Impedancia Objeto-Relacional (*Object-Relational Impedance Mismatch*)

En la ingeniería de software moderna, la lógica de negocio se construye utilizando lenguajes orientados a objetos o funcionales (TypeScript, Java, C#, Python, Go, Rust) que manipulan estructuras de datos jerárquicas, encapsuladas y ricas en grafos en memoria. Considere una entidad de negocio fundamental como una **Orden de Compra (`Order`)**: en la memoria RAM de la aplicación, una `Order` es una única estructura cohesiva que contiene sus metadatos principales, un objeto embebido `ShippingAddress`, un arreglo de objetos `OrderItem` y un historial de eventos `AuditTrail`.

Al intentar persistir este objeto en un RDBMS normalizado, surge el **Desajuste de Impedancia Objeto-Relacional**:

* **Descomposición (*Shredding*):** El desarrollador o el framework ORM (*Object-Relational Mapping*, como Hibernate, Entity Framework o Prisma) debe desmantelar el objeto cohesivo en múltiples filas planas distribuidas en 4 o 5 tablas distintas conectadas por claves primarias y foráneas.
* **Problema de Consultas $N+1$:** Una recuperación mal optimizada mediante un ORM ejecuta 1 consulta para obtener la orden principal y $N$ consultas adicionales para hidratar sus colecciones hijas, multiplicando los viajes de red (*Round-Trip Time* — RTT) entre el servidor de aplicaciones y la base de datos.
* **Explosión Cartesiana en `LEFT JOIN` Múltiples:** Si se intenta hidratar una entidad padre con dos colecciones hijas independientes (ej. `direcciones` con $M$ filas y `pedidos` con $P$ filas) en una sola sentencia SQL `LEFT JOIN`, el motor relacional produce un producto cartesiano intermedio de $M \times P$ filas repetidas que deben transmitirse por la red y deduplicarse en la memoria del cliente.
* **Pérdida de Atomicidad Natural:** Actualizar el estado de una orden y añadir un nuevo artículo exige abrir una transacción explícita multi-tabla, adquirir bloqueos de fila en múltiples índices B+ y coordinar el *commit* en múltiples estructuras físicas.

#### Análisis Matemático de Complejidad: `JOIN` Relacional vs. Localidad de Datos (*Data Locality*)

Analicemos el coste computacional y de Entrada/Salida (E/S) de recuperar un agregado lógico compuesto por una entidad raíz y $K$ subentidades relacionadas (por ejemplo: usuario, direcciones, últimos pedidos y líneas de detalle), donde cada tabla relacional $i \in \{1, \dots, K\}$ contiene $N_i$ registros indexados mediante un árbol B+ de factor de ramificación $B$.

En un **RDBMS normalizado**, la reconstrucción de la entidad completa requiere ejecutar operaciones de reunión (`Nested Loop Join` o `Index Lookup Join`) navegando a través de $K$ árboles B+ independientes y realizando saltos aleatorios en páginas de disco o búferes de memoria (*Random I/O Seeks*):

$$
T_{\text{RDBMS}} = \sum_{i=1}^{K} \left( C_{\text{B+Tree}}(N_i) + R_i \cdot C_{\text{page\_fetch}} \right) + C_{\text{CPU\_join}}\left(\prod_{i=1}^{K} R_i\right)
$$

Donde:
* $C_{\text{B+Tree}}(N_i) = \mathcal{O}(\log_B N_i)$ representa el número de comparaciones y lecturas de nodos internos del índice de la tabla $i$.
* $R_i$ es el número de tuplas hijas asociadas al registro padre, las cuales fueron insertadas en distintos momentos temporales y, por ende, residen en páginas físicas de disco dispersas y no contiguas.
* $C_{\text{page\_fetch}}$ es la latencia de localizar y cargar cada página física individual desde el subsistema de almacenamiento hacia el *Buffer Pool*.
* $C_{\text{CPU\_join}}$ es el coste de memoria y CPU de construir tablas hash temporales o ejecutar ordenamientos en memoria (`Sort-Merge Join`) para ensamblar el resultado tabular cartesiano (que además duplica los datos del encabezado padre por cada fila hija devuelta).

Por el contrario, el modelo documental de MongoDB se rige por el principio físico de **Localidad de Datos (*Data Locality*)**:

> **Axioma Fundamental del Modelado Documental:** *"Los datos que la aplicación consulta y manipula de forma conjunta deben almacenarse físicamente juntos dentro del mismo documento BSON."*

Al embeber las subentidades directamente como subdocumentos y arreglos dentro de un único documento BSON, toda la jerarquía de datos se serializa en una **secuencia contigua de bytes** dentro de una única página del motor WiredTiger. La complejidad computacional de recuperar la entidad completa se colapsa a:

$$
T_{\text{MongoDB}} = \mathcal{O}(\log_B N_{\text{colección}}) + C_{\text{sequential\_read}}(\text{Bytes}_{\text{doc}})
$$

Al realizar una única búsqueda en el índice principal y una única lectura secuencial contigua, MongoDB maximiza el aprovechamiento de las líneas de caché L1/L2/L3 de la CPU (precarga espacial automática de hardware o *Hardware Prefetching*), elimina por completo el sobrecoste de ensamblaje `JOIN` y reduce las operaciones de E/S en disco de $\mathcal{O}(K \cdot R)$ a $\mathcal{O}(1)$.

### 1.4 Patrones de Modelado Documental: Embebido vs. Referenciado

Aunque el embebido maximiza la localidad de datos, un arquitecto experto en MongoDB debe equilibrar la cohesión de lectura frente a los patrones de escritura y el límite físico de $16 \text{ MiB}$ por documento:

| Patrón de Diseño | Cuándo Aplicarlo (Criterio Arquitectónico) | Ventajas Técnicas | Riesgos y Antipatrones a Evitar |
| :--- | :--- | :--- | :--- |
| **Embebido Directo (*Embedding / Denormalization*)** | Relaciones **1:1** y **1:N contenidas** (ej. ítems de un pedido, direcciones de envío, metadatos de configuración) donde los hijos se consultan junto al padre y su número está acotado. | Lectura y escritura atómica en una sola operación ($\mathcal{O}(1)$ I/O). Sin necesidad de `$lookup`. | **Arreglos sin límite (*Unbounded Arrays*):** Si un arreglo crece indefinidamente (ej. millones de logs dentro de un documento de servidor), el documento alcanzará los $16 \text{ MiB}$ y degradará la replicación del `oplog`. |
| **Referenciado Normalizado (*Referencing*)** | Relaciones **1:N masivas** (millones de hijos) o **M:N** (ej. estudiantes y cursos, productos y categorías globales) donde las entidades tienen ciclos de vida independientes. | Evita duplicación masiva de datos frecuentemente actualizados y previene documentos gigantes. | Requiere consultas secundarias o el operador `$lookup` en el *Aggregation Pipeline*. |
| **Patrón Subset (*Subset Pattern*)** | Entidades con gran volumen histórico donde la aplicación solo muestra los elementos más recientes en el 95% de las vistas (ej. reseñas de un producto en e-commerce). | Se embeben únicamente las últimas 10 reseñas dentro del documento `producto` (lectura ultrarrápida) y el archivo histórico completo reside en una colección separada `resenas_archivo`. | Requiere lógica de mantenimiento al insertar una nueva reseña para rotar el arreglo embebido usando `$push` con `$slice: -10`. |
| **Patrón Bucket (*Bucket Pattern*)** | Flujos continuos de series temporales, telemetría IoT o movimientos contables agrupados por ventanas de tiempo o cantidad. | Agrupa cientos de lecturas individuales dentro de un único documento contenedor por hora/dispositivo, reduciendo drásticamente el tamaño de los índices B-Tree. | Implementado de forma nativa y transparente en MongoDB 5.0 - 8.x mediante las colecciones **Time Series**. |

### 1.5 Matriz Comparativa Exhaustiva: RDBMS Tradicional vs. MongoDB 8.x

| Dimensión Arquitectónica | RDBMS Tradicional (PostgreSQL / Oracle / SQL Server) | MongoDB Document Model (v8.x) |
| :--- | :--- | :--- |
| **Unidad Básica de Persistencia** | Tupla / Fila plana homogénea confinada a una tabla rígida. | Documento binario **BSON** jerárquico, polimórfico y autocontenido (hasta $16 \text{ MiB}$ por documento; GridFS para archivos mayores). |
| **Definición y Evolución de Esquema** | *Schema-on-Write* rígido; cualquier cambio estructural requiere comandos DDL (`ALTER TABLE`) que pueden bloquear tablas o reescribir almacenamiento. | Esquema dinámico polimórfico por defecto, con capacidad de imponer contratos estrictos o graduales mediante validación nativa **`$jsonSchema`**. |
| **Modelado de Relaciones** | Normalización estricta (3FN), claves foráneas (`FOREIGN KEY`) y reconstrucción en tiempo de consulta mediante `JOIN`. | **Embebido (*Embedding*)** para relaciones 1:1 y 1:N contenidas (localidad de datos); **Referencias** + operador **`$lookup`** para relaciones M:N o entidades independientes de crecimiento ilimitado. |
| **Integridad Referencial** | Garantizada declarativamente a nivel de motor mediante restricciones (`ON DELETE CASCADE`, `RESTRICT`). | Gestionada en la capa de dominio de la aplicación o coordinada atómicamente mediante transacciones multi-documento y **Change Streams**. |
| **Garantías Transaccionales (ACID)** | Transacciones ACID nativas a nivel de fila/tabla en un nodo único; extremadamente costosas al distribuirse en múltiples nodos. | Atomicidad, Consistencia, Aislamiento y Durabilidad (ACID) nativas en operaciones sobre un documento único, y **transacciones ACID multi-documento distribuidas** con aislamiento *Snapshot* a través de Replica Sets y Shards. |
| **Escalabilidad y Topología** | Predominantemente vertical (*Scale-Up*). El particionamiento horizontal requiere soluciones externas (Citus, Vitess) o sharding manual en la aplicación. | **Escalabilidad horizontal nativa (*Auto-Sharding*)** integrada en el núcleo del servidor mediante rangos o hashes con balanceo automático en segundo plano y *Live Resharding*. |
| **Cargas Analíticas y de IA** | Requiere motores OLAP externos (pipelines ETL hacia Data Warehouses) o extensiones de terceros para vectores. | Plataforma de datos unificada: **Aggregation Pipeline** optimizado en C++, colecciones columnares **Time Series** y **Vector Search** nativo con índices HNSW para IA Generativa. |

### 1.6 Tabla de Equivalencia de Terminología Técnica

| Concepto RDBMS (SQL) | Concepto MongoDB | Descripción Funcional y Equivalencia Arquitectónica |
| :--- | :--- | :--- |
| **Base de datos (`DATABASE`)** | **Base de datos (`Database`)** | Contenedor lógico y espacio de nombres que agrupa colecciones, vistas, usuarios y sus archivos asociados en el motor de almacenamiento. |
| **Tabla (`TABLE`)** | **Colección (`Collection`)** | Agrupación lógica de documentos BSON. A diferencia de una tabla SQL, no impone columnas fijas ni obliga a que todos los documentos compartan la misma estructura. |
| **Fila / Registro (`ROW`)** | **Documento (`BSON Document`)** | Unidad mínima de almacenamiento, lectura, escritura y atomicidad. Representa un registro completo mediante pares clave-valor anidables. |
| **Columna (`COLUMN`)** | **Campo (`Field`)** | Atributo individual dentro de un documento. Puede almacenar escalares (`Int32`, `Decimal128`, `String`), fechas (`ISODate`), subdocumentos o arreglos. |
| **Clave Primaria (`PRIMARY KEY`)** | **Campo `_id` (`ObjectId`)** | Identificador único obligatorio e inmutable en cada documento de una colección, respaldado automáticamente por un índice B-Tree único (`_id_`). |
| **Índice (`INDEX`)** | **Índice (`Index`)** | Estructura de datos B-Tree (simple, compuesto, *Multikey* para arreglos, geoespacial `2dsphere`, texto o vectorial) para evitar escaneos completos (`COLLSCAN`). |
| **Unión (`JOIN`)** | **Embebido / Operador `$lookup`** | Desnormalización física dentro del mismo documento (preferido) o etapa de unión externa izquierda (*Left Outer Join*) en el *Aggregation Pipeline*. |
| **Vista (`VIEW`)** | **Vista Estándar / Materializada** | Consulta de agregación predefinida sin almacenamiento físico (`db.createView`) o persistida incrementalmente en disco mediante la etapa `$merge`. |
| **Trigger / Disparador** | **Change Streams (`$changeStream`)** | API reactiva basada en el `oplog` que transmite eventos de inserción, actualización y borrado en tiempo real hacia microservicios sin penalizar el rendimiento de escritura. |

### 1.7 Diagrama Comparativo: Esquema Relacional Normalizado (3NF) vs. Documento BSON Autocontenido

El siguiente diagrama contrasta la fragmentación de datos requerida en un modelo relacional normalizado en 4 tablas frente a la consolidación física en un único documento BSON en MongoDB:

```mermaid
graph LR
    subgraph RDBMS ["Modelo Relacional Normalizado (3NF - 4 Tablas Físicas)"]
        direction TB
        T_Users["<b>Tabla: usuarios</b><br/>--------------------<br/>PK: usuario_id (INT)<br/>nombre: VARCHAR(100)<br/>email: VARCHAR(150)<br/>tier: VARCHAR(20)"]
        T_Addr["<b>Tabla: direcciones</b><br/>--------------------<br/>PK: dir_id (INT)<br/>FK: usuario_id (INT)<br/>tipo: VARCHAR(20)<br/>calle, ciudad, cp"]
        T_Orders["<b>Tabla: pedidos</b><br/>--------------------<br/>PK: pedido_id (INT)<br/>FK: usuario_id (INT)<br/>fecha: TIMESTAMP<br/>total: DECIMAL(10,2)"]
        T_Items["<b>Tabla: detalles_pedido</b><br/>--------------------<br/>PK: detalle_id (INT)<br/>FK: pedido_id (INT)<br/>sku: VARCHAR(30)<br/>cantidad, precio_unit"]
        
        T_Users -- "1:N (JOIN)" --> T_Addr
        T_Users -- "1:N (JOIN)" --> T_Orders
        T_Orders -- "1:N (JOIN)" --> T_Items
    end

    subgraph MongoDB ["Modelo Documental MongoDB 8.x (1 Documento BSON Contiguo)"]
        direction TB
        Doc_BSON["<b>Colección: usuarios (Documento Único)</b><br/>=================================================<br/>_id: ObjectId('69373a1b2c3d4e5f60011223')<br/>nombre: 'Elena Rostova'<br/>email: 'elena.rostova@arquitectura.io'<br/>tier: 'ENTERPRISE'<br/><b>direcciones: [</b><br/>  { tipo: 'Envío', calle: 'Av. Paseo de la Reforma 222', ciudad: 'CDMX', cp: '06600' }<br/><b>]</b>,<br/><b>pedidos_recientes: [</b><br/>  {<br/>    pedido_id: 'ORD-2026-9941',<br/>    fecha: ISODate('2026-12-08T16:15:00Z'),<br/>    total: Decimal128('900.00'),<br/>    <b>items: [</b><br/>      { sku: 'SRV-NVME-8T', cantidad: Int32(2), precio_unit: Decimal128('450.00') }<br/>    <b>]</b><br/>  }<br/><b>]</b>"]
    end

    RDBMS ==>|"Transformación por<br/>Localidad de Datos (O(1) Seek)"| MongoDB
```

---

## Bloque 2: Cronología Técnica y Evolución de Motores: De 10gen a 8.x

### 2.1 Orígenes: Fundación de 10gen (2007) y Razones del Abandono del Modelo Relacional

En octubre de 2007, Dwight Merriman (cofundador y ex-CTO de DoubleClick, empresa adquirida por Google), Eliot Horowitz y Kevin Ryan fundaron la compañía **10gen** en la ciudad de Nueva York. Su visión original no era desarrollar un motor de base de datos independiente, sino construir una plataforma integral de computación en la nube (*Platform-as-a-Service* o PaaS) similar a lo que posteriormente sería Google App Engine o Heroku, diseñada para escalar aplicaciones web masivas de forma automática.

Durante la construcción de la capa de persistencia de dicha plataforma PaaS, los ingenieros se enfrentaron a una realidad técnica contundente: **ningún motor de base de datos relacional disponible en 2007 (MySQL, PostgreSQL, Oracle) permitía escalar horizontalmente de forma automática sobre servidores *commodity* ni almacenar esquemas de datos dinámicos requeridos por miles de aplicaciones heterogéneas**. En DoubleClick, Merriman y Horowitz habían experimentado de primera mano el dolor operativo de gestionar decenas de miles de operaciones por segundo sobre sistemas relacionales fragmentados manualmente (*Manual Application-Level Sharding*), donde cada redistribución de carga requería reescribir código de negocio y detener servicios críticos.

Ante la imposibilidad de adaptar un RDBMS tradicional sin reescribir su núcleo transaccional, el equipo de 10gen tomó la decisión estratégica de aislar su propio subsistema de almacenamiento orientado a documentos binarios y liberarlo como un proyecto *open source* bajo licencia AGPL en febrero de 2009. El producto recibió el nombre de **MongoDB** (extraído de la palabra inglesa *"humongous"*, en alusión directa a su diseño para almacenar volúmenes gigantescos de información). En agosto de 2013, debido al éxito masivo de adopción del motor en empresas Fortune 500, 10gen cambió oficialmente su razón social a **MongoDB Inc.**

### 2.2 Crisis de Concurrencia y Limitaciones Estructurales del Motor MMAPv1

Desde su lanzamiento inicial (v1.0) hasta la serie v2.6 (2014), MongoDB utilizó un motor de almacenamiento nativo denominado **MMAPv1**. Su arquitectura delegaba la gestión de memoria virtual directamente al kernel del sistema operativo mediante la llamada al sistema POSIX `mmap()` (*Memory-Mapped Files*), mapeando los archivos de datos del disco (divididos en extensiones preasignadas de tamaño creciente: `64 MB`, `128 MB`, `256 MB` hasta `2 GB`) directamente en el espacio de direcciones virtuales del proceso `mongod`.

Aunque MMAPv1 ofrecía una velocidad notable en cargas de trabajo dominadas por lecturas cuando todo el conjunto de datos activo (*Working Set*) cabía en la memoria RAM física, su diseño exhibió cuatro cuellos de botella estructurales severos en entornos empresariales de escritura intensiva:

1. **Contención Extrema por Granularidad de Bloqueo:**
   * En las versiones 1.x a 2.0, MMAPv1 implementaba un **único bloqueo global de lectura/escritura (`Readers-Writer Lock`) por instancia `mongod`**. Si un hilo ejecutaba una operación de escritura en la base de datos `A`, todas las lecturas y escrituras en las bases de datos `B` y `C` quedaban bloqueadas en cola.
   * En MongoDB 2.2 (2012) se redujo la granularidad a **bloqueo a nivel de base de datos**, y en MongoDB 2.8 se introdujo el bloqueo a nivel de colección. Sin embargo, seguía siendo imposible que dos hilos modificaran simultáneamente dos documentos distintos dentro de la misma colección, provocando caídas abruptas de rendimiento bajo alta concurrencia en servidores multinúcleo modernos.
2. **Fragmentación de Almacenamiento y Movimientos Físicos Costosos:**
   * MMAPv1 asignaba bloques contiguos de bytes en disco (`Record`) para cada documento, añadiendo un margen extra (*Padding Factor* o *Power of 2 Sized Allocations*) para absorber futuros crecimientos. Si una operación `$push` sobre un arreglo hacía que el documento excediera su espacio asignado, MMAPv1 debía **mover físicamente el documento completo** a una nueva ubicación libre al final del archivo, actualizar absolutamente todos los punteros físicos (`DiskLoc`: número de archivo + offset en bytes) de todos los índices asociados a ese documento y añadir el espacio anterior a una lista de huecos libres (*Free List*). Este fenómeno degradaba el rendimiento de disco y obligaba a ejecutar comandos disruptivos de mantenimiento (`db.runCommand({ compact: ... })` o `repairDatabase`).
3. **Ausencia de Compresión Nativa:**
   * Los documentos BSON se almacenaban en disco byte por byte sin compresión alguna (incluyendo los nombres de campo repetidos en millones de documentos), disparando los costes de almacenamiento SSD y saturando el ancho de banda de Entrada/Salida (IOPS).
4. **Falta de Control Fino sobre la Memoria RAM:**
   * Al depender de `mmap()`, era el algoritmo de reemplazo de páginas del kernel Linux (*Page Cache*) el que decidía qué páginas permanecían en RAM y cuáles se volcaban a disco, impidiendo que MongoDB fijara en memoria índices críticos frente a escaneos secuenciales de colecciones históricas.

### 2.3 La Revolución WiredTiger (v3.0 - v3.2): Concurrencia a Nivel de Documento y Compresión

En diciembre de 2014, MongoDB Inc. adquirió **WiredTiger Inc.**, una compañía fundada por Keith Bostic y Michael Cahill (arquitectos principales de Berkeley DB en Sleepycat Software/Oracle y referentes mundiales en ingeniería de motores transaccionales). En marzo de 2015, **MongoDB 3.0** introdujo una arquitectura de motores de almacenamiento conectables (*Pluggable Storage Engine API*) incorporando a WiredTiger como opción, y en diciembre de 2015 (**MongoDB 3.2**) WiredTiger se convirtió en el **motor de almacenamiento predeterminado** para todos los despliegues nuevos.

La adopción de WiredTiger transformó radicalmente las capacidades de ingeniería del sistema:

* **Bloqueo a Nivel de Documento y Estructuras *Lock-Free*:** WiredTiger implementa **Control de Concurrencia Optimista (OCC)** respaldado por **Control de Concurrencia Multi-Versión (MVCC)**. En lugar de adquirir bloqueos pesados sobre colecciones o páginas, los hilos navegan por árboles B en memoria utilizando punteros atómicos (*Hazard Pointers*) sin bloqueos, permitiendo que decenas de miles de hilos escriban concurrentemente en documentos distintos de la misma colección con escalabilidad lineal respecto al número de núcleos de CPU.
* **Desacoplamiento entre Índices y Ubicación Física (`RecordId`):** En WiredTiger, los índices secundarios no apuntan a direcciones físicas de disco (`DiskLoc`), sino a un identificador lógico inmutable de 64 bits denominado **`RecordId`**. Si un documento crece y se reubica en disco, sus índices secundarios **no requieren actualización alguna**, eliminando la amplificación de escritura (*Write Amplification*).
* **Compresión Nativa de Bloques y Prefijos:** Introdujo algoritmos de compresión transparentes (Snappy y Zlib), logrando reducciones habituales del **50% al 80%** en el tamaño físico de los archivos en disco, lo que a su vez multiplicó el rendimiento efectivo de lectura/escritura al transferir muchos menos bytes por el bus de almacenamiento.

### 2.4 Cronología de Innovación hasta MongoDB 8.x

A partir de la consolidación de WiredTiger, el equipo de ingeniería del núcleo de MongoDB ejecutó una hoja de ruta enfocada en unificar cargas transaccionales (OLTP), analíticas (OLAP) y de Inteligencia Artificial:

* **MongoDB 4.0 (2018) y 4.2 (2019) — Transacciones ACID Multi-Documento Distribuidas:** Desmintiendo el mito de que las bases de datos NoSQL no podían ofrecer garantías transaccionales estrictas, MongoDB 4.0 introdujo transacciones ACID multi-documento con aislamiento *Snapshot* dentro de un Replica Set. En la versión 4.2, esta capacidad se extendió a través de múltiples shards en un clúster fragmentado mediante un protocolo optimizado de confirmación en dos fases (*Distributed 2PC*), manteniendo la atomicidad total ante fallos de red o nodos.
* **MongoDB 5.0 (2021) — Series Temporales (*Time Series*) y *Live Resharding*:** Se introdujeron las colecciones nativas de series temporales, las cuales reorganizan internamente los flujos de eventos en un formato de almacenamiento columnar comprimido por bloques temporales (*Buckets*), reduciendo el espacio en disco hasta en un 90% y acelerando las consultas analíticas de ventanas de tiempo. Asimismo, se lanzó *Live Resharding*, permitiendo cambiar la `Shard Key` de una colección en producción sin detener las lecturas ni las escrituras.
* **MongoDB 6.0 (2022) — Analítica en Tiempo Real y *Queryable Encryption*:** Introducción de la primera generación de cifrado consultable (*Queryable Encryption*), una innovación criptográfica basada en esquemas de cifrado estructurado que permite al cliente cifrar campos sensibles antes de enviarlos por la red y ejecutar consultas de igualdad sobre dichos datos cifrados en el servidor sin que `mongod` ni WiredTiger posean jamás las claves de descifrado en memoria.
* **MongoDB 7.0 (2023) — Búsqueda Vectorial Nativa y Muestreo Estadístico:** Integración de búsqueda de similitud vectorial nativa (*Vector Search* mediante grafos HNSW — *Hierarchical Navigable Small World*) para soportar aplicaciones de Inteligencia Artificial Generativa y RAG (*Retrieval-Augmented Generation*) directamente sobre los datos operacionales, junto con nuevos operadores analíticos de ventana (`$setWindowFields`) y mejoras en el control de admisión de consultas.
* **MongoDB 8.0+ (2024 - Presente) — Arquitectura de Ultra-Bajo Overhead y Alto Throughput:** Representa la actualización de rendimiento más profunda desde la introducción de WiredTiger:
  1. **Express Path:** Optimización del motor de ejecución de consultas que detecta búsquedas puntuales por igualdad sobre la clave primaria `_id` (o índices únicos simples sin proyecciones complejas) y evita por completo el planificador de consultas tradicional (*Query Planner* y *Plan Cache*), generando planes de ejecución directos en C++ con una reducción de latencia superior al **20%**.
  2. **Reingeniería de Asignación de Memoria y Red:** Sustitución y ajuste fino de los asignadores de memoria internos (`tcmalloc` con optimizaciones de páginas gigantes *HugePages* por CPU y reducción de copias de búferes entre la capa de protocolo `OP_MSG` y WiredTiger), incrementando el *throughput* de escrituras masivas concurrentes en más de un **32%**, las lecturas en un **36%** y las agregaciones complejas hasta en un **56%**.
  3. **Control de Flujo Adaptativo y Resharding Ultra-Rápido:** Capacidad de redistribuir datos entre shards hasta **50 veces más rápido** que en versiones anteriores, además de permitir migrar colecciones no fragmentadas hacia shards específicos (`moveCollection`) sin habilitar sharding global en toda la colección.

```mermaid
timeline
    title Cronología de Ingeniería y Motores de MongoDB (2007 - 8.x)
    2007 - 2009 : Fundación de 10gen en Nueva York
                : Lanzamiento Open Source MongoDB v1.0
                : Motor MMAPv1 (Archivos mapeados en memoria y bloqueo global)
    2012 - 2014 : Refinamiento de MMAPv1 (Bloqueo por BD en v2.2 y por Colección en v2.8)
                : Adquisición estratégica de WiredTiger Inc. (Dic 2014)
    2015 : Revolución WiredTiger (v3.0 opcional / v3.2 predeterminado)
         : Control de Concurrencia Optimista (MVCC) a nivel de documento
         : Compresión nativa Snappy / Zlib y Protocolo Raft v1
    2018 - 2019 : Transacciones ACID Multi-Documento (v4.0 Replica Sets / v4.2 Sharded Clusters)
                : Compresión Zstandard (zstd) y Vistas Materializadas ($merge)
    2021 - 2022 : Colecciones Columnares Time Series y Versioned API (v5.0)
                : Live Resharding y Queryable Encryption (v6.0)
    2023 : Era de IA Generativa y Analítica Avanzada (v7.0)
         : Vector Search nativo (HNSW) y cifrado consultable por rango
    2024 - Actualidad : MongoDB 8.0+ (Ultra-Bajo Overhead y Alto Throughput)
                      : Express Path para consultas puntuales de clave única
                      : +32% Throughput en escrituras concurrentes y Resharding 50x
```

### 2.5 Cuadro Comparativo de Ciclo de Vida y Características por Versión Mayor (3.0 a 8.x)

| Versión Mayor | Año de Lanzamiento | Estado de Soporte (Ciclo de Vida) | Motor Predeterminado | Innovaciones Clave de Ingeniería de Bajo Nivel |
| :--- | :--- | :--- | :--- | :--- |
| **MongoDB 3.0 / 3.2** | 2015 | Fin de vida (*EOL*) | **WiredTiger** | Arquitectura de motores conectables, bloqueo a nivel de documento, compresión Snappy/Zlib, protocolo de replicación v1 basado en Raft. |
| **MongoDB 3.4 / 3.6** | 2016 - 2017 | Fin de vida (*EOL*) | WiredTiger | Vistas de solo lectura, *Change Streams* basados en `oplog`, sesiones lógicas causales, *Retryable Writes* y protocolo de red `OP_MSG`. |
| **MongoDB 4.0 / 4.2** | 2018 - 2019 | Fin de vida (*EOL*) | WiredTiger | Transacciones ACID multi-documento en Replica Sets (4.0) y Sharded Clusters (4.2), compresión `zstd`, índices *Wildcard* y actualizaciones expresivas. |
| **MongoDB 4.4** | 2020 | Fin de vida (*EOL*) | WiredTiger | Lecturas cubiertas (*Hedged Reads*) para reducir latencia de cola, refinamiento de `Shard Keys` sin migración y operador `$unionWith`. |
| **MongoDB 5.0** | 2021 | Fin de vida (*EOL* Oct 2024) | WiredTiger | Colecciones nativas *Time Series* (almacenamiento columnar), *Live Resharding* en caliente, *Versioned API* para estabilidad de aplicaciones. |
| **MongoDB 6.0** | 2022 | Soporte Extendido / Transición | WiredTiger | *Queryable Encryption* (igualdad), mejoras analíticas (`$densify`, `$fill`, `$topN`), sincronización inicial basada en copia de archivos. |
| **MongoDB 7.0** | 2023 | Soporte Activo (*LTS*) | WiredTiger | Búsqueda vectorial nativa (*Vector Search*), cifrado consultable por rango, muestreos estadísticos automáticos para selección de `Shard Key`. |
| **MongoDB 8.0+** | 2024 - 2025+ | **Versión Actual de Producción** | **WiredTiger 8.x** | *Express Path* (evita el planificador para consultas por `_id`), +32% en *throughput* de escrituras masivas, persistencia optimizada de caché, *Resharding* distribuido sin sharding global y mejoras críticas en series temporales. |

---

## Bloque 3: Anatomía Profunda de Datos: BSON Internals y Serialización

### 3.1 Especificación Técnica: BSON frente a JSON Estándar

Aunque los desarrolladores interactúan con MongoDB mediante documentos que visualmente adoptan la sintaxis de JSON (*JavaScript Object Notation*), el motor de base de datos **jamás almacena ni transmite cadenas de texto JSON**. En su lugar, MongoDB utiliza **BSON** (*Binary JSON*), una especificación abierta de serialización binaria creada específicamente para superar las deficiencias de rendimiento y expresividad de JSON:

1. **Velocidad de Recorrido ($\mathcal{O}(1)$ *Traversability*):**
   * **En JSON (Texto Plano):** Para localizar el campo `"estado"` situado al final de un documento de 32 KB, un *parser* debe leer y analizar léxicamente cada carácter desde el inicio del documento, rastreando comillas abiertas/cerradas, caracteres de escape (`\"`), dos puntos y llaves anidadas. Esta operación tiene una complejidad temporal lineal $\mathcal{O}(N)$ respecto al tamaño en bytes del documento y consume ciclos significativos de CPU.
   * **En BSON (Binario Prefijado):** Cada documento, subdocumento, arreglo y cadena de caracteres incluye un **encabezado de longitud exacta de 32 bits (`int32`)** inmediatamente antes de su contenido. Si el motor de consultas busca un campo específico y encuentra un subdocumento embebido de 16 KB llamado `"historial_auditoria"`, simplemente lee los 4 bytes de longitud del subdocumento y desplaza el puntero de memoria (`ptr += subdoc_length`) en una única instrucción de CPU ($\mathcal{O}(1)$), saltando por completo su contenido sin analizarlo.
2. **Expresividad de Tipos de Datos Primitivos:**
   * JSON únicamente define 6 tipos de datos básicos: `string`, `number` (sin distinción entre enteros de 32 bits, enteros de 64 bits o punto flotante de precisión arbitraria), `boolean`, `null`, `array` y `object`.
   * BSON extiende este repertorio con tipos binarios exactos fundamentales para sistemas empresariales y científicos: enteros exactos (`Int32`, `Int64`), aritmética decimal sin pérdida de precisión (`Decimal128`), marcas de tiempo nativas en milisegundos (`ISODate`), identificadores distribuidos de 12 bytes (`ObjectId`), expresiones regulares compiladas y datos binarios crudos (`BinData`) sin la penalización del +33% de espacio que impone la codificación Base64 en texto JSON.
3. **Mutabilidad *In-Place* en Memoria:**
   * Dado que los tipos numéricos (`Int32`, `Int64`, `Double`, `Decimal128`) y booleanos tienen una longitud fija en bytes definida por la especificación BSON, una operación atómica como `$inc: { contador: 1 }` puede sobrescribir directamente los 4 u 8 bytes correspondientes en el búfer de memoria RAM sin necesidad de reserializar ni desplazar los campos posteriores del documento.

```mermaid
flowchart LR
    subgraph AppLayer ["Capa de Aplicación / mongosh"]
        JSON_Obj["<b>Objeto JavaScript / JSON</b><br/>{ name: 'Atlas', v: 8 }"]
    end

    subgraph BSONDriver ["Serializador BSON del Driver"]
        Step1["1. Cálculo de Longitud Total<br/>(28 Bytes = 0x1C)"]
        Step2["2. Asignación de Códigos de Tipo<br/>(String: 0x02, Int32: 0x10)"]
        Step3["3. Codificación Little-Endian<br/>y Terminadores C-String (0x00)"]
    end

    subgraph WireStorage ["Protocolo OP_MSG & WiredTiger"]
        BinStream["<b>Secuencia Binaria BSON Exacta (28 Bytes)</b><br/><code>1C 00 00 00</code> | <code>02</code> | <code>6E 61 6D 65 00</code> |<br/><code>06 00 00 00</code> | <code>41 74 6C 61 73 00</code> |<br/><code>10</code> | <code>76 00</code> | <code>08 00 00 00</code> | <code>00</code>"]
    end

    JSON_Obj --> Step1 --> Step2 --> Step3 --> BinStream
```

### 3.2 Estructura Binaria de un Documento BSON y Protocolo `OP_MSG`

La gramática formal de todo documento BSON codificado sigue una estructura binaria determinista donde todos los enteros se almacenan en formato **Little-Endian** (el byte menos significativo ocupa la dirección de memoria más baja), con la única excepción de los componentes de marca temporal y contador del `ObjectId`:

$$
\text{Documento\_BSON} ::= \underbrace{\text{int32}}_{\text{Tamaño total (4B)}} \parallel \underbrace{\left( \text{byte\_tipo} \parallel \text{cstring\_clave} \parallel \text{valor\_binario} \right)^{*}}_{\text{Lista de } k \ge 0 \text{ elementos}} \parallel \underbrace{\texttt{0x00}}_{\text{Terminador (1B)}}
$$

* **Encabezado de Tamaño (`int32` — 4 bytes):** Entero de 32 bits con signo que especifica el número total de bytes que ocupa el documento completo, incluyendo los 4 bytes del propio encabezado y el byte terminador final. El límite máximo arquitectónico impuesto por MongoDB para un documento BSON individual es de **$16 \text{ MiB}$ ($16,777,216 \text{ bytes}$)** para prevenir consumos descontrolados de memoria durante la serialización en red.
* **Lista de Elementos (`e_list`):** Secuencia contigua de pares clave-valor. Cada elemento consta de:
  1. **Especificador de Tipo (`1 byte`):** Código hexadecimal que indica al *parser* cómo decodificar los bytes subsiguientes.
  2. **Nombre del Campo (`cstring` — longitud variable):** Cadena codificada en UTF-8 que representa el nombre de la clave, finalizada obligatoriamente por un byte nulo `\x00` (por esta razón, los nombres de campo en MongoDB no pueden contener caracteres nulos internos).
  3. **Valor del Elemento (longitud fija o prefijada):** Representación binaria específica del tipo declarado.
* **Byte Terminador (`0x00` — 1 byte):** Un byte nulo final que confirma el cierre estructural íntegro del documento.

#### Transporte en Red: El Formato Binario `OP_MSG` (Opcode `2013`)

Cuando un driver envía documentos BSON a `mongod` o `mongos`, los encapsula dentro de tramas del protocolo **MongoDB Wire Protocol** mediante el mensaje extensible **`OP_MSG`**, cuya estructura en lenguaje C ilustra la eficiencia *zero-copy* de MongoDB 8.x:

```c
// Representación estructural en C del paquete de red OP_MSG (MongoDB Wire Protocol)
#pragma pack(push, 1)
typedef struct {
    int32_t messageLength;   // Tamaño total del mensaje incluyendo este header (4 bytes)
    int32_t requestID;       // Identificador único de petición generado por el cliente
    int32_t responseTo;      // requestID original (0 en peticiones del cliente)
    int32_t opCode;          // Valor fijo 2013 (0x07DD) correspondiente a OP_MSG
} MsgHeader;

typedef struct {
    MsgHeader header;        // Cabecera estándar de 16 bytes
    uint32_t  flagBits;      // Banderas bitmask: bit 0 = checksumPresent, bit 1 = moreToCome
    uint8_t   sectionKind;   // 0x00 = Cuerpo BSON único; 0x01 = Secuencia de documentos (Batch)
    // Seguido directamente por los bytes BSON crudos del comando (ej. insert, find)
    // uint32_t checksum;    // Checksum CRC-32C opcional de 4 bytes si flagBits & 1
} OpMsgPacket;
#pragma pack(pop)
```

### 3.3 Desglose Bit a Bit del `ObjectId` (12 Bytes)

En sistemas distribuidos, generar claves primarias mediante secuencias autoincrementales centralizadas (`AUTO_INCREMENT` / `SERIAL`) crea un cuello de botella de contención global y exige coordinación constante entre nodos. Para resolver este problema, MongoDB utiliza el tipo **`ObjectId`** (`\x07`) de **12 bytes (96 bits)** como valor predeterminado del campo `_id`. Un `ObjectId` puede ser generado de forma totalmente descentralizada por cada cliente o driver sin consultar al servidor, garantizando unicidad global con una probabilidad de colisión estadísticamente nula:

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                   Timestamp Unix (4 Bytes)                    | -> Bytes 0..3 (Big-Endian)
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Valor Aleatorio Único por Proceso (Bytes 4..7)        | -> Bytes 4..7
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Rand (Byte 8)|      Contador Incremental (Bytes 9..11)       | -> Bytes 8..11 (Big-Endian)
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

1. **Bytes 0 a 3 (4 bytes / 32 bits) — Timestamp Unix en Segundos:**
   * Almacenado en orden **Big-Endian** (byte más significativo primero). Esto es una decisión de diseño deliberada: al estar los bytes más significativos del tiempo al inicio de la cadena binaria, los documentos ordenados por `_id` quedan automáticamente ordenados de forma cronológica aproximada, y las inserciones nuevas se añaden siempre al extremo derecho del árbol B-Tree del índice `_id_`, maximizando la localidad de caché de páginas de índice y evitando divisiones intermedias de páginas (*Page Splits*).
   * Permite extraer la fecha y hora exacta de creación del documento sin almacenar un campo redundante `created_at` mediante `doc._id.getTimestamp()`.
2. **Bytes 4 a 8 (5 bytes / 40 bits) — Valor Aleatorio Único por Máquina/Proceso:**
   * Un bloque de 40 bits ($2^{40} \approx 1.099 \times 10^{12}$ combinaciones posibles) generado mediante una fuente criptográfica de entropía del sistema operativo (`/dev/urandom` o equivalente) una única vez cuando se inicializa el proceso cliente o `mongod`. Garantiza que múltiples servidores de aplicaciones generando documentos en el mismo segundo exacto no colisionen entre sí.
3. **Bytes 9 a 11 (3 bytes / 24 bits) — Contador Incremental:**
   * Un entero sin signo de 24 bits en formato **Big-Endian**, inicializado con un valor aleatorio al arrancar el proceso y que se incrementa atómicamente en $+1$ cada vez que dicho proceso genera un nuevo `ObjectId`. Permite emitir hasta **$2^{24} = 16,777,216$ documentos únicos por segundo y por proceso** antes de que el contador se desborde.

### 3.4 Sistema de Tipos BSON Avanzados

* **`Decimal128` (`\x13` — 16 bytes):** Implementa el estándar decimal de punto flotante **IEEE 754-2008** de 128 bits. Proporciona **34 dígitos decimales de precisión exacta** y un rango de exponentes desde $10^{-6143}$ hasta $10^{+6144}$. Los tipos `Double` binarios estándar (IEEE 754 base 2) son incapaces de representar con exactitud fracciones decimales simples como `0.1` o `0.2`, provocando errores acumulativos de redondeo (`0.1 + 0.2 = 0.30000000000000004`). `Decimal128` elimina por completo este problema, siendo obligatorio para contabilidad bancaria, facturación fiscal y cálculos científicos de alta precisión.
* **`ISODate` / UTC Datetime (`\x09` — 8 bytes):** Representado internamente como un entero con signo de 64 bits (`int64`) que contabiliza los milisegundos transcurridos desde la época Unix (`1970-01-01T00:00:00.000Z`). Permite realizar aritmética de fechas nativa en el *Aggregation Pipeline* (`$dateDiff`, `$dateAdd`, `$dateTrunc`) y soporta índices TTL (*Time-To-Live*) para la expiración automática de documentos.
* **`BinData` (`\x05` — longitud variable):** Almacena secuencias arbitrarias de bytes crudos precedidas por un byte de subtipo que indica su semántica:
  * Subtipo `0x00`: Datos binarios genéricos.
  * Subtipo `0x04`: UUID estándar RFC 4122 (16 bytes), que ocupa exactamente la mitad del espacio que su representación textual de 36 caracteres (`"550e8400-e29b-41d4-a716-446655440000"`).
  * Subtipo `0x09`: **Vector Denso (*BSON Binary Vector*)** introducido en MongoDB 7.0/8.x. Permite almacenar *embeddings* generados por modelos de lenguaje (LLMs) en formatos `float32`, `int8` o `packed_bits` (1-bit quantization) directamente en formato binario compacto, reduciendo el consumo de almacenamiento y memoria RAM hasta en un **96%** comparado con un arreglo JSON tradicional de números flotantes.
* **`MinKey` (`\xFF`) y `MaxKey` (`\x7F`) — 0 bytes de valor:** Tipos centinela especiales utilizados internamente por el motor de ordenamiento BSON y por el balanceador de clústeres fragmentados. En la jerarquía de comparación de tipos de MongoDB (`MinKey < Null < Numbers < String < Object < Array < BinData < ObjectId < Boolean < Date < Timestamp < Regex < MaxKey`), `MinKey` es estrictamente menor que cualquier otro valor posible, mientras que `MaxKey` es estrictamente mayor que cualquier otro valor.

### 3.5 Tabla Completa de Especificadores de Tipo BSON

| Código Hex | Número BSON | Alias en `$type` | Representación Binaria y Longitud Interna |
| :--- | :--- | :--- | :--- |
| `\x01` | `1` | `"double"` | 8 bytes — Número de punto flotante binario IEEE 754 de 64 bits. |
| `\x02` | `2` | `"string"` | `int32` (longitud en bytes + 1) + secuencia UTF-8 + byte terminador `\x00`. |
| `\x03` | `3` | `"object"` | Subdocumento BSON completo autocontenido (con su propio encabezado `int32` y `\x00`). |
| `\x04` | `4` | `"array"` | Documento BSON cuyas claves son índices enteros representados como cadenas (`"0"`, `"1"`, `"2"`...). |
| `\x05` | `5` | `"binData"` | `int32` (longitud) + `byte` (subtipo: `0x00`..`0x09`) + secuencia cruda de bytes. |
| `\x07` | `7` | `"objectId"` | 12 bytes — Timestamp Unix (4B) + Aleatorio de proceso (5B) + Contador (3B). |
| `\x08` | `8` | `"bool"` | 1 byte — `\x00` representa `false`, `\x01` representa `true`. |
| `\x09` | `9` | `"date"` | 8 bytes — Entero `int64` con signo (milisegundos desde Unix Epoch UTC). |
| `\x0A` | `10` | `"null"` | 0 bytes de valor (solo se serializa el código `\x0A` y el nombre de la clave). |
| `\x0B` | `11` | `"regex"` | `cstring` (patrón de expresión regular) + `cstring` (opciones ordenadas alfabéticamente). |
| `\x0D` | `13` | `"javascript"` | `int32` (longitud + 1) + cadena UTF-8 de código JavaScript + `\x00`. |
| `\x10` | `16` | `"int"` | 4 bytes — Entero con signo de 32 bits (`Int32`, Little-Endian). |
| `\x11` | `17` | `"timestamp"` | 8 bytes — Incremento ordinal de 32 bits + Timestamp de 32 bits (uso interno del `oplog`). |
| `\x12` | `18` | `"long"` | 8 bytes — Entero con signo de 64 bits (`Int64`, Little-Endian). |
| `\x13` | `19` | `"decimal"` | 16 bytes — Decimal de punto flotante IEEE 754-2008 de 128 bits (`Decimal128`). |
| `\xFF` | `-1` | `"minKey"` | 0 bytes de valor — Elemento mínimo absoluto en el ordenamiento BSON. |
| `\x7F` | `127` | `"maxKey"` | 0 bytes de valor — Elemento máximo absoluto en el ordenamiento BSON. |

### 3.6 Disección Binaria Byte a Byte de un Documento BSON

Para comprender a nivel de ingeniería de sistemas cómo se organiza exactamente un documento en memoria y en red, desglosaremos byte por byte la serialización BSON del siguiente documento:

```json
{"name": "Atlas", "v": 8}
```

La longitud total de este documento es exactamente **28 bytes** (`0x1C` en sistema hexadecimal). A continuación se presenta la tabla completa de offsets de memoria, valores hexadecimales en formato Little-Endian y su interpretación estructural:

| Offset (Hex) | Bytes Hexadecimales | Sección Estructural | Decodificación Técnica y Semántica BSON |
| :--- | :--- | :--- | :--- |
| `0x00 - 0x03` | `1C 00 00 00` | **Header de Tamaño (`int32`)** | Entero de 32 bits Little-Endian: `0x0000001C` = **28 bytes** totales del documento. |
| `0x04` | `02` | **Tipo Elemento 1 (`byte`)** | Especificador `0x02`: indica que el primer campo es de tipo BSON `String`. |
| `0x05 - 0x09` | `6E 61 6D 65 00` | **Clave 1 (`cstring`)** | Caracteres ASCII `'n'` (`0x6E`), `'a'` (`0x61`), `'m'` (`0x6D`), `'e'` (`0x65`) + terminador nulo `\x00`. |
| `0x0A - 0x0D` | `06 00 00 00` | **Longitud Valor 1 (`int32`)** | Entero Little-Endian: `0x00000006` = **6 bytes** (los 5 caracteres de `"Atlas"` más su `\x00`). |
| `0x0E - 0x13` | `41 74 6C 61 73 00` | **Valor 1 (`String`)** | Caracteres ASCII `'A'` (`0x41`), `'t'` (`0x74`), `'l'` (`0x6C`), `'a'` (`0x61`), `'s'` (`0x73`) + nulo `\x00`. |
| `0x14` | `10` | **Tipo Elemento 2 (`byte`)** | Especificador `0x10`: indica que el segundo campo es de tipo BSON `Int32`. |
| `0x15 - 0x16` | `76 00` | **Clave 2 (`cstring`)** | Carácter ASCII `'v'` (`0x76`) + terminador nulo `\x00`. |
| `0x17 - 0x1A` | `08 00 00 00` | **Valor 2 (`Int32`)** | Entero de 32 bits Little-Endian: `0x00000008` = valor numérico exacto **8** (4 bytes). |
| `0x1B` | `00` | **Terminador (`byte`)** | Byte nulo final `\x00` que indica el cierre válido del documento BSON. |

---

## Bloque 4: Arquitectura del Motor WiredTiger, Concurrencia y Memoria

### 4.1 Ciclo de Vida de una Operación de Escritura y Estructura Interna B-Tree

WiredTiger es un motor de almacenamiento transaccional de alto rendimiento diseñado para aprovechar al máximo arquitecturas de CPU multinúcleo y subsistemas de almacenamiento flash NVMe. Aunque WiredTiger soporta internamente tanto árboles B como árboles LSM (*Log-Structured Merge-Trees*), MongoDB utiliza exclusivamente **árboles B optimizados para caché (*Cache-Resident B-Trees*)** tanto para colecciones (indexadas por el `RecordId` interno de 64 bits) como para índices secundarios.

Para lograr latencias de escritura de microsegundos sin comprometer la durabilidad ante cortes repentinos de energía (*ACID Durability*), WiredTiger separa el procesamiento en memoria RAM de la persistencia definitiva en archivos de tabla mediante una arquitectura de tres niveles:

1. **Caché Interna de WiredTiger (*WiredTiger Cache*):**
   * Por defecto, `mongod` asigna a la caché interna de WiredTiger el mayor valor entre `256 MB` o el `50% de (RAM Total del Sistema - 1 GB)`. Por ejemplo, en un servidor dedicado con `64 GB` de RAM, WiredTiger reservará `31.5 GB` para su caché interna, dejando los `32.5 GB` restantes para el sistema operativo, las conexiones de red, los búferes de ordenamiento en memoria (`$sort`) y la **caché del sistema de archivos (*Filesystem Cache*)**, donde el kernel Linux mantiene en memoria bloques comprimidos leídos desde disco.
   * Dentro de la caché de WiredTiger, los datos de las colecciones se almacenan en formato **descomprimido** organizados en páginas en memoria (*In-Memory B-Tree Pages*). Las páginas internas (*Internal Pages*) únicamente contienen claves separadoras y punteros de memoria hacia páginas hijas, mientras que las páginas hoja (*Leaf Pages*) almacenan los pares clave-valor reales (`RecordId -> Documento BSON`) junto con una lista enlazada ordenada sin bloqueos (*Skip-List*) de actualizaciones recientes (`WT_UPDATE`).
2. **Registro Previo de Escritura (*Write-Ahead Log* / Journal):**
   * Cuando un cliente ejecuta una operación de escritura (`insert`, `update`, `delete`), WiredTiger localiza la página hoja correspondiente del árbol B en su caché de RAM y añade la mutación al principio de la *Skip-List* asociada a dicha clave utilizando operaciones atómicas de procesador.
   * Simultáneamente, escribe un registro secuencial comprimido (mediante Snappy) de la mutación en el **Journal** (`journal/WiredTigerLog.*`, archivos preasignados de 100 MB cada uno). Dado que las escrituras en el Journal son estrictamente secuenciales (*Append-Only*), aprovechan el máximo ancho de banda de los controladores de disco NVMe. Por defecto, WiredTiger sincroniza el búfer del Journal a almacenamiento no volátil mediante `fsync()` cada **100 milisegundos**, o de forma inmediata si el cliente solicita `{ writeConcern: { j: true } }`.
3. **Archivos de Datos Permanentes (`collection-*.wt` e `index-*.wt`):**
   * Las tablas principales de colecciones e índices residen en el directorio `dbPath` almacenadas en bloques comprimidos en disco (típicamente de 4 KB a 32 KB). Estas estructuras **nunca se sobrescriben de forma aleatoria en caliente** durante las operaciones normales; en su lugar, se actualizan de manera atómica y consistente mediante el subsistema de *Checkpoints*.

```mermaid
flowchart TD
    Client["Cliente / Driver MongoDB 8.x<br/>(Mensaje Binario OP_MSG)"] --> Network["Capa de Red y Protocolo mongod<br/>(Validación BSON y Seguridad RBAC)"]
    
    subgraph WT_Subsystem ["Subsistema de Almacenamiento WiredTiger 8.x"]
        direction TB
        WTCache["<b>1. WiredTiger Cache (RAM Descomprimida)</b><br/>Árboles B en memoria (Hazard Pointers)<br/>Lista MVCC de mutaciones (Skip-List)"]
        Journal["<b>2. Write-Ahead Log / Journal (Disco Secuencial)</b><br/>journal/WiredTigerLog.* (Comprimido con Snappy)<br/>fsync() cada 100ms o inmediato con j: true"]
        Checkpoint["<b>3. Proceso de Checkpoint Periódico</b><br/>Activado cada 60 segundos o 2 GB de Journal<br/>Reconciliación y Compresión (Snappy / Zstd)"]
        WTFiles["<b>4. Tablas Permanentes en Disco (*.wt)</b><br/>collection-*.wt / index-*.wt<br/>Bloques inmutables Copy-on-Write + WiredTiger.turtle"]
        
        WTCache -- "Registro secuencial<br/>de durabilidad inmediata" --> Journal
        WTCache -- "Reconciliación asíncrona<br/>en segundo plano" --> Checkpoint
        Checkpoint -- "Escritura atómica en<br/>nuevos bloques libres" --> WTFiles
    end
    
    Network --> WTCache
```

### 4.2 Control de Concurrencia Optimista (OCC) y Algoritmo de Evicción

#### Control de Concurrencia Optimista (OCC) con MVCC y *Hazard Pointers*

A diferencia de los motores tradicionales basados en bloqueos pesimistas (*Two-Phase Locking* — 2PL) que mantienen tablas centrales de bloqueos en memoria y sufren interbloqueos (*Deadlocks*), WiredTiger implementa **Control de Concurrencia Optimista (OCC)** combinado con **MVCC (*Multi-Version Concurrency Control*)**:

* **Navegación sin Bloqueos (*Hazard Pointers*):** Cuando un hilo desciende desde la raíz del árbol B hasta una página hoja en memoria, registra la dirección de memoria de la página actual en una estructura local por hilo llamada *Hazard Pointer*. Mientras un *Hazard Pointer* apunte a una página, los hilos de evicción tienen prohibido liberar esa memoria, eliminando la necesidad de adquirir *mutexes* de lectura en cada nivel del árbol.
* **Aislamiento *Snapshot* Temporal:** Al iniciar una consulta o transacción, WiredTiger le asigna una marca temporal de lectura (*Read Timestamp*). A medida que el hilo inspecciona la *Skip-List* de versiones de un documento, selecciona únicamente la versión confirmada más reciente cuya marca temporal sea menor o igual a su instantánea. Las lecturas **nunca bloquean** a las escrituras, y las escrituras **nunca bloquean** a las lecturas.
* **Resolución de Conflictos de Escritura:** Si dos hilos concurrentes intentan actualizar exactamente el **mismo documento** al mismo tiempo, ambos crean entradas en la *Skip-List* de la página. WiredTiger detecta atómicamente mediante instrucciones CPU `Compare-And-Swap` (CAS) que dos transacciones sin confirmar solapan sobre la misma clave, por lo que permite que una avance y aborta la segunda lanzando una excepción interna `WriteConflictException`. La capa superior de ejecución de MongoDB captura inmediatamente esta excepción y reintenta la operación de forma transparente para el usuario en cuestión de microsegundos.

#### Algoritmo de Reemplazo de Páginas en Caché (Evicción y Contrapresión)

Para evitar que el consumo de memoria RAM exceda el límite configurado (`cacheSizeGB`), WiredTiger opera un conjunto dinámico de hilos en segundo plano (*Eviction Threads*) que ejecutan una variante avanzada del algoritmo **LRU (*Least Recently Used*)** diferenciando entre páginas limpias y sucias:

* **Páginas Limpias (*Clean Pages*):** Páginas cargadas desde disco para operaciones de lectura que no han sido alteradas en memoria. Su evicción es instantánea: se liberan los punteros de memoria sin generar actividad de disco.
* **Páginas Sucias (*Dirty Pages*):** Páginas que contienen modificaciones pendientes de volcarse a un *Checkpoint*. Antes de poder expulsar una página sucia de la RAM, WiredTiger debe ejecutar un proceso de **reconciliación**: fusionar la página base con todas las entradas de su *Skip-List* de actualizaciones, descartar versiones antiguas obsoletas que ya no son visibles por ninguna transacción activa, serializar el resultado en un bloque comprimido y escribirlo en disco.
* **Umbrales Críticos de Control de Presión de Memoria:**
  * `eviction_target` (**80%** de la caché total): Los hilos de evicción en segundo plano comienzan a desalojar páginas limpias para mantener un margen libre del 20%.
  * `eviction_dirty_target` (**5%** de la caché total): Los hilos de evicción comienzan a reconciliar y limpiar páginas sucias en disco.
  * `eviction_dirty_trigger` (**20%** de la caché total): Si una ráfaga masiva de inserciones/actualizaciones supera la velocidad de disco y eleva las páginas sucias al 20% de la caché, WiredTiger activa el mecanismo de **contrapresión (*Backpressure*)**: los propios **hilos de aplicación que atienden peticiones de clientes** son obligados a ejecutar tareas de evicción antes de procesar nuevas escrituras, frenando de forma controlada la tasa de ingesta y evitando fallos catastróficos por falta de memoria (*Out-Of-Memory Killer* del kernel).

### 4.3 Mecanismo de Checkpoints Periódicos y Recuperación ante Fallos

Un **Checkpoint** garantiza que los archivos `.wt` en disco contengan una imagen consistente y libre de corrupción de toda la base de datos en un punto determinado del tiempo. WiredTiger dispara un Checkpoint automáticamente bajo cualquiera de estas dos condiciones:

1. Han transcurrido **60 segundos** desde el inicio del último Checkpoint.
2. Se han escrito **2 GB** de datos nuevos en los archivos del Journal.

El algoritmo de Checkpoint aplica el principio de **Copy-on-Write (CoW)** (actualización sin sobrescritura):

1. WiredTiger toma una instantánea lógica de todas las páginas modificadas en memoria hasta ese instante.
2. Reconcilia y comprime dichas páginas, escribiéndolas exclusivamente en **extensiones de espacio libre no utilizadas** dentro de los archivos `collection-*.wt` e `index-*.wt`. Los bloques correspondientes al Checkpoint anterior permanecen intactos en disco durante todo el proceso.
3. Ejecuta llamadas al sistema `fsync()` sobre todos los archivos `.wt` afectados para asegurar que el controlador de almacenamiento físico haya vaciado sus cachés internas a medios no volátiles.
4. Actualiza de manera atómica el archivo de metadatos maestro **`WiredTiger.turtle`**, registrando las direcciones exactas de los nuevos bloques raíz de cada árbol B.
5. Libera los bloques antiguos del Checkpoint previo (marcándolos como reutilizables para futuros Checkpoints) y trunca/elimina los archivos del Journal anteriores a la marca temporal confirmada.

**Recuperación ante Fallos (*Crash Recovery*):** Si el servidor sufre un corte abrupto de suministro eléctrico en mitad de un Checkpoint, los bloques escritos parcialmente quedan huérfanos sin ser referenciados por `WiredTiger.turtle`. Al reiniciar el proceso `mongod`, WiredTiger lee `WiredTiger.turtle`, carga instantáneamente el último Checkpoint íntegro válido y reproduce secuencialmente las operaciones posteriores registradas en los archivos `journal/WiredTigerLog.*`, restaurando la base de datos al último estado confirmado en pocos segundos.

### 4.4 Compresión Nativa y Compresión de Prefijos

WiredTiger optimiza tanto la capacidad de almacenamiento persistente como el aprovechamiento de la memoria RAM mediante dos técnicas complementarias:

1. **Compresión de Bloques en Disco (Colecciones e Índices):** Antes de escribir bloques de datos (típicamente de 32 KB descomprimidos) hacia los archivos `.wt`, WiredTiger aplica algoritmos de compresión de flujo. Dado que los documentos BSON dentro de una misma colección repiten constantemente los mismos nombres de campos y estructuras, la compresión alcanza ratios muy elevados, reduciendo la latencia de E/S en discos SSD/NVMe y en la red de almacenamiento (EBS, SAN).
2. **Compresión de Prefijos (*Prefix Compression*) en Índices B-Tree:** A diferencia de las colecciones (que se descomprimen al entrar en la caché de WiredTiger), las páginas de **índices permanecen comprimidas incluso dentro de la memoria RAM**. Dado que las claves de un índice B-Tree se almacenan estrictamente ordenadas lexicográficamente, claves adyacentes dentro de una misma página comparten prefijos largos idénticos (por ejemplo, claves compuestas como `{ tenant_id: "empresa_global_001", fecha: ... }` o direcciones de correo electrónico). WiredTiger almacena el prefijo común una única vez en la cabecera de la página de índice, reduciendo el consumo de RAM de los índices entre un **60% y un 75%** y permitiendo alojar índices mucho más grandes completamente en memoria.

### 4.5 Comparativa Técnica de Algoritmos de Compresión en WiredTiger

| Algoritmo | Parámetro en `mongod.conf` | Tasa de Compresión Típica | Consumo de CPU | Latencia de E/S | Perfil de Carga de Trabajo Recomendado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Snappy** *(Default)* | `snappy` | Media ($\approx 2.5\text{x} - 3.0\text{x}$) | **Muy Bajo** | **Mínima** | Cargas OLTP transaccionales de ultra-baja latencia y alta concurrencia donde se prioriza minimizar ciclos de CPU sobre el ahorro máximo de disco. |
| **Zstandard (`zstd`)** | `zstd` | **Alta ($\approx 4.0\text{x} - 5.0\text{x}$)** | Medio-Bajo | Baja | Cargas híbridas (HTAP), colecciones *Time Series* y sistemas modernos con CPUs multinúcleo donde reducir el volumen de E/S en almacenamiento en la nube optimiza costes y rendimiento. |
| **Zlib** | `zlib` | Muy Alta ($\approx 5.0\text{x}$) | **Alto** | Media-Alta | Almacenamiento histórico (*Cold Storage*), auditoría regulatoria a largo plazo y entornos con severas restricciones de capacidad física en disco. |
| **Sin Compresión** | `none` | $1.0\text{x}$ (Nula) | Nulo | Alta (mayor flujo de bytes) | Colecciones dedicadas exclusivamente a almacenar cargas binarias ya comprimidas previamente por la aplicación (ej. imágenes JPEG/WebP, archivos ZIP o vectores cuantizados). |

---

## Bloque 5: Topologías Distribuidas: Replica Sets y Sharding Moderno

### 5.1 Arquitectura de Replica Sets y Protocolo de Consenso Basado en Raft

Un **Replica Set** es el bloque fundamental de alta disponibilidad (*High Availability*), tolerancia a fallos y redundancia de datos en MongoDB. Consiste en un grupo de instancias `mongod` independientes que mantienen exactamente el mismo conjunto de datos sincronizado en tiempo real.

En cualquier entorno productivo, un Replica Set debe desplegarse con un **mínimo de 3 nodos** (y siempre un número impar de miembros votantes: 3, 5 o 7, hasta un máximo de 50 miembros totales y 7 miembros votantes) distribuidos en distintas zonas de disponibilidad (*Availability Zones* — AZ):

* **Nodo Primario (*Primary*):** Es el único miembro del Replica Set que recibe todas las operaciones de escritura del clúster. Aplica las mutaciones sobre sus datos y las registra secuencialmente en su `oplog`. Por defecto, también atiende todas las consultas de lectura para garantizar consistencia fuerte.
* **Nodos Secundarios (*Secondaries*):** Mantienen copias idénticas del conjunto de datos replicando de forma continua y asíncrona el `oplog` del Primario. Pueden atender consultas de lectura cuando la aplicación especifica preferencias como `readPreference: "secondaryPreferred"` (útil para aislar cargas de reportes analíticos del nodo Primario). También pueden configurarse como **nodos ocultos (`hidden: true`)** para ejecutar copias de seguridad (*backups*) o procesos ETL pesados sin interferir con el tráfico de producción, o como **nodos retrasados (`slaveDelay`)** para protegerse contra errores humanos catastróficos (como un `dropCollection` accidental).
* **Nodo Árbitro (*Arbiter*):** Instancia ligera que no almacena copia de los datos y únicamente participa en votaciones para desempatar elecciones en clústeres de 2 nodos de datos. *(Nota de arquitectura 8.x: el uso de árbitros está fuertemente desaconsejado en producción moderna debido a que, ante la caída de un nodo de datos, un clúster con árbitro no puede confirmar escrituras con `w: "majority"` sin provocar acumulación infinita de caché).*

#### Protocolo de Consenso Raft y Mecanismo de *Failover* Automático

Desde MongoDB 3.2 y perfeccionado en la serie 8.x, la replicación y elección de liderazgo se rigen por el **Protocolo de Replicación v1**, una adaptación de alto rendimiento del algoritmo de consenso **Raft**:

1. **Detección de Salud mediante *Heartbeats*:** Todos los miembros del Replica Set intercambian mensajes de latido (`replSetHeartbeat`) cada **2 segundos**.
2. **Detección de Fallo (`electionTimeoutMillis`):** Si los nodos Secundarios dejan de recibir respuesta del nodo Primario durante un intervalo superior a `electionTimeoutMillis` (configurado por defecto en **10,000 ms**, ajustable hasta 2,000 ms para conmutaciones ultrarrápidas), asumen que el Primario ha fallado o ha quedado aislado por una partición de red.
3. **Candidatura y Votación:** El nodo Secundario elegible (`priority > 0`) que posea la marca temporal más reciente en su `oplog` (es decir, el nodo más actualizado) incrementa en $+1$ el contador global de término de elección (*Election Term*), vota por sí mismo y envía solicitudes `replSetRequestVotes` a todos los demás miembros.
4. **Cálculo del Quórum de Mayoría Estricta:** Para proclamarse nuevo Primario, el nodo candidato debe obtener el voto favorable de una mayoría estricta ($Q$) del total de miembros votantes ($N$) configurados en el Replica Set:

$$
Q = \left\lfloor \frac{N}{2} \right\rfloor + 1
$$

En un clúster de 3 nodos, $Q = 2$; en uno de 5 nodos, $Q = 3$. En MongoDB 8.x, gracias a la replicación en flujo continuo (*Streaming Replication*, donde los Secundarios mantienen un canal abierto con el Primario recibiendo lotes de `oplog` inmediatamente sin esperar a que el Secundario los solicite mediante *polling*), el proceso completo de detección de caída, elección y promoción de un nuevo Primario suele completarse en **menos de 2 a 5 segundos**, siendo gestionado de forma transparente por los drivers oficiales mediante el protocolo **SDAM (*Server Discovery and Monitoring*)** y *Retryable Writes*.

```mermaid
sequenceDiagram
    autonumber
    participant App as Aplicación / Driver 8.x
    participant P as Nodo Primario (P1 - Term 4)
    participant S1 as Nodo Secundario 1 (S1)
    participant S2 as Nodo Secundario 2 (S2)

    App->>P: Escritura (insertOne)
    P->>S1: Replicación Streaming (oplog entry)
    P->>S2: Replicación Streaming (oplog entry)
    S1-->>P: ACK Replicación (Quórum 2/3 alcanzado)
    P-->>App: Confirmación Exitosa (w: "majority")

    Note over P: ❌ Fallo Crítico de Hardware / Corte de Red en P1

    S1--xP: replSetHeartbeat sin respuesta (Timeout 10s)
    S2--xP: replSetHeartbeat sin respuesta (Timeout 10s)

    Note over S1: S1 posee el oplog más actualizado.<br/>Inicia Elección (Term 5)
    S1->>S2: replSetRequestVotes (Term 5, lastOpTime)
    S2-->>S1: Voto Concedido (Quórum 2/3 alcanzado)

    Note over S1: ✅ S1 se promueve a NUEVO PRIMARIO (Term 5)
    S1->>S2: Anuncio de Liderazgo y Reanudación de Streaming oplog
    App->>S1: Redescubrimiento SDAM y reintento automático (Retryable Write)
```

### 5.2 El Log de Operaciones (`local.oplog.rs`)

El **oplog** (*Operations Log*) es una colección especial de tamaño fijo (*Capped Collection*) alojada en la base de datos interna `local` bajo el espacio de nombres `local.oplog.rs`. Actúa como un registro circular donde el Primario anota cada operación de mutación aplicada a los datos del usuario, ordenada por su marca temporal BSON `Timestamp(segundos, ordinal)` (`ts`).

La característica de ingeniería más crítica del `oplog` es su estricta **Idempotencia**: toda entrada registrada en el `oplog` está diseñada para que, si se aplica una o múltiples veces sobre el mismo documento, el estado final resultante sea idéntico.

* Por ejemplo, si un cliente ejecuta la operación relativa `db.cuentas.updateOne({ _id: 10 }, { $inc: { saldo: -100 } })`, el Primario ejecuta el cálculo sobre el valor actual (ej. de `500` a `400`) y escribe en el `oplog` la operación absoluta idempotente: `{ op: "u", ns: "banco.cuentas", o: { $v: 2, diff: { u: { saldo: 400 } } }, o2: { _id: 10 } }`.
* Gracias a la idempotencia, durante procesos de recuperación ante fallos o sincronización inicial de nuevos Secundarios, los nodos pueden reproducir segmentos solapados del `oplog` sin riesgo de duplicar incrementos o corromper la integridad de los documentos. Asimismo, la API de **Change Streams** se alimenta directamente leyendo de forma reactiva el flujo de eventos del `oplog`.

### 5.3 Niveles de Consistencia: `writeConcern` y `readConcern`

MongoDB proporciona un control granular sobre las garantías de durabilidad y aislamiento mediante los parámetros `writeConcern` (para escrituras) y `readConcern` (para lecturas), permitiendo ajustar el comportamiento del sistema según la criticidad de cada flujo de negocio:

#### Niveles de `writeConcern` (Garantía de Propagación de Escritura)

* **`{ w: 1 }`:** El nodo Primario confirma el éxito de la escritura tan pronto como la aplica en su caché de memoria WiredTiger y la encola en su Journal local, sin esperar confirmación de los Secundarios. Ofrece la latencia más baja, pero si el Primario sufre una caída crítica antes de replicar la operación, dicha escritura sufrirá un **rollback** cuando el nodo regrese y se sincronice con el nuevo Primario.
* **`{ w: "majority" }` *(Valor predeterminado en MongoDB 5.0 - 8.x)*:** El Primario espera a que una mayoría calculada de nodos votantes ($Q$) haya recibido la operación en su `oplog` y la haya persistido en su Journal en disco antes de responder al cliente. Garantiza durabilidad distribuida: una escritura confirmada con `w: "majority"` jamás se revertirá ante ningún fallo de nodo.
* **`{ w: "majority", j: true }`:** Exige explícitamente que los nodos de la mayoría hayan ejecutado la llamada al sistema `fsync()` sobre sus archivos de Journal en almacenamiento no volátil antes de emitir el acuse de recibo.

#### Niveles de `readConcern` (Garantía de Aislamiento de Lectura)

* **`"local"` *(Predeterminado para lecturas individuales)*:** Devuelve los datos más recientes presentes en el nodo consultado, sin verificar si dichos datos ya han sido replicados a una mayoría del clúster.
* **`"majority"`:** Garantiza que los documentos devueltos han sido confirmados por una mayoría de nodos del Replica Set y, por tanto, son permanentes e inmunes a *rollbacks*. WiredTiger implementa esto manteniendo un puntero interno a la instantánea de mayoría confirmada (*Majority Commit Point*).
* **`"linearizable"`:** Garantiza consistencia lineal estricta (estilo CAP-CP): la lectura refleja todas las escrituras confirmadas con `w: "majority"` completadas antes del inicio de la lectura. Solo puede ejecutarse en el nodo Primario, el cual realiza una ronda rápida de verificación de liderazgo con la mayoría antes de devolver el resultado para asegurar que no ha sido depuesto por una partición de red silenciosa.
* **`"snapshot"`:** Utilizado por transacciones multi-documento para leer desde una instantánea globalmente consistente en un punto exacto del tiempo a través de todos los nodos y shards involucrados.

### 5.4 Arquitectura de Clúster Fragmentado (*Sharded Cluster*)

Cuando una base de datos crece hasta alcanzar decenas o cientos de Terabytes, o cuando la tasa de operaciones por segundo supera la capacidad física de CPU, RAM e IOPS de un único servidor, MongoDB escala horizontalmente mediante **Sharding** (particionado horizontal de colecciones):

1. **Shards (Particiones de Almacenamiento):** Cada Shard contiene un subconjunto exclusivo de los documentos de las colecciones fragmentadas (divididos en rangos lógicos contiguos llamados *Chunks*, de 128 MB por defecto). En todo entorno de producción, **cada Shard debe desplegarse como un Replica Set completo** (mínimo 3 nodos) para garantizar alta disponibilidad en cada partición.
2. **Config Servers (`CSRS` — *Config Server Replica Set*):** Un Replica Set dedicado que almacena los metadatos autoritativos del clúster en la base de datos `config`: el catálogo de colecciones fragmentadas, los límites de rangos de cada *Chunk*, su ubicación en cada Shard y el estado del balanceador.
3. **Enrutadores (`mongos`):** Procesos ligeros sin estado (*stateless*) que actúan como puerta de enlace (*Gateway*) entre las aplicaciones y el clúster. Los drivers se conectan exclusivamente a los procesos `mongos`. Al recibir una consulta, `mongos` consulta su caché local de metadatos (sincronizada desde los Config Servers) y enruta la petición:
   * **Targeted Query (Consulta Dirigida):** Si la consulta incluye la `Shard Key` en su predicado de filtrado (`$match` / `find`), `mongos` envía la petición **únicamente al Shard exacto** que posee esos datos ($\mathcal{O}(1)$ en número de shards consultados).
   * **Scatter-Gather Query (Dispersión y Recolección):** Si la consulta filtra por un campo distinto a la `Shard Key`, `mongos` debe enviar la consulta en paralelo a **todos los Shards** del clúster, esperar a que cada uno responda y fusionar/ordenar los resultados en memoria antes de devolverlos al cliente.

```mermaid
graph TB
    subgraph Apps ["Capa de Aplicaciones y Microservicios"]
        App1["Servicio de Pagos<br/>(Driver MongoDB 8.x)"]
        App2["Servicio de Analítica<br/>(Driver MongoDB 8.x)"]
    end

    subgraph Routers ["Capa de Enrutamiento Stateless (mongos)"]
        Mongos1["<b>Enrutador mongos #1</b><br/>(Caché de Tabla de Rutas)"]
        Mongos2["<b>Enrutador mongos #2</b><br/>(Caché de Tabla de Rutas)"]
    end

    subgraph ConfigCluster ["Config Server Replica Set (CSRS - Metadatos)"]
        CS1["Config Primary"]
        CS2["Config Secondary"]
        CS3["Config Secondary"]
        CS1 <--> CS2
        CS2 <--> CS3
        CS1 <--> CS3
    end

    subgraph DataShards ["Capa de Almacenamiento Distribuido (Shards)"]
        subgraph Shard1 ["Shard 1: Replica Set A (Rangos MinKey .. 'M')"]
            S1_P["Primary"] --- S1_S1["Secondary"]
            S1_P --- S1_S2["Secondary"]
        end

        subgraph Shard2 ["Shard 2: Replica Set B (Rangos 'M' .. MaxKey)"]
            S2_P["Primary"] --- S2_S1["Secondary"]
            S2_P --- S2_S2["Secondary"]
        end
    end

    App1 & App2 --> Mongos1 & Mongos2
    Mongos1 & Mongos2 -. "Lectura de Metadatos<br/>y Coordinación 2PC" .-> ConfigCluster
    Mongos1 & Mongos2 == "Targeted / Scatter-Gather<br/>Queries (Protocolo OP_MSG)" ==> Shard1 & Shard2
```

### 5.5 Ingeniería de la Clave de Partición (*Shard Key*) y *Zone Sharding*

La elección de la **Shard Key** es la decisión arquitectónica más determinante en un clúster fragmentado, ya que gobierna la distribución física de los datos y el enrutamiento de todas las operaciones. Un diseño deficiente provoca **Hotspots** (saturación de un único Shard mientras los demás permanecen ociosos) o **Jumbo Chunks** (rangos que exceden el tamaño máximo pero no pueden dividirse porque todos sus documentos comparten el mismo valor de clave). Para diseñar una `Shard Key` óptima se deben evaluar tres criterios cuantitativos:

1. **Alta Cardinalidad ($C$):** El dominio de valores posibles de la clave debe ser muy amplio. Una clave con cardinalidad $C = 4$ (como `region: "NORTE" | "SUR" | "ESTE" | "OESTE"`) limita el clúster a un máximo absoluto de 4 particiones útiles, impidiendo escalar a 10 o 20 Shards.
2. **Distribución Uniforme de Frecuencia:** Ningún valor individual de la clave debe concentrar un porcentaje masivo de los documentos o del tráfico de consultas. Si en una plataforma SaaS multi-tenant se elige `{ tenant_id: 1 }` y un cliente corporativo genera el 60% del volumen total de transacciones, el Shard que aloje a ese cliente sufrirá sobrecarga crónica.
3. **Tasa de Cambio No Monótona:** Si se utiliza sharding basado en rangos (*Ranged Sharding*) sobre un campo estrictamente creciente en el tiempo (como `ObjectId` o `fecha_creacion`), todas las inserciones nuevas caerán invariablemente en el último *Chunk* del rango superior (`[ultimo_valor, MaxKey]`), dirigiendo el 100% del tráfico de escritura hacia un único Shard.
   * **Patrón de Solución 1 (*Hashed Sharding*):** Utilizar `{ _id: "hashed" }`. MongoDB calcula un hash MD5 de 64 bits sobre el valor del campo antes de asignarlo a un rango, dispersando las inserciones secuenciales de manera uniforme entre todos los Shards del clúster.
   * **Patrón de Solución 2 (Clave Compuesta de Alta Dispersión):** Combinar un prefijo de alta cardinalidad y dispersión aleatoria con un sufijo temporal de búsqueda: `{ cliente_hash_prefix: 1, fecha_operacion: 1 }`. Esto distribuye las escrituras entre todos los Shards y mantiene contiguos en disco los datos históricos de cada cliente para consultas de rango eficientes.
   * **Patrón de Solución 3 (*Zone Sharding* para Soberanía de Datos):** Permite asociar rangos específicos de la `Shard Key` (ej. `{ pais: "MX", usuario_id: 1 }` frente a `{ pais: "DE", usuario_id: 1 }`) a etiquetas de zona vinculadas a Shards alojados físicamente en centros de datos específicos (Ciudad de México vs. Frankfurt), cumpliendo estrictamente con leyes de residencia de datos (GDPR / LFPDPPP) dentro de un único clúster global.

---

## Bloque 6: Despliegue, Diagnóstico y Primeras Operaciones con `mongosh`

### 6.1 Despliegue Industrial: Archivo de Configuración `mongod.conf` y Preparación del Kernel Linux

Antes de arrancar `mongod` en un servidor Linux de producción (RHEL 9, Ubuntu 22.04/24.04 LTS, Debian 12), los ingenieros de confiabilidad (SRE) deben ajustar tres parámetros críticos del kernel para evitar degradaciones de rendimiento en WiredTiger:
1. **Sistema de Archivos XFS:** Utilizar exclusivamente **XFS** (evitando `ext4`) para el volumen `dbPath`, debido a su superior manejo de bloqueos de asignación directa en operaciones concurrentes.
2. **Desactivar *Transparent Huge Pages* (THP):** El kernel Linux asigna páginas de 2 MB de forma dinámica, lo que introduce picos de latencia impredecibles en bases de datos transaccionales. Se debe configurar `transparent_hugepage=never` en el arranque.
3. **Ajuste de `vm.swappiness = 1` y `ulimit`:** Evitar que el kernel envíe páginas de la caché de WiredTiger al área de intercambio (*Swap*) en disco y elevar el límite de archivos abiertos (`nofile`) y procesos (`nproc`) a `64000`.

A continuación se detalla el archivo declarativo `/etc/mongod.conf` endurecido (*Hardened*) para MongoDB 8.x:

```yaml
# /etc/mongod.conf - Configuración de Producción Endurecida para MongoDB 8.x

# 1. Subsistema de Almacenamiento y Motor WiredTiger
storage:
  dbPath: /var/lib/mongodb                # Volumen NVMe dedicado formateado en sistema de archivos XFS
  journal:
    commitIntervalMs: 100                 # Intervalo de sincronización secuencial del Journal a disco (100ms)
  wiredTiger:
    engineConfig:
      cacheSizeGB: 16                     # Límite explícito de caché RAM (ej. 50% en servidor de 32GB RAM)
      journalCompressor: snappy           # Compresión de ultra-baja latencia para el Write-Ahead Log
    collectionConfig:
      blockCompressor: zstd               # Compresión Zstandard (mayor ratio de ahorro de espacio en disco)
    indexConfig:
      prefixCompression: true             # Compresión de prefijos en índices B-Tree para ahorro de RAM

# 2. Registro de Eventos y Telemetría del Sistema
systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log
  logRotate: reopen                       # Compatible con la utilidad estándar logrotate de Linux (SIGUSR1)
  component:
    query:
      verbosity: 0                        # Nivel 0 en producción para evitar saturación de E/S en logs

# 3. Interfaces de Red, Límites y Cifrado TLS
net:
  port: 27017
  bindIp: 127.0.0.1,10.240.12.10          # Enlazar exclusivamente a loopback e interfaz privada interna
  maxIncomingConnections: 5000            # Protección contra agotamiento de file descriptors del sistema operativo
  tls:
    mode: requireTLS                      # Exige cifrado TLS 1.2/1.3 obligatorio en todas las conexiones
    certificateKeyFile: /etc/ssl/mongodb/node.pem
    CAFile: /etc/ssl/mongodb/ca.pem

# 4. Seguridad, Autenticación y Autorización RBAC
security:
  authorization: enabled                  # Habilita el control de acceso basado en roles (RBAC)
  keyFile: /etc/mongodb/cluster-keyfile   # Secreto compartido (permisos 0400) para autenticación interna del Replica Set

# 5. Perfilador de Rendimiento de Consultas
operationProfiling:
  mode: slowOp                            # Registra automáticamente operaciones que excedan el umbral de latencia
  slowOpThresholdMs: 100                  # Umbral de consulta lenta definido en 100 milisegundos

# 6. Topología de Replicación
replication:
  replSetName: "rs-prod-core-01"          # Identificador único del Replica Set
  oplogSizeMB: 51200                      # Tamaño fijo del buffer circular oplog (50 GB para ventana amplia de recuperación)
```

### 6.2 Manejo del Cliente Moderno `mongosh` frente al Cliente Legado `mongo`

A partir de MongoDB 5.0 y de forma exclusiva en las ramas 6.0, 7.0 y 8.x, el antiguo intérprete `mongo` (construido sobre el motor JavaScript SpiderMonkey) fue retirado y sustituido íntegramente por **`mongosh`** (MongoDB Shell), desarrollado sobre **Node.js V8**.

| Dimensión Técnica | Cliente Legado (`mongo`) | Cliente Moderno (`mongosh`) |
| :--- | :--- | :--- |
| **Motor de Ejecución** | SpiderMonkey (C++ embebido, aislado del sistema). | **Node.js V8** moderno con soporte completo de ES2022+, promesas y `async/await`. |
| **Ecosistema y Scripting** | Sin soporte de librerías externas. | Permite importar módulos nativos de Node.js (`fs`, `crypto`, `path`) y paquetes npm directamente en scripts de automatización. |
| **Experiencia Interactiva** | Sin resaltado de sintaxis ni ayuda contextual. | Resaltado sintáctico inteligente, autocompletado contextual de métodos, nombres de colecciones y etapas del *Aggregation Pipeline*. |
| **Paridad con Drivers** | Nombres de métodos obsoletos (`insert`, `update`, `remove`) incompatibles con drivers modernos. | Alineación total con la API estándar de los drivers oficiales (`insertOne`, `updateMany`, `deleteOne`, `bulkWrite`). |
| **Precisión de Tipos BSON** | Ambigüedad numérica (conversión silenciosa a `Double`). | Constructores explícitos y exactos (`Int32()`, `Long()`, `Decimal128()`, `UUID()`, `ISODate()`, `BinData()`). |

### 6.3 Práctica de Laboratorio Documentada Paso a Paso

A continuación se ejecuta un flujo de trabajo operacional completo en un servidor MongoDB 8.x utilizando `mongosh`, abarcando inicialización, validación de esquemas, operaciones CRUD con tipos BSON estrictos, análisis de planes de ejecución (`explain("executionStats")`) y diagnóstico en tiempo real.

#### Paso 1: Arranque del Servicio y Conexión Autenticada

```bash
# 1. Iniciar y habilitar el servicio mongod en el arranque del sistema operativo
sudo systemctl enable --now mongod

# 2. Verificar que el demonio esté activo y sin errores de configuración
sudo systemctl status mongod

# 3. Conectar al servidor mediante mongosh utilizando URI estándar
mongosh "mongodb://admin_arq@127.0.0.1:27017/admin?authSource=admin"
```

#### Paso 2: Creación Implícita de Base de Datos y Validación Estructural con `$jsonSchema`

En MongoDB, las bases de datos y colecciones se materializan físicamente en WiredTiger de forma implícita al insertar el primer documento. Para garantizar la calidad de los datos en entornos empresariales sin perder flexibilidad, definimos reglas de validación nativas mediante `$jsonSchema`:

```javascript
// Seleccionar el contexto de base de datos 'inventario_core' (creación implícita)
use inventario_core;

// Crear la colección 'activos_tecnologicos' con validación estricta de tipos BSON
db.createCollection("activos_tecnologicos", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["codigo_activo", "especificaciones", "costo_adquisicion", "fecha_alta"],
      properties: {
        codigo_activo: {
          bsonType: "string",
          pattern: "^ACT-[0-9]{6}$",
          description: "Identificador obligatorio con formato ACT-XXXXXX"
        },
        especificaciones: {
          bsonType: "object",
          required: ["cpu_cores", "ram_gb"],
          properties: {
            cpu_cores: { bsonType: "int", minimum: 1 },
            ram_gb: { bsonType: "int", minimum: 4 }
          }
        },
        costo_adquisicion: {
          bsonType: "decimal", // Exige BSON Decimal128 para exactitud contable sin redondeo
          description: "Valor monetario exacto en Decimal128"
        },
        fecha_alta: {
          bsonType: "date",
          description: "Marca temporal UTC ISODate"
        }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
});
```

#### Paso 3: Operaciones CRUD Canónicas, Verificación de *Express Path* e Inspección de Metadatos

```javascript
// 1. Inserción de un documento utilizando tipos BSON explícitos
const resInsert = db.activos_tecnologicos.insertOne({
  codigo_activo: "ACT-804921",
  modelo: "Servidor Rack Enterprise Gen11",
  especificaciones: {
    cpu_cores: Int32(64),
    ram_gb: Int32(512),
    almacenamiento: ["NVMe-3.2TB", "NVMe-3.2TB"]
  },
  costo_adquisicion: Decimal128("14850.75"),
  fecha_alta: new ISODate("2026-12-08T16:20:00Z"),
  etiquetas: ["produccion", "mongodb-8", "nodo-datos"]
});

printjson(resInsert);
// Salida esperada: { acknowledged: true, insertedId: ObjectId('...') }

// 2. Creación de un índice único sobre 'codigo_activo' para consultas O(log N)
db.activos_tecnologicos.createIndex(
  { codigo_activo: 1 },
  { unique: true, name: "idx_unique_codigo_activo" }
);

// 3. Verificación del plan de ejecución y activación de Express Path en MongoDB 8.x
const plan = db.activos_tecnologicos.find({ _id: resInsert.insertedId }).explain("executionStats");
print(`Etapa de ejecución ganadora: ${plan.queryPlanner.winningPlan.stage}`);
// En MongoDB 8.x devuelve 'EXPRESS_IXSCAN', evitando el planificador clásico

// 4. Actualización atómica sobre campos anidados y arreglos
db.activos_tecnologicos.updateOne(
  { codigo_activo: "ACT-804921" },
  {
    $inc: { "especificaciones.ram_gb": Int32(256) },
    $push: { etiquetas: "ampliado-2026" }
  }
);

// 5. Inspección de métricas físicas de almacenamiento y compresión en WiredTiger
const stats = db.activos_tecnologicos.stats({ scale: 1024 }); // Escala en KiB
print(`Documentos almacenados: ${stats.count}`);
print(`Tamaño lógico descomprimido: ${stats.size} KiB`);
print(`Tamaño físico comprimido en disco (.wt): ${stats.storageSize} KiB`);
print(`Tamaño total de índices B-Tree: ${stats.totalIndexSize} KiB`);
```

#### Paso 4: Diagnóstico en Tiempo Real mediante Comandos de Telemetría

Para auditar el estado interno de la caché de WiredTiger, los contadores de operaciones y detectar consultas lentas en ejecución en tiempo real:

```javascript
// 1. Auditoría de memoria y rendimiento del motor WiredTiger mediante serverStatus
const status = db.serverStatus();

print("=== TELEMETRÍA DEL MOTOR WIREDTIGER (MONGODB 8.x) ===");
print(`Versión del Servidor: ${status.version}`);
print(`Tiempo activo (Uptime): ${status.uptime} segundos`);
print(`Conexiones activas: ${status.connections.current} / Disponibles: ${status.connections.available}`);

const wtCache = status.wiredTiger.cache;
const bytesEnCacheMB = (wtCache["bytes currently in the cache"] / (1024 * 1024)).toFixed(2);
const bytesSuciosMB = (wtCache["tracked dirty bytes in the cache"] / (1024 * 1024)).toFixed(2);
const maxCacheMB = (wtCache["maximum bytes configured"] / (1024 * 1024)).toFixed(2);

print(`Caché WiredTiger utilizada: ${bytesEnCacheMB} MB de ${maxCacheMB} MB configurados`);
print(`Páginas sucias pendientes de Checkpoint: ${bytesSuciosMB} MB`);

// 2. Detección en vivo de operaciones activas que exceden los 500 ms mediante currentOp
print("\n=== OPERACIONES ACTIVAS LENTAS (> 500 ms) ===");
db.adminCommand({
  currentOp: true,
  active: true,
  microsecs_running: { $gt: 500000 }, // > 500 milisegundos
  ns: { $ne: "local.oplog.rs" }      // Excluir hilos internos de replicación streaming
}).inprog.forEach(op => {
  print(`OpID: ${op.opid} | Operación: ${op.op} | Namespace: ${op.ns} | Duración: ${(op.microsecs_running / 1000).toFixed(2)} ms`);
});
```
