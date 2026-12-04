# Sesión 14 | Copias de seguridad en SQL Server

Lideratec Academy · Programación Avanzada de Base de Datos · UA4

**Edición revisada S14 — guía del estudiante | explicación causal y lectura en clase**

## Propósito de la sesión

Imagina que una empresa registra pedidos durante toda la jornada y al día siguiente descubre que una actualización incorrecta ha alterado su información. El motor puede conservar transacciones, pero eso no significa que disponga de una copia recuperable de todos los estados anteriores. Para reducir este riesgo necesitamos respaldos planificados, medios disponibles y procedimientos de recuperación comprobados. En esta sesión construiremos una base pequeña, inspirada en Northwind, que no depende de la instalación de las clases anteriores. Comenzaremos reconociendo sus archivos y datos; crearemos un respaldo completo que será nuestra referencia y luego observaremos cómo cambia el significado del diferencial cuando se registran nuevos pedidos. Después cambiaremos el modelo de recuperación, estableceremos una cadena de log y compararemos un respaldo de archivo con uno de base completa. La práctica terminará con la verificación de los medios, el diseño de objetivos de recuperación y alternativas de automatización. No buscamos únicamente que aparezca un archivo .bak: buscamos explicar qué contiene, por qué se ejecutó en ese momento, de qué respaldo depende y cómo demostrar que puede formar parte de una estrategia real. Cada consulta previa prepara una evidencia o estado necesario para la consulta siguiente.

## Resultado de aprendizaje y lectura sugerida

Al terminar podrás presentar los archivos generados, los registros de msdb y la secuencia que los relaciona. Por ejemplo, ante una base con dos pedidos iniciales y dos incorporaciones sucesivas, explicarás por qué el segundo diferencial requiere su full base y no el primer diferencial. En el modelo FULL reconocerás que confirmar una operación no equivale a respaldar su registro; deberás mantener una cadena de respaldos de log válida. También podrás explicar por qué un medio legible no garantiza que una empresa cumpla el tiempo de recuperación prometido. En un escenario simulado, calcularás la pérdida temporal y la interrupción observada para contrastarlas con RPO y RTO. Por último, distinguirás una rutina manual, un cursor de alcance autorizado, un script de PowerShell y un job configurado con un horario. El criterio de dominio será que puedas anticipar el efecto de una consulta, identificar su estado antes y después, interpretar la salida sin depender del profesor y justificar la siguiente operación. La creación de archivos es evidencia necesaria, pero no suficiente: el razonamiento sobre dependencias, permisos y validación es la parte central de la sesión.

**Desempeños observables:** identificar modelo y archivos; generar full, diferencial, log y grupo de archivos; interpretar historial y LSN; comprobar medios; calcular RPO/RTO; automatizar de manera acotada; justificar secuencia y restricciones.

## Tema y objetivo de la clase

**Tema:** tipos de copias de seguridad, estrategia de respaldo, asistentes y métodos alternativos en SQL Server.

**Objetivo:** al finalizar los 120 minutos, el estudiante podrá generar y distinguir respaldos full, diferencial y log, reconocer el alcance de un respaldo por grupo, localizar y verificar medios y justificar una estrategia con RPO/RTO. La automatización se introduce a partir de los cursores ya estudiados; PowerShell y Agent son extensiones condicionadas al entorno.

## Cómo leer esta guía durante la exposición

En cada paso primero se explica la necesidad concreta en lenguaje natural. Luego se escribe el bloque completo, se predice su efecto, se ejecuta una sola vez y se comprueba la salida. La justificación técnica descompone las instrucciones y la transición explica por qué la consulta siguiente existe. Los resultados numéricos son expectativas del escenario, no capturas de una instancia real. No vuelvas a ejecutar el artefacto completo si ya ejecutaste sus partes. Si usaste la versión anterior, comprueba en qué estado quedó el laboratorio; no recrees la base ni repitas INSERT. Para reproducir toda la cronología utiliza un entorno limpio autorizado.

## Antes de iniciar

**Debe saber:** SELECT, INSERT, UPDATE, transacciones, variables, condiciones, cursores y uso de SSMS (sesiones anteriores).

**Debe tener:** SQL Server 2019/2022 o versión compatible de escritorio en Windows (Developer recomendado para prácticas no productivas; Express permite el núcleo pero no Agent), SSMS, instancia local de laboratorio, conexión autenticada y espacio en disco. Para crear la BD, respaldar y consultar msdb se requieren permisos otorgados por el docente; VERIFYONLY y las vistas del servidor pueden requerir permisos adicionales. Para EJ08: PowerShell y módulo SqlServer; para EJ09: Agent disponible, ejecutándose y permisos apropiados. No se requiere Northwind instalado. La base previa `Northwind_S02_Lab` queda intacta. Trabajar sin otros procesos automáticos de backup sobre S14_BackupLab durante la sesión.

**No se asumirá todavía:** restauración real, STOPAT, recuperación por archivos, políticas de producción, automatización desatendida ni compresión externa; se anticipan conceptualmente cuando corresponda.

## Preparación y forma de trabajo

1. Abrir SSMS > Connect > Database Engine. Elegir exclusivamente la instancia de práctica autorizada. No trabajar en producción ni sobre bases de terceros.
2. Abrir New Query, verificar servidor en la barra de estado y ejecutar solamente el primer bloque de EJ01. Anotar la ruta de respaldo. El servidor debe contar con acceso de lectura/escritura mediante su cuenta de servicio. Si InstanceDefaultBackupPath retorna NULL, no continúes: el docente debe proporcionar una ruta compatible y adaptar la declaración @dir de cada bloque antes de ejecutarlo. No crear carpetas en el servidor desde SQL.
3. En cada EJemplo, abrir una consulta nueva, copiar/escribir el bloque indicado, seleccionarlo y pulsar F5. Confirmar Messages y Results antes de pasar al siguiente. Los bloques se separan por GO en la versión completa; GO es un separador reconocido por SSMS, no una instrucción del motor. No ejecutar todo el archivo de una vez. En EJ08 usar PowerShell y ejecutar sus bloques en la misma sesión; no pegarlo en SSMS. En EJ02 elegir asistente o código alternativo, nunca ambos. En EJ09 ejecutar solo si Agent y permisos están disponibles. Detenerse si un resultado difiere o hay error, no continuar con los lotes siguientes.
4. Los nombres de archivo SQL se crean con GUID, evitando sobrescribir respaldos. No borrar archivos, ni usar WITH FORMAT/INIT, ni reiniciar el laboratorio eliminando la base. Para repetir la secuencia completa, usar una instancia limpia autorizada; no volver a ejecutar INSERT con los mismos ID. Guardar capturas de resultados y mensajes; ocultar nombres o rutas privados al compartir.
5. Realizar las tareas T01–T09 **después** de los ejemplos para no alterar la cronología de la base diferencial y del log. Las tareas opcionales de PowerShell y Agent pueden razonarse sin afirmar ejecución si faltan requisitos. No confundir datos de simulación con resultados reales.

## Plan de aula (120 minutos)

| Tramo | Duración | Actividad |
|---|---:|---|
| Apertura | 5 min | Propósito, conceptos y permisos |
| EJ01 | 15 min | Preparación y estado inicial |
| EJ02 | 13 min | Full con asistente o alternativa |
| EJ03 | 15 min | Diferenciales acumulativos |
| EJ04 | 18 min | FULL y logs |
| EJ05 | 9 min | Grupo de archivos |
| EJ06 | 15 min | Verificación y estrategia |
| EJ07 | 15 min | Cursor acotado |
| Práctica y retroalimentación | 10 min | Predicciones y una tarea seleccionada |
| Cierre | 5 min | Evidencias y repaso |

EJ08 (12 min) y EJ09 (13 min) se plantean como demostraciones opcionales o estudio autónomo posterior, al igual que las restantes tareas espejo. No se promete ejecutar todos los ejercicios y todas las tareas en 120 minutos.

## Mapa de estado esperado (sin tareas ni cambios externos)

| Hito | Pedidos | Total | Modelo | Respaldo |
|---|---:|---:|---|---|
| EJ01 | 2 | 200.00 | SIMPLE | Ninguno |
| EJ02 | 2 | 200.00 | SIMPLE | D |
| EJ03 DIFF1 | 3 | 290.00 | SIMPLE | I |
| EJ03 DIFF2 | 4 | 340.00 | SIMPLE | I |
| EJ04 base | 4 | 340.00 | FULL | D |
| EJ04 LOG1 | 5 | 415.00 | FULL | L |
| EJ04 LOG2 | 5 | 440.00 | FULL | L |
| EJ05 | 5 | 440.00 | FULL | F + L |
| EJ06–EJ09 | 5 | 440.00 | FULL | Validación y copias independientes |

**Versión estudiante** · Construcción guiada y tareas sin resolver.

# EJ01 — Preparar una base aislada y reconocer sus archivos

## Objetivo técnico: qué vamos a hacer y qué aprenderemos

Antes de respaldar una base debemos saber qué estamos protegiendo. Crearemos una base independiente inspirada en Northwind, con dos pedidos ficticios, para trabajar sin modificar la base de clases anteriores. Primero verificaremos el contexto y la carpeta de respaldo del motor; después crearemos la base y estableceremos SIMPLE como punto de partida explícito. Finalmente consultaremos los datos, los archivos físicos y el modelo de recuperación. Esta fotografía inicial será nuestra referencia: si luego cambian los pedidos, podremos explicar qué versión de los datos representa cada copia y qué decisiones de recuperación son posibles.

**¿Qué problema concreto resolveremos?** Evitar respaldar la base equivocada o depender de datos desconocidos.

**Modalidad:** Aula · 15 min orientativos.

## Paso 1 — Identificar servidor, edición y ruta

**EJ01.P01 | Propósito de la consulta — lectura en clase**

Antes de escribir un BACKUP necesitamos saber quién lo ejecutará y dónde escribirá. SSMS es el cliente; el servicio Database Engine es quien crea el archivo. Si conectamos a otra instancia, una consulta correcta puede producir una copia en otro servidor. Por eso esta primera consulta no modifica nada: identifica el entorno y evita comenzar a ciegas.

**Estado antes:** Estamos conectados en SSMS, pero aún no sabemos dónde escribe el motor.

**Antes de ejecutar, predice:** ¿Una ruta del cliente siempre es accesible al motor?

**Acción exacta:** En SSMS, abre una nueva consulta para EJ01, escribe este primer lote y selecciona únicamente sus instrucciones antes de pulsar F5.

```sql
SELECT @@SERVERNAME AS Instancia,
    SERVERPROPERTY('Edition') AS Edicion,
    SERVERPROPERTY('ProductVersion') AS Version,
    SERVERPROPERTY('InstanceDefaultBackupPath') AS RutaBackup;
```

**Descomposición técnica y orden de escritura:** Lee Instancia, Edicion, Version y RutaBackup como cuatro respuestas diferentes: dónde estoy, qué funciones tengo, qué versión uso y dónde escribirá el motor. Si la ruta es NULL, detente; no inventes C:\Backup.

**Fundamento técnico complementario:** SERVERPROPERTY lee propiedades del motor sin modificarlas. Edition permite anticipar si Agent está disponible; ProductVersion identifica compatibilidad. InstanceDefaultBackupPath es una carpeta del servidor, no necesariamente del equipo que ejecuta SSMS. @@SERVERNAME identifica la instancia. Anota esa ruta y comprueba con el administrador que la cuenta de servicio tenga permiso de escritura.

**Estado después (esperado):** Se conoce el servidor y la ruta que usarán los respaldos.

**Por qué ejecutamos la consulta siguiente:** Con la instancia confirmada podemos crear una base exclusiva para que los experimentos no alteren Northwind_S02_Lab.

## Paso 2 — Crear el laboratorio y fijar SIMPLE

**EJ01.P02 | Propósito de la consulta — lectura en clase**

Necesitamos una base cuyo contenido y comportamiento podamos controlar. Si usáramos directamente Northwind, la cantidad de pedidos dependería de las prácticas previas y sería difícil saber qué cambió entre copias. Vamos a crear un laboratorio independiente y a fijar SIMPLE deliberadamente; más adelante lo cambiaremos para observar la diferencia con FULL.

**Estado antes:** La base no debe existir. Si existe, no continúes ni la borres; usa otra instancia de práctica o solicita revisión.

**Antes de ejecutar, predice:** ¿SIMPLE significa que INSERT no se registra?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ01.P01 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE master;
IF DB_ID(N'S14_BackupLab') IS NOT NULL
    THROW 51000, 'La base ya existe; detener el laboratorio.', 1;
EXEC(N'CREATE DATABASE [S14_BackupLab]');
ALTER DATABASE [S14_BackupLab] SET RECOVERY SIMPLE;
```

**Descomposición técnica y orden de escritura:** DB_ID es una comprobación de existencia, no una orden de borrado. THROW corta el lote si la base ya existe. CREATE DATABASE crea los archivos de datos y log; EXEC permite que esa instrucción se ejecute en su propio lote. ALTER DATABASE cambia la política de recuperación, no deshabilita INSERT ni COMMIT.

**Fundamento técnico complementario:** USE master evita trabajar en la base del curso. DB_ID devuelve NULL si no existe una base visible con ese nombre; IF y THROW detienen este lote antes de crear sobre una existente. EXEC ejecuta CREATE DATABASE en un lote propio. ALTER DATABASE fija SIMPLE: el motor mantiene el log para consistencia, pero no permite BACKUP LOG. No desactiva transacciones ni elimina el archivo LDF.

**Estado después (esperado):** Existe una base vacía, configurada en SIMPLE.

**Por qué ejecutamos la consulta siguiente:** Una base vacía todavía no permite comparar estados de negocio. Cargaremos dos pedidos cuyos importes se pueden comprobar mentalmente.

## Paso 3 — Construir la tabla de pedidos y cargar la referencia

**EJ01.P03 | Propósito de la consulta — lectura en clase**

Vamos a representar dos ventas de una empresa: una por 120 y otra por 80. No queremos una tabla grande; queremos que cualquier estudiante pueda anticipar los números. Primero definimos la estructura y después insertamos los registros, porque SQL Server necesita conocer las columnas y restricciones antes de almacenar valores.

**Estado antes:** La base está vacía; necesitamos un conjunto de datos conocido para observar cambios.

**Antes de ejecutar, predice:** ¿Qué evita que otro pedido tenga ID 101?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ01.P02 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE S14_BackupLab;
CREATE TABLE dbo.Pedidos (
    PedidoID int NOT NULL PRIMARY KEY,
    Cliente nvarchar(60) NOT NULL,
    Importe decimal(10,2) NOT NULL
);
INSERT INTO dbo.Pedidos (PedidoID, Cliente, Importe)
VALUES (101, N'Cliente A', 120.00),
       (102, N'Cliente B', 80.00);
```

**Descomposición técnica y orden de escritura:** CREATE TABLE define el objeto; PRIMARY KEY impide duplicados de PedidoID; decimal(10,2) conserva dos decimales; N identifica texto Unicode. INSERT enumera las columnas explícitamente y VALUES suministra dos tuplas. La creación del objeto y la carga son acciones distintas, aunque estén en un mismo lote.

**Fundamento técnico complementario:** dbo es el esquema; PedidoID es un identificador único gracias a PRIMARY KEY. nvarchar admite texto Unicode y decimal conserva importes con dos decimales. NOT NULL evita valores ausentes. INSERT aporta dos pedidos iniciales: si no hubiera datos de partida, el diferencial posterior no tendría una historia pedagógica clara.

**Estado después (esperado):** Dos filas: 101 y 102; importe total 200.00.

**Por qué ejecutamos la consulta siguiente:** Sabemos qué intentamos insertar, pero todavía no hemos leído el resultado real. El próximo bloque transforma la expectativa de 200 en evidencia.

## Paso 4 — Consultar el estado y los archivos

**EJ01.P04 | Propósito de la consulta — lectura en clase**

El hecho de que una consulta se haya ejecutado sin error no basta para describir qué vamos a respaldar. Necesitamos comprobar filas, importe total, archivos físicos y modelo. Son cuatro preguntas complementarias: contenido, medida del contenido, almacenamiento y política de recuperación.

**Estado antes:** La tabla contiene dos filas y la base debe estar en SIMPLE.

**Antes de ejecutar, predice:** ¿Qué dato indica que BACKUP LOG no corresponde todavía?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ01.P03 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE S14_BackupLab;
SELECT PedidoID, Cliente, Importe FROM dbo.Pedidos ORDER BY PedidoID;
SELECT COUNT(*) AS Pedidos, SUM(Importe) AS Total FROM dbo.Pedidos;
SELECT name, type_desc, physical_name FROM sys.database_files;
SELECT name, recovery_model_desc FROM sys.databases
WHERE database_id = DB_ID();
```

**Descomposición técnica y orden de escritura:** Primer SELECT: lista los pedidos en orden de ID. Segundo: COUNT(*) cuenta filas y SUM(Importe) suma importes sin cambiarlos. Tercero: sys.database_files muestra archivos de la base activa; ROWS y LOG son tipos diferentes. Cuarto: sys.databases filtra por DB_ID() para confirmar SIMPLE. No confundir el archivo .ldf activo con un .trn de respaldo.

**Fundamento técnico complementario:** ORDER BY fija el orden de lectura. COUNT y SUM cuantifican la fotografía. sys.database_files describe los archivos de la base actual: ROWS contiene datos y LOG conserva el registro. sys.databases filtra la base actual con DB_ID y recovery_model_desc presenta el modo de recuperación. Un backup no equivale a copiar manualmente MDF y LDF.

**Estado después (esperado):** 2 pedidos, 200.00, archivos ROWS/LOG, SIMPLE.

**Por qué ejecutamos la consulta siguiente:** Cuando veamos 101/102, 200.00 y SIMPLE tendremos una fotografía verificable. EJ02 protegerá ese estado con un full ordinario.

## Auditoría del artefacto

| Bloque | Qué aporta | Efecto esperado |
|---|---|---|
| 1. Identificar servidor, edición y ruta | ¿Una ruta del cliente siempre es accesible al motor? | Se conoce el servidor y la ruta que usarán los respaldos. |
| 2. Crear el laboratorio y fijar SIMPLE | ¿SIMPLE significa que INSERT no se registra? | Existe una base vacía, configurada en SIMPLE. |
| 3. Construir la tabla de pedidos y cargar la referencia | ¿Qué evita que otro pedido tenga ID 101? | Dos filas: 101 y 102; importe total 200.00. |
| 4. Consultar el estado y los archivos | ¿Qué dato indica que BACKUP LOG no corresponde todavía? | 2 pedidos, 200.00, archivos ROWS/LOG, SIMPLE. |

## Artefacto completo al terminar

Reconstrucción en el mismo orden de los microbloques. Es una referencia para comparar, no una orden de volver a ejecutar los bloques ya realizados. 

```sql
SELECT @@SERVERNAME AS Instancia,
    SERVERPROPERTY('Edition') AS Edicion,
    SERVERPROPERTY('ProductVersion') AS Version,
    SERVERPROPERTY('InstanceDefaultBackupPath') AS RutaBackup;

GO

USE master;
IF DB_ID(N'S14_BackupLab') IS NOT NULL
    THROW 51000, 'La base ya existe; detener el laboratorio.', 1;
EXEC(N'CREATE DATABASE [S14_BackupLab]');
ALTER DATABASE [S14_BackupLab] SET RECOVERY SIMPLE;

GO

USE S14_BackupLab;
CREATE TABLE dbo.Pedidos (
    PedidoID int NOT NULL PRIMARY KEY,
    Cliente nvarchar(60) NOT NULL,
    Importe decimal(10,2) NOT NULL
);
INSERT INTO dbo.Pedidos (PedidoID, Cliente, Importe)
VALUES (101, N'Cliente A', 120.00),
       (102, N'Cliente B', 80.00);

GO

USE S14_BackupLab;
SELECT PedidoID, Cliente, Importe FROM dbo.Pedidos ORDER BY PedidoID;
SELECT COUNT(*) AS Pedidos, SUM(Importe) AS Total FROM dbo.Pedidos;
SELECT name, type_desc, physical_name FROM sys.database_files;
SELECT name, recovery_model_desc FROM sys.databases
WHERE database_id = DB_ID();
```

## Antes de ejecutar o validar

Predice: ¿Qué dato indica que BACKUP LOG no corresponde todavía? Explica la consecuencia concreta de cambiar el orden, usando los datos y los respaldos de este ejemplo.

## Ejecución y resultado esperado

Ejecuta únicamente los bloques pendientes, en orden, con las condiciones de la sección Preparación. 2 filas, total 200.00; modelo SIMPLE; al menos un archivo ROWS y uno LOG.

## Interpretación

Los archivos y filas son el estado inicial; el modelo determina los tipos de respaldo admitidos.

## Variación propuesta

Vuelve a consultar con ORDER BY Importe DESC: solo cambia el orden, no los datos.

## Error o caso límite controlado

La base ya existe o no se dispone de permisos CREATE DATABASE. No provoques errores destructivos ni alteres bases ajenas.

**Corrección razonada:** Detén la práctica antes de crear tablas; revisa la instancia o solicita una base nueva al docente. No uses DROP ni cambies una base real.

**Qué debes poder explicar:** Evitar respaldar la base equivocada o depender de datos desconocidos. ¿Qué dato indica que BACKUP LOG no corresponde todavía?

## Evidencia e interpretación del ejercicio

**Resultados de referencia:**

| PedidoID | Cliente | Importe |
|---|---|---:|
| 101 | Cliente A | 120.00 |
| 102 | Cliente B | 80.00 |

| Pedidos | Total | Modelo |
|---:|---:|---|
| 2 | 200.00 | SIMPLE |

No confundas las dos consultas de datos con el catálogo de archivos. Una base puede tener más de un archivo de datos; los nombres físicos dependen del servidor. Si se intenta cargar la tabla antes de crear la base, el objeto no estará disponible. Si se cambia el modelo antes de comprobar el contexto, se puede cambiar la base equivocada.

**Pregunta de cierre:** ¿Qué demuestra que el total inicial es 200 y no que hay un backup?

## T01 — Tarea espejo de EJ01

**Enunciado:** Genera un inventario de solo lectura que identifique modelo, número de pedidos y total, y explique si se admite BACKUP LOG en el estado actual.

**Artefacto:** nueva pestaña SSMS; conserva el ejemplo original. Ejecutar después de los ejemplos, con las restricciones de preparación.

**Razonamiento previo de la tarea:** Después de EJ07, EJ08 y EJ09 (si se realizan), el estado esperado es FULL, 5 pedidos y 440.00. Tu reto es verificar el estado actual sin modificarlo y explicar por qué el resultado sería distinto si hicieras la tarea inmediatamente después de EJ01.

**Pista:** Consulta recovery_model_desc, COUNT y SUM; no cambies el modelo.

**Evidencia y criterio:** Al final de EJ09: FULL, 5 pedidos, 440.00 (si no hubo cambios adicionales); explicar que FULL requiere cadena iniciada.

**Error que debes evitar:** Confundir el modelo actual con el inicial SIMPLE.

# EJ02 — Crear el primer backup completo usando SSMS

## Objetivo técnico: qué vamos a hacer y qué aprenderemos

Con los pedidos iniciales disponibles, generaremos una copia completa ordinaria. Usaremos el asistente de SSMS para que la relación entre interfaz y comando sea visible: seleccionaremos la base correcta, el tipo Full, un destino nuevo y la comprobación de checksum. Luego veremos la instrucción T-SQL equivalente como alternativa, no como un segundo respaldo obligatorio. Consultaremos msdb para confirmar que el motor registró un backup tipo D. Este respaldo será la base de los diferenciales del siguiente ejercicio, por eso no debemos marcar Copy-only ni crear otra copia completa ordinaria antes de EJ03.

**¿Qué problema concreto resolveremos?** Conservar una versión de referencia recuperable y establecer una base diferencial.

**Modalidad:** Aula · 13 min orientativos.

**Ruta gráfica SSMS para P02 (primero ejecuta P01; luego elige una sola alternativa):** Explorador de objetos > Databases > S14_BackupLab > clic derecho > Tasks/Tareas > Back Up/Copia de seguridad. General: Full, base de datos, desmarcar Copy-only. Quitar destinos prellenados de la lista (no borra archivos), Add/Agregar una ruta nueva, por ejemplo `RutaBackup\S14_EJ02_FULL_manual_01.bak` (comprueba que no exista). En Backup Options/Opciones de copia de seguridad, nombre del conjunto `S14_EJ02_FULL`; en Media Options/Opciones de medios, habilitar checksum (Perform checksum before writing to media). No seleccionar sobrescritura. Pulsa OK, espera confirmación y pasa directamente al paso 3. Si los nombres de pestañas varían según SSMS, localiza las opciones equivalentes. El botón Script permite obtener T-SQL sin ejecutarlo.

## Paso 1 — Confirmar qué datos protegeremos

**EJ02.P01 | Propósito de la consulta — lectura en clase**

Hoy el estado que debemos proteger es muy concreto: pedidos 101 y 102. Antes de abrir el asistente o ejecutar BACKUP, vamos a releer esas dos filas. Esto separa la comprobación del dato de la creación del respaldo: si alguien cargó otra fila, el archivo representaría un estado distinto del que usaremos en el diferencial.

**Estado antes:** Todavía no hemos realizado el primer full ordinario.

**Antes de ejecutar, predice:** ¿Este SELECT genera un archivo?

**Acción exacta:** En SSMS, abre una nueva consulta para EJ02, escribe este primer lote y selecciona únicamente sus instrucciones antes de pulsar F5.

```sql
USE S14_BackupLab;
SELECT PedidoID, Importe FROM dbo.Pedidos ORDER BY PedidoID;
```

**Descomposición técnica y orden de escritura:** USE cambia el contexto a S14_BackupLab; SELECT proyecta PedidoID e Importe, ORDER BY hace predecible la lectura. No genera un archivo ni congela la tabla. Contrasta 120 y 80 con EJ01.

**Fundamento técnico complementario:** Antes de respaldar comprobamos filas y valores; el archivo representa datos, no una captura de pantalla. Si el estado difiere de 101/102, no avances hasta identificar la causa.

**Estado después (esperado):** Los dos pedidos iniciales están visibles.

**Por qué ejecutamos la consulta siguiente:** Si el resultado coincide, tenemos autorización pedagógica para crear el único full de referencia. Elige asistente o T-SQL, no ambos.

## Paso 2 — Materializar el full ordinario (alternativa al asistente)

**EJ02.P02 | Propósito de la consulta — lectura en clase**

Necesitamos una copia capaz de recuperar el estado inicial y que además sirva de base a los diferenciales. El tipo Full ordinario cumple ambas funciones. La ruta única evita reutilizar un archivo por accidente; la etiqueta interna permitirá identificar esta copia más adelante, incluso si el nombre físico es largo.

**Estado antes:** La base de laboratorio existe y las operaciones previas han terminado. Este paso crea un archivo nuevo en la carpeta de respaldo del servidor.

**Antes de ejecutar, predice:** ¿Por qué no usar COPY_ONLY en este caso?

**Acción exacta:** Si ya realizaste el respaldo con el asistente SSMS, omite este lote y pasa a P03. Si elegiste T-SQL, escribe todo este lote y ejecútalo una sola vez con F5.

```sql
USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ02_FULL_', CONVERT(nvarchar(36), NEWID()), N'.bak');
BACKUP DATABASE [S14_BackupLab]
TO DISK = @file
WITH CHECKSUM, NAME = N'S14_EJ02_FULL', STATS = 10;
SELECT @file AS ArchivoGenerado;
```

**Descomposición técnica y orden de escritura:** Lee el lote en tres partes antes de ejecutarlo: preparación de ruta (@dir, @file), operación BACKUP DATABASE y evidencia SELECT. El CASE agrega una barra solo si falta; NEWID distingue archivos; NAME etiqueta el conjunto, no el archivo. CHECKSUM solicita comprobaciones y STATS informa avance, no porcentaje de filas. No uses COPY_ONLY aquí: necesitamos establecer la base diferencial.

**Fundamento técnico complementario:** Si elegiste la ruta gráfica indicada arriba, omite este bloque. De lo contrario, usa T-SQL. DECLARE reserva variables; SERVERPROPERTY lee la ruta del motor; CONVERT transforma sql_variant a texto. IF detecta ruta nula. CONCAT une la carpeta, el separador si falta, una etiqueta y NEWID (GUID distinto para cada archivo). BACKUP DATABASE copia datos y log suficiente para consistencia; TO DISK indica destino. CHECKSUM solicita comprobación de páginas cuando existe checksum y genera checksum de backup. NAME identifica el conjunto dentro de msdb; STATS muestra avance. No usamos COPY_ONLY porque este full debe ser base diferencial.

**Estado después (esperado):** Se crea un archivo .bak nuevo y un conjunto tipo D, no copy-only.

**Por qué ejecutamos la consulta siguiente:** Cuando el motor termine, no supongas que el archivo es el full correcto solo por .bak. Consulta el catálogo de respaldo para comprobar tipo y etiqueta.

## Paso 3 — Verificar historial del respaldo

**EJ02.P03 | Propósito de la consulta — lectura en clase**

El motor registra la operación en msdb; la extensión del archivo por sí sola no distingue full de diferencial. Vamos a relacionar el registro de la copia con su destino físico. Así obtenemos una evidencia que podremos comparar con los dos diferenciales de EJ03.

**Estado antes:** El asistente o el comando terminaron correctamente.

**Antes de ejecutar, predice:** ¿El historial prueba por sí solo que el archivo sigue existiendo?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ02.P02 separado por GO; selecciona solo este lote y pulsa F5.

```sql
SELECT TOP (1) b.name, b.type, b.is_copy_only,
    b.backup_start_date, b.backup_finish_date,
    b.first_lsn, b.last_lsn, b.database_backup_lsn,
    m.physical_device_name
FROM msdb.dbo.backupset AS b
JOIN msdb.dbo.backupmediafamily AS m
    ON b.media_set_id = m.media_set_id
WHERE b.database_name = N'S14_BackupLab' AND b.name = N'S14_EJ02_FULL'
ORDER BY b.backup_set_id DESC;
```

**Descomposición técnica y orden de escritura:** backupset contiene un registro por conjunto; backupmediafamily describe los medios. JOIN por media_set_id vincula metadatos con ruta. TOP (1) más ORDER BY backup_set_id DESC selecciona la última coincidencia, en este laboratorio de un solo medio. D significa full de base, is_copy_only=0 significa ordinario. Los LSN son posiciones del registro, no IDs de pedidos.

**Fundamento técnico complementario:** msdb.dbo.backupset registra conjuntos; backupmediafamily almacena sus destinos. JOIN por media_set_id relaciona ambos. WHERE evita mezclar bases o etiquetas. TOP (1) y ORDER BY descendente obtienen la ejecución más reciente de esta etiqueta. type D es full de base; is_copy_only debe ser 0. LSN identifica posiciones del log; su análisis se amplía en EJ06.

**Estado después (esperado):** Una fila D, is_copy_only = 0 y ruta física.

**Por qué ejecutamos la consulta siguiente:** Con D ordinario comprobado, no hagas otro full antes de EJ03. El siguiente ejemplo necesita que ambos diferenciales tengan exactamente esta base.

## Auditoría del artefacto

| Bloque | Qué aporta | Efecto esperado |
|---|---|---|
| 1. Confirmar qué datos protegeremos | ¿Este SELECT genera un archivo? | Los dos pedidos iniciales están visibles. |
| 2. Materializar el full ordinario (alternativa al asistente) | ¿Por qué no usar COPY_ONLY en este caso? | Se crea un archivo .bak nuevo y un conjunto tipo D, no copy-only. |
| 3. Verificar historial del respaldo | ¿El historial prueba por sí solo que el archivo sigue existiendo? | Una fila D, is_copy_only = 0 y ruta física. |

## Artefacto completo al terminar

Reconstrucción en el mismo orden de los microbloques. Es una referencia para comparar, no una orden de volver a ejecutar los bloques ya realizados. Si se eligió el asistente, omite el bloque de BACKUP alternativo.

```sql
USE S14_BackupLab;
SELECT PedidoID, Importe FROM dbo.Pedidos ORDER BY PedidoID;

GO

USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ02_FULL_', CONVERT(nvarchar(36), NEWID()), N'.bak');
BACKUP DATABASE [S14_BackupLab]
TO DISK = @file
WITH CHECKSUM, NAME = N'S14_EJ02_FULL', STATS = 10;
SELECT @file AS ArchivoGenerado;

GO

SELECT TOP (1) b.name, b.type, b.is_copy_only,
    b.backup_start_date, b.backup_finish_date,
    b.first_lsn, b.last_lsn, b.database_backup_lsn,
    m.physical_device_name
FROM msdb.dbo.backupset AS b
JOIN msdb.dbo.backupmediafamily AS m
    ON b.media_set_id = m.media_set_id
WHERE b.database_name = N'S14_BackupLab' AND b.name = N'S14_EJ02_FULL'
ORDER BY b.backup_set_id DESC;
```

## Antes de ejecutar o validar

Predice: ¿El historial prueba por sí solo que el archivo sigue existiendo? Explica la consecuencia concreta de cambiar el orden, usando los datos y los respaldos de este ejemplo.

## Ejecución y resultado esperado

Ejecuta únicamente los bloques pendientes, en orden, con las condiciones de la sección Preparación. Archivo .bak y registro D ordinario; los pedidos siguen siendo 101 y 102.

## Interpretación

El respaldo no modifica las filas. Sirve de base para EJ03, salvo que otro proceso haga un full ordinario.

## Variación propuesta

En el asistente usa Script > Script Action to New Query Window para inspeccionar el equivalente T-SQL; no lo ejecutes si ya hiciste el backup.

## Error o caso límite controlado

Error de acceso al destino (p. ej. acceso denegado). No provoques errores destructivos ni alteres bases ajenas.

**Corrección razonada:** Usa la ruta del servidor confirmada en EJ01; pide permisos para la cuenta de servicio. No concedas permisos generales indiscriminados.

**Qué debes poder explicar:** Conservar una versión de referencia recuperable y establecer una base diferencial. ¿El historial prueba por sí solo que el archivo sigue existiendo?

## Evidencia e interpretación del ejercicio

**Lectura del resultado:** el SELECT del paso 1 devuelve 101/120 y 102/80. El BACKUP debe mostrar finalización sin errores en Messages y el paso 3 una fila `S14_EJ02_FULL | D | 0 | <ruta real>`. La base sigue con dos pedidos. Si se utiliza el asistente, en paso 2 se reemplaza el bloque T-SQL por la operación gráfica; el resultado lógico debe coincidir, no necesariamente el nombre físico. Si se ejecutan ambas alternativas, habrá dos full ordinarios y el más reciente redefine la base diferencial.

**Pregunta de cierre:** ¿Por qué necesitamos un full ordinario en lugar de COPY_ONLY?

## T02 — Tarea espejo de EJ02

**Enunciado:** Crea un full adicional COPY_ONLY para una entrega puntual sin cambiar la base diferencial.

**Artefacto:** nueva pestaña SSMS; conserva el ejemplo original. Ejecutar después de los ejemplos, con las restricciones de preparación.

**Razonamiento previo de la tarea:** Necesitas una copia adicional para una revisión puntual sin reemplazar la base diferencial vigente. Decide qué opción permite obtenerla y qué columna del historial demuestra que elegiste correctamente.

**Pista:** Agrega COPY_ONLY a WITH y utiliza otra etiqueta de respaldo.

**Evidencia y criterio:** D, is_copy_only = 1.

**Error que debes evitar:** Omitir COPY_ONLY y cambiar la base diferencial.

# EJ03 — Construir dos respaldos diferenciales acumulativos

## Objetivo técnico: qué vamos a hacer y qué aprenderemos

Ahora simularemos la actividad diaria de una empresa. Partimos del full de EJ02 y agregaremos un pedido para luego generar un diferencial. A continuación agregaremos otro pedido y repetiremos la operación. No se trata de dos respaldos que dependan uno del otro: ambos se basan en el mismo full ordinario mientras no se cree otro. Revisaremos los registros de historial para observar dos conjuntos tipo I y comparar la referencia a la base diferencial. Así podremos decidir qué archivos conservar para recuperar el último estado dentro del modelo SIMPLE.

**¿Qué problema concreto resolveremos?** Evitar repetir un respaldo completo con cada pequeño cambio y comprender la dependencia acumulativa.

**Modalidad:** Aula · 15 min orientativos.

## Paso 1 — Agregar el primer cambio

**EJ03.P01 | Propósito de la consulta — lectura en clase**

Para descubrir cómo funciona un diferencial, debemos producir un cambio después del full. Si respaldáramos sin modificar datos, no tendríamos una historia clara que interpretar. Vamos a insertar el pedido 103 por 90; el full anterior no se reescribe cuando una tabla cambia.

**Estado antes:** Full de EJ02 terminado; 2 pedidos, total 200.00.

**Antes de ejecutar, predice:** ¿El full anterior cambia al insertar?

**Acción exacta:** En SSMS, abre una nueva consulta para EJ03, escribe este primer lote y selecciona únicamente sus instrucciones antes de pulsar F5.

```sql
USE S14_BackupLab;
INSERT INTO dbo.Pedidos VALUES (103, N'Cliente C', 90.00);
SELECT COUNT(*) AS Pedidos, SUM(Importe) AS Total FROM dbo.Pedidos;
```

**Descomposición técnica y orden de escritura:** INSERT agrega una fila nueva; los valores siguen el orden de las columnas definido en EJ01. COUNT y SUM deben mostrar 3 y 290. Son una medición de la base viva, no del contenido leído desde el archivo .bak.

**Fundamento técnico complementario:** INSERT agrega un pedido después del full. El SELECT inmediato evidencia el cambio que el diferencial debe representar. La clave 103 evita ambigüedad.

**Estado después (esperado):** 3 filas, 290.00.

**Por qué ejecutamos la consulta siguiente:** Ahora hay una diferencia verificable respecto de los 200 iniciales. Es el momento de crear DIFF1, antes de insertar el siguiente pedido.

## Paso 2 — Generar el primer diferencial

**EJ03.P02 | Propósito de la consulta — lectura en clase**

Ya tenemos un full y un cambio posterior. En lugar de volver a copiar toda la base, solicitamos un diferencial. El motor copia extensiones modificadas desde el full base y la información necesaria para consistencia; no ejecuta un SELECT para extraer exclusivamente el pedido 103.

**Estado antes:** La base de laboratorio existe y las operaciones previas han terminado. Este paso crea un archivo nuevo en la carpeta de respaldo del servidor.

**Antes de ejecutar, predice:** ¿Se puede generar un diferencial sin base full válida?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ03.P01 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ03_DIFF1_', CONVERT(nvarchar(36), NEWID()), N'.bak');
BACKUP DATABASE [S14_BackupLab]
TO DISK = @file
WITH DIFFERENTIAL, CHECKSUM, NAME = N'S14_EJ03_DIFF1', STATS = 10;
SELECT @file AS ArchivoGenerado;
```

**Descomposición técnica y orden de escritura:** La infraestructura de ruta es idéntica a EJ02; cambia el prefijo S14_EJ03_DIFF1 y, sobre todo, WITH DIFFERENTIAL. NAME identifica DIFF1 en msdb; el SELECT devuelve la ruta, no el contenido. Sin una base diferencial válida no se puede hacer esta operación.

**Fundamento técnico complementario:** DIFFERENTIAL solicita un backup de extensiones modificadas desde la base full ordinaria; no es una consulta que guarde solo la fila 103. CHECKSUM y nombre conservan evidencia. Debe existir el full anterior.

**Estado después (esperado):** Un .bak tipo I correspondiente al estado con tres pedidos.

**Por qué ejecutamos la consulta siguiente:** Con DIFF1 terminado sabemos que existe un hito de tres pedidos. Añadiremos un segundo cambio para distinguir acumulación desde el full de acumulación desde el diferencial anterior.

## Paso 3 — Agregar otro cambio

**EJ03.P03 | Propósito de la consulta — lectura en clase**

Vamos a separar en el tiempo dos incorporaciones. El pedido 104 de 50 llega después de DIFF1. Al hacerlo, podemos preguntarnos qué necesitaríamos para recuperar el estado más reciente: ¿ambos diferenciales o solo el último junto al full base?

**Estado antes:** DIFF1 terminado. 3 filas.

**Antes de ejecutar, predice:** ¿DIFF2 dependerá de DIFF1?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ03.P02 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE S14_BackupLab;
INSERT INTO dbo.Pedidos VALUES (104, N'Cliente D', 50.00);
SELECT COUNT(*) AS Pedidos, SUM(Importe) AS Total FROM dbo.Pedidos;
```

**Descomposición técnica y orden de escritura:** INSERT crea la nueva fila; COUNT/SUM confirman 4 y 340. El full sigue siendo el de 200 y DIFF1 no se modifica. Los cambios en la base no cambian retroactivamente los archivos ya creados.

**Fundamento técnico complementario:** Este segundo INSERT crea un cambio posterior al diferencial 1. Lo separamos para demostrar que DIFF2 incluye las extensiones modificadas desde el full, no únicamente desde DIFF1.

**Estado después (esperado):** 4 filas, 340.00.

**Por qué ejecutamos la consulta siguiente:** Con el estado de cuatro pedidos confirmado, crearemos DIFF2 sin introducir un full ordinario entre ambas copias.

## Paso 4 — Generar el segundo diferencial

**EJ03.P04 | Propósito de la consulta — lectura en clase**

Repetimos BACKUP DATABASE WITH DIFFERENTIAL, pero el objetivo ahora es comparar dos referencias en vez de simplemente generar un archivo. DIFF2 cubre las extensiones cambiadas desde el full de EJ02, no solo las cambiadas desde DIFF1.

**Estado antes:** La base de laboratorio existe y las operaciones previas han terminado. Este paso crea un archivo nuevo en la carpeta de respaldo del servidor.

**Antes de ejecutar, predice:** ¿Qué diferencial elegirías para el último estado?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ03.P03 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ03_DIFF2_', CONVERT(nvarchar(36), NEWID()), N'.bak');
BACKUP DATABASE [S14_BackupLab]
TO DISK = @file
WITH DIFFERENTIAL, CHECKSUM, NAME = N'S14_EJ03_DIFF2', STATS = 10;
SELECT @file AS ArchivoGenerado;
```

**Descomposición técnica y orden de escritura:** El nuevo GUID produce otro medio; el NAME DIFF2 permite encontrarlo inequívocamente. DIFFERENTIAL mantiene la misma base si ningún full ordinario intervino. No infieras dependencia a partir del tamaño de los archivos.

**Fundamento técnico complementario:** La misma opción DIFFERENTIAL conserva la misma base si no intervino otro full ordinario. Etiqueta distinta identifica el hito posterior.

**Estado después (esperado):** Nuevo .bak I con estado de cuatro pedidos.

**Por qué ejecutamos la consulta siguiente:** Tenemos la hipótesis de que ambos diferenciales dependen de EJ02. La próxima consulta la comprueba usando metadatos de SQL Server.

## Paso 5 — Comparar las bases diferenciales

**EJ03.P05 | Propósito de la consulta — lectura en clase**

Hasta aquí nuestra explicación es conceptual. Ahora vamos a demostrar la relación de dependencia con los identificadores de respaldo. Si los dos diferenciales apuntan al mismo checkpoint del full, queda claro por qué DIFF2 no necesita DIFF1 para restaurar ese hito.

**Estado antes:** Ambos diferenciales existen.

**Antes de ejecutar, predice:** ¿Debemos conservar DIFF1 para usar DIFF2?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ03.P04 separado por GO; selecciona solo este lote y pulsa F5.

```sql
SELECT name, type, checkpoint_lsn, database_backup_lsn,
    differential_base_lsn, backup_finish_date
FROM msdb.dbo.backupset
WHERE database_name = N'S14_BackupLab'
  AND name IN (N'S14_EJ02_FULL', N'S14_EJ03_DIFF1',
               N'S14_EJ03_DIFF2')
ORDER BY backup_set_id;
```

**Descomposición técnica y orden de escritura:** IN selecciona únicamente los tres nombres de la demostración; type diferencia D/I. checkpoint_lsn del full identifica su checkpoint; differential_base_lsn indica la base del diferencial de base única. Compara valores reales, no números inventados. ORDER BY backup_set_id muestra el orden de creación.

**Fundamento técnico complementario:** IN limita la consulta a los tres conjuntos. checkpoint_lsn del full y differential_base_lsn de los diferenciales permiten contrastar su base de datos de respaldo; en este laboratorio de base única, los diferenciales deben apuntar al mismo checkpoint del full. El LSN no es número de pedido ni fecha. No compares tamaños como prueba de dependencia.

**Estado después (esperado):** D, I, I; ambos I con la misma base diferencial del full.

**Por qué ejecutamos la consulta siguiente:** Con la relación D → I1 e I2 confirmada, EJ04 cambiará la pregunta: en lugar de guardar extensiones acumuladas, necesitaremos preservar intervalos del registro de transacciones.

## Auditoría del artefacto

| Bloque | Qué aporta | Efecto esperado |
|---|---|---|
| 1. Agregar el primer cambio | ¿El full anterior cambia al insertar? | 3 filas, 290.00. |
| 2. Generar el primer diferencial | ¿Se puede generar un diferencial sin base full válida? | Un .bak tipo I correspondiente al estado con tres pedidos. |
| 3. Agregar otro cambio | ¿DIFF2 dependerá de DIFF1? | 4 filas, 340.00. |
| 4. Generar el segundo diferencial | ¿Qué diferencial elegirías para el último estado? | Nuevo .bak I con estado de cuatro pedidos. |
| 5. Comparar las bases diferenciales | ¿Debemos conservar DIFF1 para usar DIFF2? | D, I, I; ambos I con la misma base diferencial del full. |

## Artefacto completo al terminar

Reconstrucción en el mismo orden de los microbloques. Es una referencia para comparar, no una orden de volver a ejecutar los bloques ya realizados. 

```sql
USE S14_BackupLab;
INSERT INTO dbo.Pedidos VALUES (103, N'Cliente C', 90.00);
SELECT COUNT(*) AS Pedidos, SUM(Importe) AS Total FROM dbo.Pedidos;

GO

USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ03_DIFF1_', CONVERT(nvarchar(36), NEWID()), N'.bak');
BACKUP DATABASE [S14_BackupLab]
TO DISK = @file
WITH DIFFERENTIAL, CHECKSUM, NAME = N'S14_EJ03_DIFF1', STATS = 10;
SELECT @file AS ArchivoGenerado;

GO

USE S14_BackupLab;
INSERT INTO dbo.Pedidos VALUES (104, N'Cliente D', 50.00);
SELECT COUNT(*) AS Pedidos, SUM(Importe) AS Total FROM dbo.Pedidos;

GO

USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ03_DIFF2_', CONVERT(nvarchar(36), NEWID()), N'.bak');
BACKUP DATABASE [S14_BackupLab]
TO DISK = @file
WITH DIFFERENTIAL, CHECKSUM, NAME = N'S14_EJ03_DIFF2', STATS = 10;
SELECT @file AS ArchivoGenerado;

GO

SELECT name, type, checkpoint_lsn, database_backup_lsn,
    differential_base_lsn, backup_finish_date
FROM msdb.dbo.backupset
WHERE database_name = N'S14_BackupLab'
  AND name IN (N'S14_EJ02_FULL', N'S14_EJ03_DIFF1',
               N'S14_EJ03_DIFF2')
ORDER BY backup_set_id;
```

## Antes de ejecutar o validar

Predice: ¿Debemos conservar DIFF1 para usar DIFF2? Explica la consecuencia concreta de cambiar el orden, usando los datos y los respaldos de este ejemplo.

## Ejecución y resultado esperado

Ejecuta únicamente los bloques pendientes, en orden, con las condiciones de la sección Preparación. 4 pedidos, 340.00. Dos I asociados al mismo full inicial.

## Interpretación

La diferencia es acumulativa por extensiones. Para el estado de DIFF2 en SIMPLE se necesita el full base y DIFF2, no DIFF1.

## Variación propuesta

Consulta el tamaño backup_size en msdb; no presupongas que DIFF2 es siempre más grande en bytes.

## Error o caso límite controlado

Un full ordinario externo redefine la base o el primer diferencial no encuentra base válida. No provoques errores destructivos ni alteres bases ajenas.

**Corrección razonada:** Inspecciona el historial, identifica el full base correcto y repite el ejercicio en una instancia aislada si se perdió la secuencia.

**Qué debes poder explicar:** Evitar repetir un respaldo completo con cada pequeño cambio y comprender la dependencia acumulativa. ¿Debemos conservar DIFF1 para usar DIFF2?

## Evidencia e interpretación del ejercicio

**Mapa de dependencias:**

| Hito | Filas de la base viva | Total | Dependencia de recuperación de ese hito |
|---|---:|---:|---|
| Full EJ02 | 2 | 200.00 | Full EJ02 |
| DIFF1 | 3 | 290.00 | Full EJ02 + DIFF1 |
| DIFF2 | 4 | 340.00 | Full EJ02 + DIFF2 |

En los metadatos, espera D, I, I. El checkpoint del full y la base LSN de ambos diferenciales deben corresponder. Si hicieras otro full entre DIFF1 y DIFF2, cambiarías la base del segundo. La tabla representa estados esperados de una restauración, que se comprobarán en la siguiente sesión, no resultados de una restauración ya realizada.

**Pregunta de cierre:** ¿Qué archivos se necesitan para el estado de 340?

## T03 — Tarea espejo de EJ03

**Enunciado:** Después de finalizar los ejemplos, crea un nuevo full ordinario y un diferencial del estado vigente; comprueba que su base es ese full, no el anterior. Esto establece una referencia inequívoca después del backup de grupo de EJ05.

**Artefacto:** nueva pestaña SSMS; conserva el ejemplo original. Ejecutar después de los ejemplos, con las restricciones de preparación.

**Razonamiento previo de la tarea:** Ya concluyó la demostración principal. Crea un full convencional nuevo y después un diferencial para demostrar que la referencia cambia; no hace falta insertar más pedidos. Identifica la correspondencia entre la base del diferencial y el checkpoint de ese nuevo full.

**Pista:** No agregues filas. Crea un full ordinario con etiqueta S14_T03_BASE, después el diferencial y consulta differential_base_lsn.

**Evidencia y criterio:** I asociado a S14_T03_BASE; sin nuevos pedidos.

**Error que debes evitar:** Suponer que el diferencial depende del último I.

# EJ04 — Iniciar FULL y mantener respaldos del registro

## Objetivo técnico: qué vamos a hacer y qué aprenderemos

SIMPLE no satisface una empresa que necesita recuperar operaciones entre respaldos de datos. Cambiaremos únicamente nuestra base de laboratorio a FULL y haremos un nuevo backup de datos ordinario para establecer la cadena después del cambio. A continuación confirmaremos un pedido nuevo, respaldaremos el log, modificaremos un importe en otra transacción y haremos un segundo log backup. Al consultar sus LSN observaremos cómo se registran los intervalos del log y por qué guardar un archivo .trn no reemplaza la necesidad del full. También distinguiremos confirmar una transacción de respaldarla.

**¿Qué problema concreto resolveremos?** Reducir la pérdida potencial de operaciones desde el último respaldo de datos, manteniendo la cadena del log.

**Modalidad:** Aula · 18 min orientativos.

## Paso 1 — Cambiar modelo de recuperación

**EJ04.P01 | Propósito de la consulta — lectura en clase**

SIMPLE permite full y diferencial, pero no BACKUP LOG. Si una empresa necesita recuperar un punto más reciente que el último respaldo de datos, el modelo FULL puede permitirlo con una cadena válida de logs. Cambiaremos el modelo de esta base controlada, no el de Northwind.

**Estado antes:** 4 pedidos, modelo SIMPLE. Los diferenciales de EJ03 ya existen.

**Antes de ejecutar, predice:** ¿FULL crea automáticamente archivos .trn?

**Acción exacta:** En SSMS, abre una nueva consulta para EJ04, escribe este primer lote y selecciona únicamente sus instrucciones antes de pulsar F5.

```sql
USE master;
ALTER DATABASE S14_BackupLab SET RECOVERY FULL;
SELECT name, recovery_model_desc FROM sys.databases
WHERE name = N'S14_BackupLab';
```

**Descomposición técnica y orden de escritura:** ALTER DATABASE SET RECOVERY FULL cambia la administración del log; SELECT confirma el ajuste efectivo. Los cuatro pedidos y sus importes permanecen iguales. FULL no crea archivos de respaldo ni garantiza por sí mismo una recuperación a cualquier instante.

**Fundamento técnico complementario:** ALTER DATABASE cambia la política de administración del log, no las filas. El cambio a FULL por sí solo no basta para comenzar una cadena válida de log backups: se necesita un respaldo de datos posterior al cambio.

**Estado después (esperado):** FULL visible en la consulta.

**Por qué ejecutamos la consulta siguiente:** Antes de emitir BACKUP LOG necesitamos un respaldo de datos después del cambio. Por eso el paso siguiente es un full ordinario, no un INSERT ni un log.

## Paso 2 — Establecer la base posterior al cambio

**EJ04.P02 | Propósito de la consulta — lectura en clase**

Acabamos de declarar FULL, pero aún falta establecer una referencia de respaldo posterior al cambio desde SIMPLE. Generaremos un full de los cuatro pedidos. Es distinto del full de EJ02: este pertenece al escenario de logs que vamos a construir.

**Estado antes:** La base de laboratorio existe y las operaciones previas han terminado. Este paso crea un archivo nuevo en la carpeta de respaldo del servidor.

**Antes de ejecutar, predice:** ¿Por qué no reutilizamos sin más el full de SIMPLE?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ04.P01 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ04_BASE_', CONVERT(nvarchar(36), NEWID()), N'.bak');
BACKUP DATABASE [S14_BackupLab]
TO DISK = @file
WITH CHECKSUM, NAME = N'S14_EJ04_BASE', STATS = 10;
SELECT @file AS ArchivoGenerado;
```

**Descomposición técnica y orden de escritura:** BACKUP DATABASE sin DIFFERENTIAL ni COPY_ONLY crea el full ordinario S14_EJ04_BASE. La ruta única conserva el full anterior. Esta copia inicia la preparación de la cadena de log y también redefine la base diferencial para futuros diferenciales.

**Fundamento técnico complementario:** Un full ordinario tras el cambio a FULL inicia el escenario de respaldo de log y establece una nueva base diferencial. Si se omitiera, el primer BACKUP LOG podría fallar por falta de respaldo de datos actual.

**Estado después (esperado):** D ordinario con los cuatro pedidos.

**Por qué ejecutamos la consulta siguiente:** Con la referencia de cuatro pedidos y 340 creada, podemos generar una transacción posterior cuya protección verificaremos con LOG1.

## Paso 3 — Confirmar una operación de negocio

**EJ04.P03 | Propósito de la consulta — lectura en clase**

Recordemos la sesión de transacciones: COMMIT confirma una operación en la base, pero confirmar no significa haber creado una copia del registro en otro medio. Insertaremos el pedido 105 por 75 dentro de una transacción y comprobaremos su confirmación antes de hacer el log backup.

**Estado antes:** La base FULL tiene cuatro pedidos y el nuevo full existe.

**Antes de ejecutar, predice:** ¿COMMIT significa que ya existe un archivo .trn?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ04.P02 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE S14_BackupLab;
SET XACT_ABORT ON;
BEGIN TRAN;
INSERT INTO dbo.Pedidos VALUES (105, N'Cliente E', 75.00);
COMMIT;
SELECT COUNT(*) AS Pedidos, SUM(Importe) AS Total FROM dbo.Pedidos;
```

**Descomposición técnica y orden de escritura:** SET XACT_ABORT ON ayuda a revertir ante errores de ejecución; BEGIN TRAN abre la unidad de trabajo; INSERT registra la venta; COMMIT la confirma. SELECT COUNT/SUM se ejecuta después para verificar 5 y 415. BACKUP LOG irá en otro lote fuera de la transacción.

**Fundamento técnico complementario:** BEGIN TRAN delimita la unidad de trabajo; INSERT registra el pedido; COMMIT confirma. XACT_ABORT ON revierte la transacción ante muchos errores de ejecución, evitando dejarla abierta en el laboratorio. El SELECT muestra estado confirmado. BACKUP LOG se ejecutará después, fuera de la transacción.

**Estado después (esperado):** 5 pedidos, 415.00.

**Por qué ejecutamos la consulta siguiente:** Ahora el pedido está confirmado en la base activa. Para preservar el intervalo de registro desde la referencia correspondiente, ejecutaremos LOG1.

## Paso 4 — Crear el primer log backup

**EJ04.P04 | Propósito de la consulta — lectura en clase**

La venta 105 ya existe y el full previo no la incluye como estado final. BACKUP LOG permite conservar el tramo de registro necesario para avanzar en la recuperación. No estamos creando un diferencial ni copiando el archivo .ldf con el explorador.

**Estado antes:** La base de laboratorio existe y las operaciones previas han terminado. Este paso crea un archivo nuevo en la carpeta de respaldo del servidor.

**Antes de ejecutar, predice:** ¿El log reemplaza el full?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ04.P03 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ04_LOG1_', CONVERT(nvarchar(36), NEWID()), N'.trn');
BACKUP LOG [S14_BackupLab]
TO DISK = @file
WITH CHECKSUM, NAME = N'S14_EJ04_LOG1', STATS = 10;
SELECT @file AS ArchivoGenerado;
```

**Descomposición técnica y orden de escritura:** BACKUP LOG sustituye BACKUP DATABASE; la extensión .trn es una convención. NAME S14_EJ04_LOG1 identifica el conjunto; CHECKSUM y STATS cumplen el mismo papel que en los full. El archivo se crea fuera de la transacción de negocio.

**Fundamento técnico complementario:** BACKUP LOG respalda el registro desde el punto correspondiente de la cadena; usa extensión .trn por convención. El full de EJ04 y el log son artefactos distintos. No ejecutes BACKUP LOG dentro de BEGIN TRAN.

**Estado después (esperado):** Conjunto L y archivo .trn.

**Por qué ejecutamos la consulta siguiente:** Con LOG1 disponible, modificaremos el mismo pedido para que LOG2 tenga un hito distinto y podamos interpretar la secuencia.

## Paso 5 — Confirmar una modificación posterior

**EJ04.P05 | Propósito de la consulta — lectura en clase**

Ahora el cliente modifica la venta 105 de 75 a 100. Este cambio no incrementa el número de filas, pero sí el importe total. Es útil para distinguir una inserción de una actualización y demostrar que el log registra ambos tipos de operación.

**Estado antes:** LOG1 terminado; pedido 105 vale 75.00.

**Antes de ejecutar, predice:** ¿Cuánto aumentó el total?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ04.P04 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE S14_BackupLab;
SET XACT_ABORT ON;
BEGIN TRAN;
UPDATE dbo.Pedidos SET Importe = 100.00 WHERE PedidoID = 105;
COMMIT;
SELECT PedidoID, Importe FROM dbo.Pedidos WHERE PedidoID = 105;
SELECT SUM(Importe) AS Total FROM dbo.Pedidos;
```

**Descomposición técnica y orden de escritura:** UPDATE modifica Importe; WHERE PedidoID=105 restringe el efecto a esa fila. COMMIT confirma. El primer SELECT observa el pedido concreto; el segundo SUM confirma el total 440. El estado esperado sigue siendo cinco pedidos.

**Fundamento técnico complementario:** UPDATE cambia solo la fila 105 gracias a WHERE. COMMIT confirma el nuevo valor; al separar esta operación de la anterior podemos distinguir los intervalos respaldados. Sin WHERE, cambiaríamos otros pedidos.

**Estado después (esperado):** Pedido 105 = 100.00; total 440.00.

**Por qué ejecutamos la consulta siguiente:** La versión de 100 existe después de LOG1. Haremos un segundo log backup para conservar el intervalo posterior; no podemos esperar que LOG1 contenga un cambio que todavía no existía.

## Paso 6 — Crear el segundo log backup

**EJ04.P06 | Propósito de la consulta — lectura en clase**

LOG2 preserva el siguiente intervalo de la cadena. Aunque el archivo tenga una etiqueta semejante a LOG1, su función no es acumulativa como la de DIFF2. En la recuperación se deben conservar los logs necesarios en orden y sin huecos.

**Estado antes:** La base de laboratorio existe y las operaciones previas han terminado. Este paso crea un archivo nuevo en la carpeta de respaldo del servidor.

**Antes de ejecutar, predice:** ¿Podrías saltar un log necesario de la cadena?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ04.P05 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ04_LOG2_', CONVERT(nvarchar(36), NEWID()), N'.trn');
BACKUP LOG [S14_BackupLab]
TO DISK = @file
WITH CHECKSUM, NAME = N'S14_EJ04_LOG2', STATS = 10;
SELECT @file AS ArchivoGenerado;
```

**Descomposición técnica y orden de escritura:** BACKUP LOG ordinario crea un conjunto L nuevo. No se usa COPY_ONLY en los log backups de esta secuencia. El GUID evita sobrescribir LOG1. Conserva ambas rutas y no ejecutes otros log backups externos durante la demostración.

**Fundamento técnico complementario:** Este BACKUP LOG ordinario continúa la cadena. Los conjuntos de log se requieren en orden lógico; un respaldo posterior no elimina la necesidad de los intervalos previos.

**Estado después (esperado):** Segundo L, archivo .trn independiente.

**Por qué ejecutamos la consulta siguiente:** Ya podemos leer los intervalos de registro de BASE, LOG1 y LOG2 para identificar la secuencia técnica en vez de guiarnos solo por nombres.

## Paso 7 — Leer los intervalos de la cadena

**EJ04.P07 | Propósito de la consulta — lectura en clase**

Para saber qué conjunto precede a otro, necesitamos metadatos del log. first_lsn y last_lsn delimitan los intervalos registrados; el historial ordenado nos ayuda a identificar la secuencia, aunque una restauración real exige comprobar la ruta de recuperación y todos los medios.

**Estado antes:** Existen el full y ambos logs.

**Antes de ejecutar, predice:** ¿Qué pasa si falta LOG1 y era necesario?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ04.P06 separado por GO; selecciona solo este lote y pulsa F5.

```sql
SELECT name, type, first_lsn, last_lsn, backup_finish_date
FROM msdb.dbo.backupset
WHERE database_name = N'S14_BackupLab'
  AND name IN (N'S14_EJ04_BASE', N'S14_EJ04_LOG1', N'S14_EJ04_LOG2')
ORDER BY backup_set_id;
```

**Descomposición técnica y orden de escritura:** name/type identifican D y L; first_lsn/last_lsn describen límites del registro; backup_finish_date informa finalización, no sustituye LSN. El filtro excluye los diferenciales anteriores. No exijas igualdad aritmética de límites en todos los escenarios ni declares restauración exitosa por ver tres filas.

**Fundamento técnico complementario:** first_lsn y last_lsn describen el intervalo registrado; last_lsn es el LSN siguiente al conjunto. Observa cobertura sin huecos, no exijas igualdad exacta universal: puede haber solapamientos. El orden por backup_set_id refleja la secuencia controlada.

**Estado después (esperado):** D, L, L; intervalos de log compatibles en el laboratorio.

**Por qué ejecutamos la consulta siguiente:** Con la cadena conceptual formada, EJ05 cambia el alcance del backup desde la base completa hacia un grupo de archivos, manteniendo FULL y los logs.

## Auditoría del artefacto

| Bloque | Qué aporta | Efecto esperado |
|---|---|---|
| 1. Cambiar modelo de recuperación | ¿FULL crea automáticamente archivos .trn? | FULL visible en la consulta. |
| 2. Establecer la base posterior al cambio | ¿Por qué no reutilizamos sin más el full de SIMPLE? | D ordinario con los cuatro pedidos. |
| 3. Confirmar una operación de negocio | ¿COMMIT significa que ya existe un archivo .trn? | 5 pedidos, 415.00. |
| 4. Crear el primer log backup | ¿El log reemplaza el full? | Conjunto L y archivo .trn. |
| 5. Confirmar una modificación posterior | ¿Cuánto aumentó el total? | Pedido 105 = 100.00; total 440.00. |
| 6. Crear el segundo log backup | ¿Podrías saltar un log necesario de la cadena? | Segundo L, archivo .trn independiente. |
| 7. Leer los intervalos de la cadena | ¿Qué pasa si falta LOG1 y era necesario? | D, L, L; intervalos de log compatibles en el laboratorio. |

## Artefacto completo al terminar

Reconstrucción en el mismo orden de los microbloques. Es una referencia para comparar, no una orden de volver a ejecutar los bloques ya realizados. 

```sql
USE master;
ALTER DATABASE S14_BackupLab SET RECOVERY FULL;
SELECT name, recovery_model_desc FROM sys.databases
WHERE name = N'S14_BackupLab';

GO

USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ04_BASE_', CONVERT(nvarchar(36), NEWID()), N'.bak');
BACKUP DATABASE [S14_BackupLab]
TO DISK = @file
WITH CHECKSUM, NAME = N'S14_EJ04_BASE', STATS = 10;
SELECT @file AS ArchivoGenerado;

GO

USE S14_BackupLab;
SET XACT_ABORT ON;
BEGIN TRAN;
INSERT INTO dbo.Pedidos VALUES (105, N'Cliente E', 75.00);
COMMIT;
SELECT COUNT(*) AS Pedidos, SUM(Importe) AS Total FROM dbo.Pedidos;

GO

USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ04_LOG1_', CONVERT(nvarchar(36), NEWID()), N'.trn');
BACKUP LOG [S14_BackupLab]
TO DISK = @file
WITH CHECKSUM, NAME = N'S14_EJ04_LOG1', STATS = 10;
SELECT @file AS ArchivoGenerado;

GO

USE S14_BackupLab;
SET XACT_ABORT ON;
BEGIN TRAN;
UPDATE dbo.Pedidos SET Importe = 100.00 WHERE PedidoID = 105;
COMMIT;
SELECT PedidoID, Importe FROM dbo.Pedidos WHERE PedidoID = 105;
SELECT SUM(Importe) AS Total FROM dbo.Pedidos;

GO

USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ04_LOG2_', CONVERT(nvarchar(36), NEWID()), N'.trn');
BACKUP LOG [S14_BackupLab]
TO DISK = @file
WITH CHECKSUM, NAME = N'S14_EJ04_LOG2', STATS = 10;
SELECT @file AS ArchivoGenerado;

GO

SELECT name, type, first_lsn, last_lsn, backup_finish_date
FROM msdb.dbo.backupset
WHERE database_name = N'S14_BackupLab'
  AND name IN (N'S14_EJ04_BASE', N'S14_EJ04_LOG1', N'S14_EJ04_LOG2')
ORDER BY backup_set_id;
```

## Antes de ejecutar o validar

Predice: ¿Qué pasa si falta LOG1 y era necesario? Explica la consecuencia concreta de cambiar el orden, usando los datos y los respaldos de este ejemplo.

## Ejecución y resultado esperado

Ejecuta únicamente los bloques pendientes, en orden, con las condiciones de la sección Preparación. FULL, cinco pedidos, 440.00; un D y dos L.

## Interpretación

El modelo permite log backups, pero lograr el RPO requiere frecuencia y una cadena conservada. No ejecutaremos restauración real en esta sesión.

## Variación propuesta

Repite la consulta final ordenando por backup_finish_date y compara la secuencia; no generes logs adicionales antes de EJ05.

## Error o caso límite controlado

BACKUP LOG en SIMPLE o antes de iniciar la cadena. No provoques errores destructivos ni alteres bases ajenas.

**Corrección razonada:** Consulta el modelo; en FULL realiza el respaldo de datos inicial. No cambies a SIMPLE para liberar espacio: rompe la continuidad del log.

**Qué debes poder explicar:** Reducir la pérdida potencial de operaciones desde el último respaldo de datos, manteniendo la cadena del log. ¿Qué pasa si falta LOG1 y era necesario?

## Evidencia e interpretación del ejercicio

**Línea de tiempo:**

| Hito | Pedidos | Total | Pedido 105 | Tipo |
|---|---:|---:|---|---|
| BASE | 4 | 340.00 | No existe | D |
| LOG1 | 5 | 415.00 | 75.00 | L |
| LOG2 | 5 | 440.00 | 100.00 | L |

El camino didáctico hacia el último hito es BASE + LOG1 + LOG2, con los logs pertinentes y sin huecos. Si LOG1 falta, LOG2 por sí solo no reemplaza necesariamente el intervalo perdido. Si BACKUP LOG se ejecuta antes de establecer un respaldo de datos tras cambiar a FULL, puede fallar. Si COMMIT no ocurre antes del hito, no hemos confirmado la venta que queremos observar. Los límites LSN reales dependen del motor.

**Pregunta de cierre:** ¿Qué diferencia existe entre COMMIT y BACKUP LOG?

## T04 — Tarea espejo de EJ04

**Enunciado:** Agrega un tercer respaldo ordinario del log al final de la práctica y comprueba que aparece como L.

**Artefacto:** nueva pestaña SSMS; conserva el ejemplo original. Ejecutar después de los ejemplos, con las restricciones de preparación.

**Razonamiento previo de la tarea:** Con la base en FULL y la cadena vigente, crea un nuevo respaldo de log ordinario. No inventes otra venta: el objetivo es demostrar que el backup es una operación distinta de INSERT y que el historial lo clasifica como L.

**Pista:** Usa BACKUP LOG con una etiqueta nueva. No cambies el modelo ni elimines archivos.

**Evidencia y criterio:** Nuevo L, sin modificar pedidos.

**Error que debes evitar:** Ejecutar BACKUP DATABASE pensando que es log.

# EJ05 — Respaldar el grupo de archivos PRIMARY

## Objetivo técnico: qué vamos a hacer y qué aprenderemos

Una base grande puede requerir respaldos por archivos o grupos de archivos. Nuestro laboratorio tiene un grupo PRIMARY, suficiente para estudiar la sintaxis sin crear una estructura de almacenamiento innecesaria. Primero identificaremos su nombre y los archivos que contiene, luego respaldaremos explícitamente ese grupo bajo FULL y finalmente respaldaremos el log. El objetivo es distinguir el alcance de un conjunto tipo F de un conjunto tipo D, aunque en esta base pequeña PRIMARY contenga todos los datos. La restauración por archivos exige considerar el log y la coherencia con el resto de la base, por lo que no la ejecutaremos todavía.

**¿Qué problema concreto resolveremos?** Comprender el respaldo selectivo por grupos y sus requisitos de recuperación.

**Modalidad:** Aula · 9 min orientativos.

## Paso 1 — Localizar el grupo y sus archivos

**EJ05.P01 | Propósito de la consulta — lectura en clase**

Un grupo de archivos es una agrupación lógica de archivos de datos; no es una tabla ni una carpeta de Windows. Antes de respaldarlo debemos saber su nombre exacto. En esta base pequeña, PRIMARY contiene los datos y no hay un segundo grupo, así que demostraremos la selección y el tipo F, no una reducción real de tamaño.

**Estado antes:** La base está en FULL con la cadena iniciada.

**Antes de ejecutar, predice:** ¿El archivo de log aparece en PRIMARY?

**Acción exacta:** En SSMS, abre una nueva consulta para EJ05, escribe este primer lote y selecciona únicamente sus instrucciones antes de pulsar F5.

```sql
USE S14_BackupLab;
SELECT fg.name AS Grupo, df.name AS ArchivoLogico,
    df.type_desc, df.physical_name
FROM sys.filegroups AS fg
JOIN sys.database_files AS df ON fg.data_space_id = df.data_space_id;
```

**Descomposición técnica y orden de escritura:** sys.filegroups describe grupos; sys.database_files describe archivos. El JOIN por data_space_id vincula archivos de datos al grupo; el log no pertenece a un filegroup. physical_name es la ruta física y ArchivoLogico es el nombre que admite FILE.

**Fundamento técnico complementario:** sys.filegroups lista grupos de datos; sys.database_files lista archivos. data_space_id enlaza ambos. El LOG no pertenece a un filegroup de datos. ArchivoLogico es el identificador SQL, no la ruta física.

**Estado después (esperado):** Grupo PRIMARY y su archivo de datos.

**Por qué ejecutamos la consulta siguiente:** Ya sabemos que PRIMARY existe. Ejecutaremos la variante FILEGROUP usando el nombre del catálogo y no la ruta física del MDF.

## Paso 2 — Respaldar explícitamente PRIMARY

**EJ05.P02 | Propósito de la consulta — lectura en clase**

El full anterior protegió toda la base. Aquí queremos solicitar expresamente una unidad de almacenamiento, PRIMARY. Es una diferencia de alcance de la instrucción: en bases con varios grupos permite seleccionar un grupo, pero aquí no estamos simulando una estrategia selectiva completa.

**Estado antes:** La base de laboratorio existe y las operaciones previas han terminado. Este paso crea un archivo nuevo en la carpeta de respaldo del servidor.

**Antes de ejecutar, predice:** ¿El tipo esperado es D?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ05.P01 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ05_FG_', CONVERT(nvarchar(36), NEWID()), N'.bak');
BACKUP DATABASE [S14_BackupLab] FILEGROUP = N'PRIMARY'
TO DISK = @file
WITH CHECKSUM, NAME = N'S14_EJ05_FG', STATS = 10;
SELECT @file AS ArchivoGenerado;
```

**Descomposición técnica y orden de escritura:** FILEGROUP = N'PRIMARY' limita los archivos de datos seleccionados. Bajo FULL se pueden respaldar grupos de lectura/escritura. En SIMPLE los backups de grupos individuales de este tipo se limitan a grupos de solo lectura; no cambies el modelo para probar un error. La salida esperada es F, no D.

**Fundamento técnico complementario:** FILEGROUP = N'PRIMARY' delimita el conjunto al grupo. En FULL se admiten grupos de lectura/escritura; en SIMPLE solo los grupos de solo lectura para este tipo de backup. El archivo resultante no debe tratarse como un full de base convencional.

**Estado después (esperado):** Conjunto F.

**Por qué ejecutamos la consulta siguiente:** Un grupo de lectura/escritura respaldado no basta para reconstruir coherencia con los demás archivos. Conservaremos también el log correspondiente.

## Paso 3 — Respaldar el log posterior al grupo

**EJ05.P03 | Propósito de la consulta — lectura en clase**

Los datos respaldados por archivo y el resto de la base deben poder ponerse en un estado coherente. Por eso en un escenario FULL se conservan los logs requeridos que cubren los respaldos de archivo. Generaremos un log posterior sin eliminar ninguno anterior.

**Estado antes:** La base de laboratorio existe y las operaciones previas han terminado. Este paso crea un archivo nuevo en la carpeta de respaldo del servidor.

**Antes de ejecutar, predice:** ¿Por qué guardamos también los logs?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ05.P02 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ05_LOG_', CONVERT(nvarchar(36), NEWID()), N'.trn');
BACKUP LOG [S14_BackupLab]
TO DISK = @file
WITH CHECKSUM, NAME = N'S14_EJ05_LOG', STATS = 10;
SELECT @file AS ArchivoGenerado;
```

**Descomposición técnica y orden de escritura:** BACKUP LOG produce otro L, S14_EJ05_LOG. No es un respaldo exclusivo de PRIMARY; es el registro de la base. El archivo .trn no sustituye el .bak del grupo ni las copias previas requeridas.

**Fundamento técnico complementario:** Con un respaldo de archivos de lectura/escritura en FULL se necesita conservar los logs pertinentes para llevar los archivos a un estado coherente al restaurar. Este respaldo continúa la cadena, no convierte el conjunto F en D.

**Estado después (esperado):** Un L posterior al backup de grupo.

**Por qué ejecutamos la consulta siguiente:** Consultaremos juntos los dos nuevos conjuntos para demostrar que se crearon dos artefactos de naturaleza diferente.

## Paso 4 — Distinguir tipos en historial

**EJ05.P04 | Propósito de la consulta — lectura en clase**

El historial nos permite verificar que el comando realmente se clasificó como un backup de archivo o grupo y no como otro full de base. La segunda fila representa el log posterior. Esta comparación es la evidencia de que comprendemos la diferencia de alcance.

**Estado antes:** El backup del grupo y log terminaron.

**Antes de ejecutar, predice:** ¿El conjunto F sustituye el full de EJ04?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ05.P03 separado por GO; selecciona solo este lote y pulsa F5.

```sql
SELECT name, type, backup_finish_date
FROM msdb.dbo.backupset
WHERE database_name = N'S14_BackupLab'
  AND name IN (N'S14_EJ05_FG', N'S14_EJ05_LOG')
ORDER BY backup_set_id;
```

**Descomposición técnica y orden de escritura:** name permite leer la etiqueta, type distingue F y L, backup_finish_date muestra finalización. IN selecciona ambos y backup_set_id ordena su registro. No deduzcas que un F independiente puede recuperar toda una base con varios grupos.

**Fundamento técnico complementario:** type F corresponde a archivo/grupo; L corresponde al log. El orden demuestra que el log posterior existe.

**Estado después (esperado):** F, L.

**Por qué ejecutamos la consulta siguiente:** Ya podemos inventariar todos los medios generados y comprobar su legibilidad en EJ06.

## Auditoría del artefacto

| Bloque | Qué aporta | Efecto esperado |
|---|---|---|
| 1. Localizar el grupo y sus archivos | ¿El archivo de log aparece en PRIMARY? | Grupo PRIMARY y su archivo de datos. |
| 2. Respaldar explícitamente PRIMARY | ¿El tipo esperado es D? | Conjunto F. |
| 3. Respaldar el log posterior al grupo | ¿Por qué guardamos también los logs? | Un L posterior al backup de grupo. |
| 4. Distinguir tipos en historial | ¿El conjunto F sustituye el full de EJ04? | F, L. |

## Artefacto completo al terminar

Reconstrucción en el mismo orden de los microbloques. Es una referencia para comparar, no una orden de volver a ejecutar los bloques ya realizados. 

```sql
USE S14_BackupLab;
SELECT fg.name AS Grupo, df.name AS ArchivoLogico,
    df.type_desc, df.physical_name
FROM sys.filegroups AS fg
JOIN sys.database_files AS df ON fg.data_space_id = df.data_space_id;

GO

USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ05_FG_', CONVERT(nvarchar(36), NEWID()), N'.bak');
BACKUP DATABASE [S14_BackupLab] FILEGROUP = N'PRIMARY'
TO DISK = @file
WITH CHECKSUM, NAME = N'S14_EJ05_FG', STATS = 10;
SELECT @file AS ArchivoGenerado;

GO

USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta de backup no disponible.', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
    N'S14_EJ05_LOG_', CONVERT(nvarchar(36), NEWID()), N'.trn');
BACKUP LOG [S14_BackupLab]
TO DISK = @file
WITH CHECKSUM, NAME = N'S14_EJ05_LOG', STATS = 10;
SELECT @file AS ArchivoGenerado;

GO

SELECT name, type, backup_finish_date
FROM msdb.dbo.backupset
WHERE database_name = N'S14_BackupLab'
  AND name IN (N'S14_EJ05_FG', N'S14_EJ05_LOG')
ORDER BY backup_set_id;
```

## Antes de ejecutar o validar

Predice: ¿El conjunto F sustituye el full de EJ04? Explica la consecuencia concreta de cambiar el orden, usando los datos y los respaldos de este ejemplo.

## Ejecución y resultado esperado

Ejecuta únicamente los bloques pendientes, en orden, con las condiciones de la sección Preparación. Un F y un L; datos intactos (5 pedidos, 440.00).

## Interpretación

El alcance del grupo es distinto del alcance de base completa. El log es imprescindible para la estrategia de recuperación de archivos de lectura/escritura.

## Variación propuesta

Usa la consulta inicial para identificar el nombre lógico y compara con la sintaxis FILE = nombre lógico de la diapositiva.

## Error o caso límite controlado

Confundir nombre físico con nombre lógico o usar FILEGROUP en SIMPLE sobre PRIMARY de lectura/escritura. No provoques errores destructivos ni alteres bases ajenas.

**Corrección razonada:** Usa el nombre retornado por sys.filegroups; conserva FULL y la cadena; no modifiques grupos reales.

**Qué debes poder explicar:** Comprender el respaldo selectivo por grupos y sus requisitos de recuperación. ¿El conjunto F sustituye el full de EJ04?

## Evidencia e interpretación del ejercicio

**Resultado y alcance:** se espera PRIMARY en el catálogo, F para S14_EJ05_FG y L para S14_EJ05_LOG. El total de pedidos permanece 440.00. En una base con PRIMARY y FG_Historico, respaldar solo FG_Historico sería realmente selectivo; aquí PRIMARY es el único grupo, por lo que no se afirma ahorro de espacio ni tiempo. Si no se preservan los logs que cubren los respaldos de archivo, puede faltar información para recuperar coherentemente la base. No se prueba restauración por grupos en esta sesión.

**Pregunta de cierre:** ¿Por qué FILE recibe un nombre lógico y no una ruta MDF?

## T05 — Tarea espejo de EJ05

**Enunciado:** Crea un backup del archivo lógico de datos de PRIMARY en lugar del grupo y luego un log ordinario.

**Artefacto:** nueva pestaña SSMS; conserva el ejemplo original. Ejecutar después de los ejemplos, con las restricciones de preparación.

**Razonamiento previo de la tarea:** En EJ05 elegiste un grupo; ahora elige un archivo de datos dentro de PRIMARY a través de su nombre lógico. Explica por qué la ruta física no es el identificador requerido y conserva un log posterior.

**Pista:** Consulta el nombre lógico; usa FILE = @variable. No uses la ruta MDF como identificador.

**Evidencia y criterio:** F y L en el historial.

**Error que debes evitar:** Usar ruta física en FILE.

# EJ06 — Verificar los medios y diseñar la estrategia RPO/RTO

## Objetivo técnico: qué vamos a hacer y qué aprenderemos

Hasta aquí hemos generado varios archivos, pero un historial de éxito no garantiza que sigan disponibles ni que puedan recuperarse dentro del tiempo requerido. Consultaremos los medios registrados, seleccionaremos el full de EJ04 y los dos respaldos de log y ejecutaremos VERIFYONLY sobre cada uno de ellos. Luego construiremos una simulación con horas concretas para distinguir el punto de recuperación objetivo del tiempo de recuperación objetivo. La evidencia será una relación entre archivos, secuencia y objetivos; entenderemos también por qué una verificación de lectura no reemplaza una prueba real de restauración.

**¿Qué problema concreto resolveremos?** Determinar qué copias conservar, cómo comprobarlas y qué objetivos de servicio pueden cubrir.

**Modalidad:** Aula · 15 min orientativos.

## Paso 1 — Inventariar respaldos con sus medios

**EJ06.P01 | Propósito de la consulta — lectura en clase**

Tener archivos con nombres correctos no garantiza que puedan leerse ni que sigan en la ubicación original. Primero vamos a construir un inventario que reúna tipo, posición, checksum, fechas, intervalos y destino. Es la información mínima para localizar las copias a verificar.

**Estado antes:** Hay respaldos D, I, L y F. No se han borrado archivos.

**Antes de ejecutar, predice:** ¿El nombre de archivo permite saber si es diferencial?

**Acción exacta:** En SSMS, abre una nueva consulta para EJ06, escribe este primer lote y selecciona únicamente sus instrucciones antes de pulsar F5.

```sql
SELECT b.name, b.type, b.position, b.has_backup_checksums,
    b.backup_finish_date, b.first_lsn, b.last_lsn,
    m.physical_device_name
FROM msdb.dbo.backupset AS b
JOIN msdb.dbo.backupmediafamily AS m
    ON m.media_set_id = b.media_set_id
WHERE b.database_name = N'S14_BackupLab'
ORDER BY b.backup_set_id;
```

**Descomposición técnica y orden de escritura:** backupset b y backupmediafamily m se unen por media_set_id. position identifica el conjunto dentro del medio; has_backup_checksums indica si se generó checksum; physical_device_name es el destino registrado, no una prueba de que exista. first_lsn y last_lsn sirven para planificar una secuencia.

**Fundamento técnico complementario:** position es el número del conjunto dentro del medio, necesario si hay varios. has_backup_checksums indica si se generaron checksums. physical_device_name es el destino registrado, no una comprobación de existencia. El filtro impide mezclar bases.

**Estado después (esperado):** Inventario de todos los respaldos del laboratorio.

**Por qué ejecutamos la consulta siguiente:** Identificamos S14_EJ04_BASE como referencia del escenario FULL. Ahora recuperaremos su ruta exacta para comprobar el medio, no para restaurarlo.

## Paso 2 — Verificar un conjunto de respaldo

**EJ06.P02 | Propósito de la consulta — lectura en clase**

El full de referencia es el primer medio que necesitamos para la demostración de recuperación con LOG1 y LOG2. En lugar de escribir a mano una ruta que contiene un GUID, la consultaremos en msdb y la pasaremos a VERIFYONLY.

**Estado antes:** Se conoce la etiqueta del full inicial de la cadena FULL.

**Antes de ejecutar, predice:** ¿VERIFYONLY prueba que todas las tablas restauradas funcionarán?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ06.P01 separado por GO; selecciona solo este lote y pulsa F5.

```sql
DECLARE @file nvarchar(4000), @pos int;
SELECT TOP (1) @file = m.physical_device_name, @pos = b.position
FROM msdb.dbo.backupset AS b
JOIN msdb.dbo.backupmediafamily AS m
    ON b.media_set_id = m.media_set_id
WHERE b.database_name = N'S14_BackupLab'
  AND b.name = N'S14_EJ04_BASE'
ORDER BY b.backup_set_id DESC;
IF @file IS NULL THROW 51000, 'No se encontro el respaldo.', 1;
RESTORE VERIFYONLY FROM DISK = @file
WITH FILE = @pos, CHECKSUM;
```

**Descomposición técnica y orden de escritura:** DECLARE crea @file y @pos inicialmente NULL; SELECT TOP (1) asigna ruta y posición del conjunto por etiqueta. Si no hay coincidencia, THROW evita intentar una verificación sin ruta. RESTORE VERIFYONLY FROM DISK comprueba que el conjunto es legible y completo, y CHECKSUM verifica los checksums disponibles. FILE selecciona la posición interna; no se crea una base restaurada.

**Fundamento técnico complementario:** SELECT asigna ruta y posición del último conjunto coincidente. IF impide verificar una ruta desconocida. RESTORE VERIFYONLY verifica que el conjunto sea completo y legible y comprueba checksums cuando están presentes; WITH FILE selecciona la posición exacta. No crea ni modifica una base restaurada. Aunque el comando empieza con RESTORE, no es una restauración real.

**Estado después (esperado):** Mensaje de conjunto válido si el medio se encuentra legible.

**Por qué ejecutamos la consulta siguiente:** La verificación del full no dice nada sobre los otros archivos. Debemos comprobar LOG1 y LOG2 individualmente.

## Paso 3 — Comprobar los dos logs de la cadena

**EJ06.P03 | Propósito de la consulta — lectura en clase**

Una secuencia de recuperación depende de varios medios. Vamos a verificar los dos logs por separado para evitar asumir que el éxito del full garantiza el resto. Usaremos la misma lógica de localización, pero cambiaremos la etiqueta y reiniciaremos las variables antes de la segunda consulta.

**Estado antes:** El full fue verificado; faltan LOG1 y LOG2.

**Antes de ejecutar, predice:** ¿Por qué reiniciar @file antes de buscar LOG2?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ06.P02 separado por GO; selecciona solo este lote y pulsa F5.

```sql
DECLARE @label sysname, @file nvarchar(4000), @pos int;
SET @label = N'S14_EJ04_LOG1';
SELECT TOP (1) @file = m.physical_device_name, @pos = b.position
FROM msdb.dbo.backupset AS b
JOIN msdb.dbo.backupmediafamily AS m
    ON b.media_set_id = m.media_set_id
WHERE b.database_name = N'S14_BackupLab' AND b.name = @label
ORDER BY b.backup_set_id DESC;
IF @file IS NULL THROW 51000, 'Log no encontrado.', 1;
RESTORE VERIFYONLY FROM DISK = @file WITH FILE = @pos, CHECKSUM;
SET @label = N'S14_EJ04_LOG2';
SET @file = NULL;
SET @pos = NULL;
SELECT TOP (1) @file = m.physical_device_name, @pos = b.position
FROM msdb.dbo.backupset AS b
JOIN msdb.dbo.backupmediafamily AS m
    ON b.media_set_id = m.media_set_id
WHERE b.database_name = N'S14_BackupLab' AND b.name = @label
ORDER BY b.backup_set_id DESC;
IF @file IS NULL THROW 51000, 'Log no encontrado.', 1;
RESTORE VERIFYONLY FROM DISK = @file WITH FILE = @pos, CHECKSUM;
```

**Descomposición técnica y orden de escritura:** Primera búsqueda: @label=LOG1, asignación y VERIFYONLY. Segunda: @label=LOG2, @file=NULL y @pos=NULL, nueva asignación y verificación. Si un SELECT no encuentra filas, las variables pueden conservar su valor anterior; reiniciarlas evita verificar el mismo medio dos veces. Cada VERIFYONLY comprueba un conjunto, no la cadena completa.

**Fundamento técnico complementario:** Reutilizamos variables con otra etiqueta. Antes de la segunda búsqueda asignamos NULL a ruta y posición: SELECT sin coincidencias deja variables con su valor anterior; de lo contrario podríamos verificar LOG1 dos veces creyendo que verificamos LOG2. Cada VERIFYONLY examina un medio independiente, no la continuidad de la cadena.

**Estado después (esperado):** Dos comprobaciones de legibilidad, más la del full del paso previo.

**Por qué ejecutamos la consulta siguiente:** Al terminar tendremos tres verificaciones esperadas. Ahora necesitamos traducir una posible recuperación a objetivos de servicio, sin afirmar que ya medimos una restauración.

## Paso 4 — Cuantificar el escenario de recuperación

**EJ06.P04 | Propósito de la consulta — lectura en clase**

La empresa plantea recuperar como máximo cinco minutos de información y volver a operar en treinta. Supongamos que el fallo ocurre a las 10:17, el último punto recuperable es 10:15 y el servicio vuelve a las 10:42. Con esos datos vamos a calcular dos magnitudes diferentes y compararlas con sus límites.

**Estado antes:** La validación técnica está separada de la simulación de objetivos de negocio.

**Antes de ejecutar, predice:** ¿RPO y RTO son lo mismo?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ06.P03 separado por GO; selecciona solo este lote y pulsa F5.

```sql
DECLARE @fallo datetime2 = '2026-12-03T10:17:00';
DECLARE @ultimoLog datetime2 = '2026-12-03T10:15:00';
DECLARE @servicio datetime2 = '2026-12-03T10:42:00';
SELECT DATEDIFF(MINUTE, @ultimoLog, @fallo) AS PerdidaMinutos,
    DATEDIFF(MINUTE, @fallo, @servicio) AS InterrupcionMinutos,
    5 AS RPO_Objetivo, 30 AS RTO_Objetivo;
```

**Descomposición técnica y orden de escritura:** DATEDIFF(MINUTE,@ultimoLog,@fallo) calcula 2; DATEDIFF(MINUTE,@fallo,@servicio) calcula 25. Las columnas 5 y 30 representan objetivos, no tiempos medidos. En este ejemplo las horas están alineadas al minuto; el último log se supone recuperable hasta 10:15. Cumple 2 ≤ 5 y 25 ≤ 30, sujeto a esas hipótesis.

**Fundamento técnico complementario:** datetime2 representa los instantes hipotéticos. DATEDIFF(MINUTE, inicio, fin) calcula los minutos entre marcas exactas de este caso. RPO objetivo 5 min limita pérdida temporal; RTO objetivo 30 min limita indisponibilidad. Los valores observados son 2 y 25 minutos, respectivamente, suponiendo que se pueda recuperar hasta 10:15 y que no haya tail-log adicional utilizable. No son mediciones reales de este laboratorio.

**Estado después (esperado):** Pérdida 2 min, interrupción 25 min; ambos dentro de objetivos.

**Por qué ejecutamos la consulta siguiente:** Si la empresa exige este RPO, los respaldos deben realizarse y supervisarse periódicamente. EJ07 reutilizará el cursor para automatizar una copia adicional controlada.

## Auditoría del artefacto

| Bloque | Qué aporta | Efecto esperado |
|---|---|---|
| 1. Inventariar respaldos con sus medios | ¿El nombre de archivo permite saber si es diferencial? | Inventario de todos los respaldos del laboratorio. |
| 2. Verificar un conjunto de respaldo | ¿VERIFYONLY prueba que todas las tablas restauradas funcionarán? | Mensaje de conjunto válido si el medio se encuentra legible. |
| 3. Comprobar los dos logs de la cadena | ¿Por qué reiniciar @file antes de buscar LOG2? | Dos comprobaciones de legibilidad, más la del full del paso previo. |
| 4. Cuantificar el escenario de recuperación | ¿RPO y RTO son lo mismo? | Pérdida 2 min, interrupción 25 min; ambos dentro de objetivos. |

## Artefacto completo al terminar

Reconstrucción en el mismo orden de los microbloques. Es una referencia para comparar, no una orden de volver a ejecutar los bloques ya realizados. 

```sql
SELECT b.name, b.type, b.position, b.has_backup_checksums,
    b.backup_finish_date, b.first_lsn, b.last_lsn,
    m.physical_device_name
FROM msdb.dbo.backupset AS b
JOIN msdb.dbo.backupmediafamily AS m
    ON m.media_set_id = b.media_set_id
WHERE b.database_name = N'S14_BackupLab'
ORDER BY b.backup_set_id;

GO

DECLARE @file nvarchar(4000), @pos int;
SELECT TOP (1) @file = m.physical_device_name, @pos = b.position
FROM msdb.dbo.backupset AS b
JOIN msdb.dbo.backupmediafamily AS m
    ON b.media_set_id = m.media_set_id
WHERE b.database_name = N'S14_BackupLab'
  AND b.name = N'S14_EJ04_BASE'
ORDER BY b.backup_set_id DESC;
IF @file IS NULL THROW 51000, 'No se encontro el respaldo.', 1;
RESTORE VERIFYONLY FROM DISK = @file
WITH FILE = @pos, CHECKSUM;

GO

DECLARE @label sysname, @file nvarchar(4000), @pos int;
SET @label = N'S14_EJ04_LOG1';
SELECT TOP (1) @file = m.physical_device_name, @pos = b.position
FROM msdb.dbo.backupset AS b
JOIN msdb.dbo.backupmediafamily AS m
    ON b.media_set_id = m.media_set_id
WHERE b.database_name = N'S14_BackupLab' AND b.name = @label
ORDER BY b.backup_set_id DESC;
IF @file IS NULL THROW 51000, 'Log no encontrado.', 1;
RESTORE VERIFYONLY FROM DISK = @file WITH FILE = @pos, CHECKSUM;
SET @label = N'S14_EJ04_LOG2';
SET @file = NULL;
SET @pos = NULL;
SELECT TOP (1) @file = m.physical_device_name, @pos = b.position
FROM msdb.dbo.backupset AS b
JOIN msdb.dbo.backupmediafamily AS m
    ON b.media_set_id = m.media_set_id
WHERE b.database_name = N'S14_BackupLab' AND b.name = @label
ORDER BY b.backup_set_id DESC;
IF @file IS NULL THROW 51000, 'Log no encontrado.', 1;
RESTORE VERIFYONLY FROM DISK = @file WITH FILE = @pos, CHECKSUM;

GO

DECLARE @fallo datetime2 = '2026-12-03T10:17:00';
DECLARE @ultimoLog datetime2 = '2026-12-03T10:15:00';
DECLARE @servicio datetime2 = '2026-12-03T10:42:00';
SELECT DATEDIFF(MINUTE, @ultimoLog, @fallo) AS PerdidaMinutos,
    DATEDIFF(MINUTE, @fallo, @servicio) AS InterrupcionMinutos,
    5 AS RPO_Objetivo, 30 AS RTO_Objetivo;
```

## Antes de ejecutar o validar

Predice: ¿RPO y RTO son lo mismo? Explica la consecuencia concreta de cambiar el orden, usando los datos y los respaldos de este ejemplo.

## Ejecución y resultado esperado

Ejecuta únicamente los bloques pendientes, en orden, con las condiciones de la sección Preparación. Inventario de medios, tres VERIFYONLY y cálculo 2/25 min.

## Interpretación

Una política razonable para el escenario es full diario, diferencial cada 6 horas y log cada 5 minutos (RPO objetivo 5 min, condicionado a ejecución y disponibilidad); retener 14 días como decisión didáctica, preservar cadenas completas, duplicar en ubicación independiente protegida, monitorizar y ensayar restauración. El RTO de 30 min requiere medir una prueba real, no solo programar backups.

## Variación propuesta

Cambia únicamente los tiempos hipotéticos: fallo 10:23 y servicio 10:58; con último log 10:15, predice pérdida 8 y recuperación 35 min.

## Error o caso límite controlado

Un historial existe pero el archivo fue movido o la cuenta de servicio no puede leerlo. No provoques errores destructivos ni alteres bases ajenas.

**Corrección razonada:** No borres ni muevas archivos para provocar el error. Si ocurre, recupera el medio de una copia autorizada o corrige permisos, repite VERIFYONLY y documenta que falta una prueba real de recuperación.

**Qué debes poder explicar:** Determinar qué copias conservar, cómo comprobarlas y qué objetivos de servicio pueden cubrir. ¿RPO y RTO son lo mismo?

## Evidencia e interpretación del ejercicio

**Interpretación y propuesta de estrategia:**

| Indicador simulado | Resultado | Objetivo | Evaluación |
|---|---:|---:|---|
| Pérdida temporal | 2 min | RPO 5 min | Cumple en el caso |
| Indisponibilidad | 25 min | RTO 30 min | Cumple en el caso |

Para una empresa de pedidos se podría proponer un full ordinario diario a las 23:00, diferenciales cada 6 horas y logs cada 5 minutos, con seguimiento de fallos, copias en otro medio autorizado y retención inicial de 14 días ajustada a necesidades reales. La frecuencia no garantiza por sí sola el RPO; hay que comprobar éxitos, duración, disponibilidad de los medios y cadena. Una restauración de ensayo cronometrada es necesaria para validar el RTO. No confundas este calendario propuesto con los jobs COPY_ONLY de EJ07–EJ09.

**Pregunta de cierre:** ¿Qué evidencia adicional necesitamos para afirmar que el RTO se cumple realmente?

## T06 — Tarea espejo de EJ06

**Enunciado:** Verifica el diferencial DIFF2 de EJ03 y calcula un escenario alternativo donde el fallo es 10:23, último respaldo 10:15 y recuperación 10:58. Decide si cumple ambos objetivos.

**Artefacto:** nueva pestaña SSMS; conserva el ejemplo original. Ejecutar después de los ejemplos, con las restricciones de preparación.

**Razonamiento previo de la tarea:** La empresa plantea otro incidente: último punto recuperable 10:15, fallo 10:23, servicio 10:58. Antes de ejecutar calcula 8 y 35 minutos y compara con los objetivos de 5 y 30; comprueba además el medio DIFF2 por su ruta y posición.

**Pista:** Reutiliza la selección del conjunto por nombre y DATEDIFF.

**Evidencia y criterio:** VERIFYONLY de DIFF2, 8 min y 35 min, ambos fuera de objetivo.

**Error que debes evitar:** Confundir VERIFYONLY con prueba de restauración o invertir inicio y fin de DATEDIFF.

# EJ07 — Automatizar respaldos con un cursor de alcance limitado

## Objetivo técnico: qué vamos a hacer y qué aprenderemos

Recuperaremos los cursores estudiados anteriormente para convertir un respaldo manual en una rutina repetible. La presentación recorre bases de datos de usuario; nosotros delimitaremos el alcance a la base de laboratorio, para no copiar información ajena ni consumir almacenamiento innecesario. Primero inspeccionaremos las bases elegibles; después construiremos un cursor local que lee un nombre, genera una ruta distinta, ejecuta una copia COPY_ONLY y avanza hasta terminar. Finalmente consultaremos el historial para verificar que el recorrido realmente generó una copia sin alterar la base diferencial ordinaria.

**¿Qué problema concreto resolveremos?** Eliminar repetición manual preservando control explícito de las bases autorizadas.

**Modalidad:** Aula acompañada · 15 min orientativos.

## Paso 1 — Previsualizar el conjunto de bases autorizadas

**EJ07.P01 | Propósito de la consulta — lectura en clase**

Automatizar sin delimitar el alcance puede producir copias de bases que no forman parte del laboratorio. Primero vamos a inspeccionar la misma lista que usará el cursor. La demostración autoriza exclusivamente S14_BackupLab, aunque la instancia tenga varias bases disponibles.

**Estado antes:** No se ha ejecutado ninguna automatización.

**Antes de ejecutar, predice:** ¿Por qué no copiar todas las bases de usuario?

**Acción exacta:** En SSMS, abre una nueva consulta para EJ07, escribe este primer lote y selecciona únicamente sus instrucciones antes de pulsar F5.

```sql
SELECT name, state_desc FROM sys.databases
WHERE name IN (N'S14_BackupLab') AND state_desc = N'ONLINE';
```

**Descomposición técnica y orden de escritura:** sys.databases lista bases visibles; IN limita por nombre y ONLINE por estado. Es una consulta de solo lectura. Una fila es el resultado esperado; si no aparece, no ejecutes el cursor.

**Fundamento técnico complementario:** sys.databases reemplaza el catálogo antiguo master.dbo.sysdatabases. IN actúa como lista de autorización explícita. ONLINE evita intentar respaldar una base no disponible. El SELECT debe mostrar solo una fila antes de automatizar.

**Estado después (esperado):** Una fila: S14_BackupLab ONLINE.

**Por qué ejecutamos la consulta siguiente:** Con una única base elegible, podemos construir un recorrido cuyo número de iteraciones y destino son predecibles.

## Paso 2 — Construir y ejecutar el cursor

**EJ07.P02 | Propósito de la consulta — lectura en clase**

El cursor convertirá una fila de la consulta anterior en una operación de backup. Escribiremos primero las variables y la definición, luego la apertura y la primera lectura, después el cuerpo repetitivo y finalmente la limpieza. Todas esas piezas forman una única unidad: ejecutarlas por separado en lotes distintos perdería el alcance de las variables o dejaría el cursor incompleto.

**Estado antes:** Se confirmó una base elegible; se abre un nuevo bloque completo.

**Antes de ejecutar, predice:** ¿Qué ocurriría sin el FETCH dentro de WHILE?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ07.P01 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE master;
DECLARE @name sysname, @file nvarchar(4000);
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta no disponible.', 1;
DECLARE lab_cursor CURSOR LOCAL FAST_FORWARD FOR
SELECT name FROM sys.databases
WHERE name IN (N'S14_BackupLab') AND state_desc = N'ONLINE';
OPEN lab_cursor;
FETCH NEXT FROM lab_cursor INTO @name;
WHILE @@FETCH_STATUS = 0
BEGIN
    SET @file = CONCAT(@dir,
        CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
        N'S14_EJ07_CURSOR_', @name, N'_',
        CONVERT(nvarchar(36), NEWID()), N'.bak');
    BACKUP DATABASE @name TO DISK = @file
    WITH COPY_ONLY, CHECKSUM, NAME = N'S14_EJ07_CURSOR';
    SELECT @name AS BaseRespaldada, @file AS Archivo;
    FETCH NEXT FROM lab_cursor INTO @name;
END;
CLOSE lab_cursor;
DEALLOCATE lab_cursor;
```

**Descomposición técnica y orden de escritura:** Microconstrucción, sin F5 hasta cerrar el bloque: (1) DECLARE @name, @file y @dir prepara almacenamiento y destino; (2) DECLARE lab_cursor ... FOR conserva exactamente el filtro de Paso 1; (3) OPEN/FETCH carga el primer nombre; (4) WHILE @@FETCH_STATUS=0 entra solo si hubo lectura válida; (5) SET @file construye destino único y BACKUP DATABASE @name con COPY_ONLY genera una copia independiente; (6) SELECT evidencia la ruta y el segundo FETCH permite salir cuando no queden filas; (7) CLOSE/DEALLOCATE cierran y liberan. En este caso una fila implica una iteración.

**Fundamento técnico complementario:** DECLARE @name almacena el nombre leído y @file la ruta. LOCAL limita el cursor al lote; FAST_FORWARD permite lectura hacia adelante. FOR define el mismo filtro que previsualizamos. OPEN activa el conjunto; FETCH NEXT carga la primera fila; @@FETCH_STATUS = 0 indica lectura exitosa. Dentro de WHILE, SET construye una ruta única con el nombre y GUID; BACKUP DATABASE @name usa la variable como base, COPY_ONLY evita redefinir el full diferencial. SELECT evidencia el destino. El segundo FETCH es imprescindible: cambia el estado de control y evita repetir la misma fila indefinidamente. Al salir, CLOSE cierra y DEALLOCATE libera la referencia. Escribe el bloque entero antes de ejecutarlo; no ejecutes OPEN aislado.

**Estado después (esperado):** Una iteración, archivo COPY_ONLY, cursor cerrado y liberado.

**Por qué ejecutamos la consulta siguiente:** El cursor terminó; una ruta impresa no demuestra por sí sola la opción COPY_ONLY. Consultaremos msdb para confirmar esa propiedad.

## Paso 3 — Comprobar la copia generada

**EJ07.P03 | Propósito de la consulta — lectura en clase**

El objetivo del cursor no era redefinir la estrategia convencional, sino obtener una copia adicional. Revisaremos is_copy_only para confirmar que el código respetó esa intención. También identificaremos el tipo D y la ruta registrada.

**Estado antes:** El cursor terminó sin errores.

**Antes de ejecutar, predice:** ¿Cambió la base diferencial?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ07.P02 separado por GO; selecciona solo este lote y pulsa F5.

```sql
SELECT TOP (1) b.name, b.type, b.is_copy_only,
    b.backup_start_date, b.backup_finish_date,
    b.first_lsn, b.last_lsn, b.database_backup_lsn,
    m.physical_device_name
FROM msdb.dbo.backupset AS b
JOIN msdb.dbo.backupmediafamily AS m
    ON b.media_set_id = m.media_set_id
WHERE b.database_name = N'S14_BackupLab' AND b.name = N'S14_EJ07_CURSOR'
ORDER BY b.backup_set_id DESC;
```

**Descomposición técnica y orden de escritura:** TOP (1) selecciona el conjunto más reciente con NAME S14_EJ07_CURSOR. El JOIN vincula destino y metadatos; D confirma full e is_copy_only=1 confirma copia independiente. No deduzcas una cobertura de otras bases: el filtro solo permitía S14_BackupLab.

**Fundamento técnico complementario:** type D e is_copy_only = 1 acreditan la copia. El historial no prueba que el cursor recorrió una lista más grande; en esta práctica solo se autoriza una base.

**Estado después (esperado):** D, 1, ruta única.

**Por qué ejecutamos la consulta siguiente:** Con la automatización T-SQL comprendida, podemos contrastarla con PowerShell o Agent sin cambiar el conjunto de datos ni la política de respaldo convencional.

## Auditoría del artefacto

| Bloque | Qué aporta | Efecto esperado |
|---|---|---|
| 1. Previsualizar el conjunto de bases autorizadas | ¿Por qué no copiar todas las bases de usuario? | Una fila: S14_BackupLab ONLINE. |
| 2. Construir y ejecutar el cursor | ¿Qué ocurriría sin el FETCH dentro de WHILE? | Una iteración, archivo COPY_ONLY, cursor cerrado y liberado. |
| 3. Comprobar la copia generada | ¿Cambió la base diferencial? | D, 1, ruta única. |

## Artefacto completo al terminar

Reconstrucción en el mismo orden de los microbloques. Es una referencia para comparar, no una orden de volver a ejecutar los bloques ya realizados. 

```sql
SELECT name, state_desc FROM sys.databases
WHERE name IN (N'S14_BackupLab') AND state_desc = N'ONLINE';

GO

USE master;
DECLARE @name sysname, @file nvarchar(4000);
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY('InstanceDefaultBackupPath'));
IF @dir IS NULL THROW 51000, 'Ruta no disponible.', 1;
DECLARE lab_cursor CURSOR LOCAL FAST_FORWARD FOR
SELECT name FROM sys.databases
WHERE name IN (N'S14_BackupLab') AND state_desc = N'ONLINE';
OPEN lab_cursor;
FETCH NEXT FROM lab_cursor INTO @name;
WHILE @@FETCH_STATUS = 0
BEGIN
    SET @file = CONCAT(@dir,
        CASE WHEN RIGHT(@dir,1) = N'\' THEN N'' ELSE N'\' END,
        N'S14_EJ07_CURSOR_', @name, N'_',
        CONVERT(nvarchar(36), NEWID()), N'.bak');
    BACKUP DATABASE @name TO DISK = @file
    WITH COPY_ONLY, CHECKSUM, NAME = N'S14_EJ07_CURSOR';
    SELECT @name AS BaseRespaldada, @file AS Archivo;
    FETCH NEXT FROM lab_cursor INTO @name;
END;
CLOSE lab_cursor;
DEALLOCATE lab_cursor;

GO

SELECT TOP (1) b.name, b.type, b.is_copy_only,
    b.backup_start_date, b.backup_finish_date,
    b.first_lsn, b.last_lsn, b.database_backup_lsn,
    m.physical_device_name
FROM msdb.dbo.backupset AS b
JOIN msdb.dbo.backupmediafamily AS m
    ON b.media_set_id = m.media_set_id
WHERE b.database_name = N'S14_BackupLab' AND b.name = N'S14_EJ07_CURSOR'
ORDER BY b.backup_set_id DESC;
```

## Antes de ejecutar o validar

Predice: ¿Cambió la base diferencial? Explica la consecuencia concreta de cambiar el orden, usando los datos y los respaldos de este ejemplo.

## Ejecución y resultado esperado

Ejecuta únicamente los bloques pendientes, en orden, con las condiciones de la sección Preparación. Una copia adicional D/COPY_ONLY de S14_BackupLab.

## Interpretación

Traza: FETCH inicial devuelve 0 y @name = S14_BackupLab; iteración 1 genera archivo; segundo FETCH devuelve -1 al agotarse las filas; WHILE termina; CLOSE y DEALLOCATE. Si no hubiera filas, el primer FETCH no sería 0 y no se generaría un archivo.

## Variación propuesta

Ejecuta solo el SELECT inicial con una lista vacía simulada (`WHERE name = N'S14_NoExiste'`); predice cero iteraciones. No ejecutes un backup sobre bases no autorizadas.

## Error o caso límite controlado

Un cursor sin avance o con filtro demasiado amplio. No provoques errores destructivos ni alteres bases ajenas.

**Corrección razonada:** Conserva el FETCH interno y la lista de autorización; si la ejecución se interrumpe, cierra la pestaña de práctica antes de reintentar y revisa qué archivos se generaron.

**Qué debes poder explicar:** Eliminar repetición manual preservando control explícito de las bases autorizadas. ¿Cambió la base diferencial?

## Evidencia e interpretación del ejercicio

**Traza esperada del cursor:** primera lectura: @name=S14_BackupLab, @@FETCH_STATUS=0; dentro del WHILE: una copia y un SELECT; segunda lectura: no quedan filas (normalmente -1); se sale y se libera. La salida esperada es una fila de BaseRespaldada/Archivo y un registro D con is_copy_only=1. Si falta el segundo FETCH, el cursor puede seguir procesando la misma fila; no pruebes ese error ejecutando un bucle sin avance.

**Pregunta de cierre:** ¿Por qué COPY_ONLY preserva la base diferencial del full ordinario?

## T07 — Tarea espejo de EJ07

**Enunciado:** Adapta el cursor para producir un manifiesto de rutas previstas sin generar backups (modo simulación).

**Artefacto:** nueva pestaña SSMS; conserva el ejemplo original. Ejecutar después de los ejemplos, con las restricciones de preparación.

**Razonamiento previo de la tarea:** El administrador quiere auditar qué bases y rutas procesaría el cursor antes de permitir copias. Conserva el recorrido y sustituye la acción de respaldo por una salida de simulación. Comprueba que no se crea un conjunto nuevo.

**Pista:** Conserva OPEN, FETCH, WHILE, avance y limpieza. Sustituye BACKUP por SELECT de la ruta.

**Evidencia y criterio:** Una fila BasePrevista/ArchivoPrevisto, sin backup nuevo.

**Error que debes evitar:** Dejar BACKUP activo en una simulación.

# EJ08 — Ejecutar un backup alternativo desde PowerShell

## Objetivo técnico: qué vamos a hacer y qué aprenderemos

SQL Server también puede administrarse desde PowerShell. Verificaremos primero el módulo SqlServer, que aporta el cmdlet Backup-SqlDatabase. Después solicitaremos al operador la instancia y la carpeta ya comprobadas, construiremos un nombre único y pediremos una copia COPY_ONLY con checksum. Finalmente leeremos los metadatos del archivo generado. Esta demostración permite entender cómo convertir un comando en una rutina programable, sin automatizar aún su ejecución ni borrar archivos originales. Solo se ejecutará en el equipo Windows donde corre la instancia de laboratorio y con autenticación integrada autorizada.

**¿Qué problema concreto resolveremos?** Comprender la separación entre cliente de automatización, motor de SQL y sistema de archivos.

**Modalidad:** Autónomo / demostración opcional · 12 min orientativos.

## Paso 1 — Verificar el módulo y el cmdlet

**EJ08.P01 | Propósito de la consulta — lectura en clase**

PowerShell es una interfaz alternativa para solicitar al mismo motor una copia. Antes de ejecutar un cmdlet, comprobamos que el módulo que lo define está disponible. Esto evita confundir un problema de instalación con un error del motor SQL.

**Estado antes:** Abre PowerShell en el equipo del servidor de laboratorio, no una pestaña SQL.

**Antes de ejecutar, predice:** ¿Este módulo sustituye SQL Server?

**Acción exacta:** En PowerShell local, escribe y ejecuta este bloque en la misma sesión de los demás pasos de EJ08. No lo pegues en SSMS.

```powershell
$ErrorActionPreference = 'Stop'
Get-Module -ListAvailable -Name SqlServer
# Si no aparece el módulo y el docente autoriza instalarlo:
# Install-Module SqlServer -Scope CurrentUser
Import-Module SqlServer
Get-Command Backup-SqlDatabase
```

**Descomposición técnica y orden de escritura:** Get-Module -ListAvailable busca módulos instalados; Import-Module carga SqlServer; Get-Command comprueba que Backup-SqlDatabase existe. El comando de instalación está comentado y no debe ejecutarse sin autorización. $ErrorActionPreference=Stop ayuda a detener la rutina ante errores.

**Fundamento técnico complementario:** ErrorActionPreference Stop hace que muchos errores no terminantes detengan el script. Get-Module -ListAvailable busca módulos instalados; Install-Module, comentado, solo se usa si está autorizado y falta el módulo. Import-Module carga SqlServer y Get-Command confirma la presencia del cmdlet. Usa Windows PowerShell 5.1 o PowerShell compatible con la versión instalada del módulo.

**Estado después (esperado):** Backup-SqlDatabase disponible.

**Por qué ejecutamos la consulta siguiente:** Con el cmdlet disponible, necesitamos proporcionarle la instancia y una carpeta validada; estos valores dependen del entorno de EJ01.

## Paso 2 — Construir destino y ejecutar backup

**EJ08.P02 | Propósito de la consulta — lectura en clase**

Vamos a construir un archivo de respaldo desde una herramienta externa manteniendo la misma base y la opción COPY_ONLY. Primero solicitamos datos del entorno; después comprobamos la carpeta y construimos un nombre único; por último el cmdlet solicita el backup y observamos el archivo.

**Estado antes:** Módulo cargado; instancia local, permisos y ruta conocidos.

**Antes de ejecutar, predice:** ¿Por qué usar CopyOnly?

**Acción exacta:** En PowerShell local, escribe y ejecuta este bloque en la misma sesión de los demás pasos de EJ08. No lo pegues en SSMS.

```powershell
$ErrorActionPreference = 'Stop'
$ServerInstance = Read-Host 'Instancia SQL local (ej. localhost)'
$BackupDir = Read-Host 'RutaBackup confirmada en EJ01'
$Database = 'S14_BackupLab'
if (-not (Test-Path -LiteralPath $BackupDir -PathType Container)) {
    throw 'La carpeta local no existe o no es accesible.'
}
$Id = [guid]::NewGuid().ToString()
$BackupFile = Join-Path $BackupDir "S14_EJ08_PS_$Id.bak"
Backup-SqlDatabase -ServerInstance $ServerInstance `
    -Database $Database -BackupFile $BackupFile `
    -CopyOnly -Checksum -ErrorAction Stop
Get-Item -LiteralPath $BackupFile | Select-Object FullName, Length
```

**Descomposición técnica y orden de escritura:** Microconstrucción en la misma sesión: Read-Host obtiene instancia y carpeta; $Database fija el alcance; Test-Path valida la carpeta local; [guid] crea identificador; Join-Path une ruta y nombre; Backup-SqlDatabase recibe parámetros explícitos y usa autenticación integrada; Get-Item solo se ejecuta tras éxito, mostrando FullName/Length. La barra inversa de SQL no es la continuación de PowerShell: aquí el acento grave final une líneas.

**Fundamento técnico complementario:** Read-Host solicita valores del entorno sin almacenar credenciales. Test-Path comprueba carpeta desde PowerShell; por eso exigimos servidor local. El GUID evita reutilizar nombres. Join-Path construye la ruta de forma correcta. El acento grave al final de línea continúa el mismo comando; no añadas espacios detrás. Backup-SqlDatabase usa autenticación integrada, -CopyOnly y -Checksum corresponden a opciones T-SQL; -ErrorAction Stop evita anunciar éxito si falla. Get-Item y Select-Object muestran nombre y bytes. El permiso local del usuario no sustituye el permiso de la cuenta de servicio.

**Estado después (esperado):** Archivo .bak nuevo, FullName y Length mayores que cero.

**Por qué ejecutamos la consulta siguiente:** El tamaño mayor que cero demuestra presencia del medio, no recuperabilidad. EJ09 mostrará cómo registrar y supervisar una tarea dentro de SQL Server Agent.

## Auditoría del artefacto

| Bloque | Qué aporta | Efecto esperado |
|---|---|---|
| 1. Verificar el módulo y el cmdlet | ¿Este módulo sustituye SQL Server? | Backup-SqlDatabase disponible. |
| 2. Construir destino y ejecutar backup | ¿Por qué usar CopyOnly? | Archivo .bak nuevo, FullName y Length mayores que cero. |

## Artefacto completo al terminar

Reconstrucción en el mismo orden de los microbloques. Es una referencia para comparar, no una orden de volver a ejecutar los bloques ya realizados. 

```powershell
$ErrorActionPreference = 'Stop'
Get-Module -ListAvailable -Name SqlServer
# Si no aparece el módulo y el docente autoriza instalarlo:
# Install-Module SqlServer -Scope CurrentUser
Import-Module SqlServer
Get-Command Backup-SqlDatabase

$ErrorActionPreference = 'Stop'
$ServerInstance = Read-Host 'Instancia SQL local (ej. localhost)'
$BackupDir = Read-Host 'RutaBackup confirmada en EJ01'
$Database = 'S14_BackupLab'
if (-not (Test-Path -LiteralPath $BackupDir -PathType Container)) {
    throw 'La carpeta local no existe o no es accesible.'
}
$Id = [guid]::NewGuid().ToString()
$BackupFile = Join-Path $BackupDir "S14_EJ08_PS_$Id.bak"
Backup-SqlDatabase -ServerInstance $ServerInstance `
    -Database $Database -BackupFile $BackupFile `
    -CopyOnly -Checksum -ErrorAction Stop
Get-Item -LiteralPath $BackupFile | Select-Object FullName, Length
```

## Antes de ejecutar o validar

Predice: ¿Por qué usar CopyOnly? Explica la consecuencia concreta de cambiar el orden, usando los datos y los respaldos de este ejemplo.

## Ejecución y resultado esperado

Ejecuta únicamente los bloques pendientes, en orden, con las condiciones de la sección Preparación. Archivo S14_EJ08_PS_<GUID>.bak y tamaño mayor que 0.

## Interpretación

El motor realiza el respaldo; PowerShell controla la operación. El archivo no se elimina ni se comprime automáticamente. Una tarea programada de Windows podría invocar este script con parámetros no interactivos y una identidad autorizada, pero aquí no se configura una tarea desatendida.

## Variación propuesta

Cambia el prefijo de archivo para identificar otra ejecución, manteniendo COPY_ONLY.

## Error o caso límite controlado

El módulo no está instalado, la ruta no existe o la autenticación falla. No provoques errores destructivos ni alteres bases ajenas.

**Corrección razonada:** Solicita instalación o permisos al docente; verifica Get-Command y la instancia. Si no hay PowerShell compatible, trabaja con EJ02 y revisa este ejemplo sin ejecutarlo.

**Qué debes poder explicar:** Comprender la separación entre cliente de automatización, motor de SQL y sistema de archivos. ¿Por qué usar CopyOnly?

## Evidencia e interpretación del ejercicio

**Evidencia esperada:** Get-Command muestra Backup-SqlDatabase; el segundo bloque devuelve FullName y Length mayor que cero. No se necesita copiar el MDF/LDF ni instalar un compresor. Un error de Test-Path se resuelve comprobando la carpeta local; uno de acceso al medio requiere revisar permisos de la cuenta del servicio SQL, no conceder permisos indiscriminados. El script usa servidor local para que la comprobación de archivo corresponda a la misma máquina.

**Pregunta de cierre:** ¿Qué herramienta solicita el respaldo y cuál lo escribe realmente?

## T08 — Tarea espejo de EJ08

**Enunciado:** Modifica el script para simular el comando mostrando T-SQL generado, sin crear el respaldo.

**Artefacto:** nueva pestaña PowerShell; conserva el ejemplo original. Ejecutar después de los ejemplos, con las restricciones de preparación.

**Razonamiento previo de la tarea:** El operador necesita conocer el T-SQL que solicitaría el cmdlet sin ejecutar el backup. Usa el modo Script y no consultes el tamaño de un archivo que no se ha creado.

**Pista:** Agrega -Script al cmdlet y no ejecutes Get-Item sobre un archivo no creado.

**Evidencia y criterio:** Texto T-SQL de backup; sin archivo nuevo.

**Error que debes evitar:** Confundir -Script con ejecución real.

# EJ09 — Configurar un job de SQL Server Agent y evaluar su ejecución

## Objetivo técnico: qué vamos a hacer y qué aprenderemos

El último ejemplo transforma una copia aislada en una tarea administrable por el motor de programación. Crearemos un job con un paso T-SQL que realiza un full COPY_ONLY y definiremos una frecuencia diaria de referencia. Para que el laboratorio no produzca copias indefinidamente, el job y su horario quedarán deshabilitados; solo se iniciará una ejecución manual si SQL Server Agent está disponible y el docente lo autoriza. Consultaremos su definición e historial para diferenciar una tarea configurada, una tarea iniciada y una tarea realmente finalizada con éxito. También relacionaremos esta alternativa con Maintenance Plans y Task Scheduler.

**¿Qué problema concreto resolveremos?** Diseñar una automatización verificable sin activar tareas periódicas no supervisadas.

**Modalidad:** Autónomo / demostración opcional · 13 min orientativos.

## Paso 1 — Comprobar disponibilidad y alcance

**EJ09.P01 | Propósito de la consulta — lectura en clase**

No todas las ediciones de SQL Server incluyen el servicio Agent. Antes de intentar crear un job, averiguaremos si la edición y el servicio permiten la demostración. SQL Server Express puede completar los respaldos manuales, pero no este método de planificación.

**Estado antes:** Conectado a la instancia de laboratorio en SSMS.

**Antes de ejecutar, predice:** ¿Qué hacemos si usamos Express?

**Acción exacta:** En SSMS, abre una nueva consulta para EJ09, escribe este primer lote y selecciona únicamente sus instrucciones antes de pulsar F5.

```sql
SELECT SERVERPROPERTY('Edition') AS Edicion;
SELECT servicename, status_desc FROM sys.dm_server_services
WHERE servicename LIKE N'SQL Server Agent%';
```

**Descomposición técnica y orden de escritura:** SERVERPROPERTY(Edition) devuelve la edición; sys.dm_server_services informa servicios y estado. El filtro LIKE busca Agent. La consulta puede requerir permisos adicionales. No cambies el estado de servicios: si no hay Agent disponible, documenta la limitación.

**Fundamento técnico complementario:** Edition permite detectar Express, que no incluye Agent. sys.dm_server_services consulta estado del servicio; puede requerir permisos de servidor (según versión). Si no hay servicio, no se ejecutan los siguientes pasos: el docente puede demostrarlos en Developer. No habilites servicios en equipos compartidos sin autorización.

**Estado después (esperado):** Edición compatible y Agent Running para realizar la demo.

**Por qué ejecutamos la consulta siguiente:** Si Agent está instalado, en ejecución y autorizado, podremos definir un trabajo de laboratorio con horario deshabilitado.

## Paso 2 — Crear el job, paso y horario deshabilitados

**EJ09.P02 | Propósito de la consulta — lectura en clase**

Un job reúne una definición, un paso ejecutable, un horario y un servidor de destino. Vamos a construir esas cuatro piezas como un único lote. Queremos aprender a configurarlo sin que la máquina comience a generar copias automáticamente fuera de clase.

**Estado antes:** Agent disponible; nombre de job aún no existe. El docente tiene permisos de administración en msdb.

**Antes de ejecutar, predice:** ¿Se ejecutará automáticamente esta noche?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ09.P01 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE msdb;
IF EXISTS (SELECT 1 FROM dbo.sysjobs WHERE name = N'S14_BackupLab_Demo')
    THROW 51000, 'Job ya existe; no se modificara.', 1;
DECLARE @job uniqueidentifier;
EXEC dbo.sp_add_job @job_name = N'S14_BackupLab_Demo',
    @enabled = 0, @description = N'Laboratorio: respaldo manual',
    @job_id = @job OUTPUT;
EXEC dbo.sp_add_jobstep @job_id = @job, @step_name = N'Backup copy-only',
    @subsystem = N'TSQL', @database_name = N'master',
    @command = N'USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY(''InstanceDefaultBackupPath''));
IF @dir IS NULL THROW 51000, ''Ruta de backup no disponible.'', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N''\'' THEN N'''' ELSE N''\'' END,
    N''S14_EJ09_AGENT_'', CONVERT(nvarchar(36), NEWID()), N''.bak'');
BACKUP DATABASE [S14_BackupLab]
TO DISK = @file
WITH COPY_ONLY, CHECKSUM, NAME = N''S14_EJ09_AGENT'', STATS = 10;
SELECT @file AS ArchivoGenerado;',
    @on_success_action = 1, @on_fail_action = 2;
EXEC dbo.sp_add_jobschedule @job_id = @job,
    @name = N'S14_Diario_2300', @enabled = 0,
    @freq_type = 4, @freq_interval = 1, @active_start_time = 230000;
EXEC dbo.sp_add_jobserver @job_id = @job;
```

**Descomposición técnica y orden de escritura:** Microconstrucción, sin ejecutar fragmentos sueltos: (1) USE msdb e IF EXISTS protegen un job previo; (2) sp_add_job devuelve @job y deja enabled=0; (3) sp_add_jobstep almacena el T-SQL de copia COPY_ONLY, con comillas duplicadas dentro de @command y acciones de éxito/fallo; (4) sp_add_jobschedule define diario a las 23:00 con enabled=0; (5) sp_add_jobserver vincula al servidor local. El texto de @command se ejecutará cuando Agent inicie el paso, no durante la definición.

**Fundamento técnico complementario:** msdb almacena jobs. IF EXISTS evita modificar uno previo. sp_add_job crea la definición; @job OUTPUT recupera su identificador. @enabled = 0 impide que se programe automáticamente. sp_add_jobstep define subsistema TSQL y contexto master. @command almacena el bloque de EJ02 adaptado a COPY_ONLY y etiqueta S14_EJ09_AGENT; las comillas simples duplicadas representan comillas dentro de una cadena, no dos comillas ejecutadas. @on_success_action = 1 termina con éxito y @on_fail_action = 2 termina con error. sp_add_jobschedule agrega una frecuencia diaria (@freq_type = 4, intervalo 1, 230000 = 23:00:00), deshabilitada deliberadamente. sp_add_jobserver asocia el job a la instancia local.

**Estado después (esperado):** Job y horario registrados, ambos deshabilitados.

**Por qué ejecutamos la consulta siguiente:** Antes de iniciar manualmente el job comprobaremos ambas banderas y el horario. Crear una definición no equivale a ejecutar una copia.

## Paso 3 — Auditar la configuración

**EJ09.P03 | Propósito de la consulta — lectura en clase**

La interfaz gráfica puede mostrar que el job existe, pero necesitamos evidencia de que quedó deshabilitado y que su calendario es el previsto. Consultaremos las tablas de msdb que relacionan el trabajo con el horario.

**Estado antes:** El job se creó y no se programó una ejecución automática.

**Antes de ejecutar, predice:** ¿Configurar equivale a ejecutar?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ09.P02 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE msdb;
SELECT j.name AS Job, j.enabled AS JobHabilitado,
    s.name AS Horario, s.enabled AS HorarioHabilitado,
    s.freq_type, s.freq_interval, s.active_start_time
FROM dbo.sysjobs AS j
JOIN dbo.sysjobschedules AS js ON j.job_id = js.job_id
JOIN dbo.sysschedules AS s ON js.schedule_id = s.schedule_id
WHERE j.name = N'S14_BackupLab_Demo';
```

**Descomposición técnica y orden de escritura:** sysjobs contiene j.enabled; sysjobschedules enlaza job_id con schedule_id; sysschedules aporta s.enabled, freq_type, freq_interval y active_start_time. 4 representa diario; 1 cada día; 230000 corresponde a 23:00:00. Ambos enabled deben ser 0.

**Fundamento técnico complementario:** sysjobs guarda definición, sysjobschedules enlaza jobs y horarios, sysschedules describe periodicidad. Las dos banderas deben ser 0. Esta consulta evidencia la configuración antes de iniciar cualquier tarea.

**Estado después (esperado):** JobHabilitado 0, HorarioHabilitado 0, frecuencia diaria y hora 230000.

**Por qué ejecutamos la consulta siguiente:** Solo si la configuración es correcta, el docente autoriza una ejecución manual. No hace falta habilitar el horario automático.

## Paso 4 — Iniciar manualmente una vez

**EJ09.P04 | Propósito de la consulta — lectura en clase**

Ahora distinguiremos pedir una ejecución de completar una ejecución. sp_start_job envía al servicio la solicitud de iniciar el trabajo; la respuesta inmediata no acredita que la copia terminó. Por eso no ejecutaremos la consulta de historial como si el resultado fuera instantáneo.

**Estado antes:** Agent Running, auditoría correcta y docente autoriza el inicio manual.

**Antes de ejecutar, predice:** ¿Qué significa la respuesta de sp_start_job?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ09.P03 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE msdb;
EXEC dbo.sp_start_job @job_name = N'S14_BackupLab_Demo';
```

**Descomposición técnica y orden de escritura:** USE msdb selecciona el catálogo de Agent; EXEC dbo.sp_start_job indica el nombre del job. Después abre SQL Server Agent > Jobs > View History o Job Activity Monitor para comprobar que terminó. No repitas el inicio mientras esté en curso.

**Fundamento técnico complementario:** sp_start_job solicita el inicio asíncrono al servicio SQL Server Agent. Un job deshabilitado puede iniciarse manualmente por una identidad autorizada. El mensaje de inicio no indica que el backup ya terminó. En SSMS abre SQL Server Agent > Jobs > S14_BackupLab_Demo > View History para observar el resultado después de finalizar.

**Estado después (esperado):** Solicitud de inicio aceptada; luego se comprueba ejecución.

**Por qué ejecutamos la consulta siguiente:** Con la ejecución finalizada, necesitamos comprobar tanto el estado del job como el registro de backup correspondiente.

## Paso 5 — Verificar el resultado

**EJ09.P05 | Propósito de la consulta — lectura en clase**

El job puede fallar aunque esté bien configurado. Consultaremos dos fuentes: el resultado global que registró Agent y el conjunto que registró el motor. Solo ambas evidencias, asociadas a la ejecución actual, permiten afirmar que la demostración terminó correctamente.

**Estado antes:** El job ya terminó según Job Activity Monitor o View History.

**Antes de ejecutar, predice:** ¿Por qué consultar dos historiales?

**Acción exacta:** En SSMS, agrega este lote a continuación de EJ09.P04 separado por GO; selecciona solo este lote y pulsa F5.

```sql
USE msdb;
SELECT TOP (1) j.name, h.run_status, h.run_date, h.run_time, h.message
FROM dbo.sysjobhistory AS h
JOIN dbo.sysjobs AS j ON h.job_id = j.job_id
WHERE j.name = N'S14_BackupLab_Demo' AND h.step_id = 0
ORDER BY h.instance_id DESC;
SELECT TOP (1) name, type, is_copy_only, backup_finish_date
FROM dbo.backupset
WHERE database_name = N'S14_BackupLab' AND name = N'S14_EJ09_AGENT'
ORDER BY backup_set_id DESC;
```

**Descomposición técnica y orden de escritura:** sysjobhistory con step_id=0 muestra el resumen; run_status=1 es éxito y 0 fallo. El segundo SELECT busca el backup S14_EJ09_AGENT y verifica D/is_copy_only=1. Contrasta run_date/run_time y backup_finish_date con la ejecución actual; una copia anterior no acredita el último intento.

**Fundamento técnico complementario:** step_id = 0 representa el resultado global del job; run_status = 1 éxito, 0 fallo. TOP y ORDER BY seleccionan el resultado más reciente. El segundo SELECT conecta el historial del programador con el historial real del motor. Si el job falla no hay que asumir que un archivo antiguo prueba éxito: compara fecha/hora con la ejecución actual.

**Estado después (esperado):** run_status 1 y D/COPY_ONLY de la ejecución actual, si se ejecutó correctamente.

**Por qué ejecutamos la consulta siguiente:** Cierra el laboratorio sin habilitar trabajos automáticos. La siguiente sesión podrá usar las copias para una restauración de prueba en otra base.

## Auditoría del artefacto

| Bloque | Qué aporta | Efecto esperado |
|---|---|---|
| 1. Comprobar disponibilidad y alcance | ¿Qué hacemos si usamos Express? | Edición compatible y Agent Running para realizar la demo. |
| 2. Crear el job, paso y horario deshabilitados | ¿Se ejecutará automáticamente esta noche? | Job y horario registrados, ambos deshabilitados. |
| 3. Auditar la configuración | ¿Configurar equivale a ejecutar? | JobHabilitado 0, HorarioHabilitado 0, frecuencia diaria y hora 230000. |
| 4. Iniciar manualmente una vez | ¿Qué significa la respuesta de sp_start_job? | Solicitud de inicio aceptada; luego se comprueba ejecución. |
| 5. Verificar el resultado | ¿Por qué consultar dos historiales? | run_status 1 y D/COPY_ONLY de la ejecución actual, si se ejecutó correctamente. |

## Artefacto completo al terminar

Reconstrucción en el mismo orden de los microbloques. Es una referencia para comparar, no una orden de volver a ejecutar los bloques ya realizados. 

```sql
SELECT SERVERPROPERTY('Edition') AS Edicion;
SELECT servicename, status_desc FROM sys.dm_server_services
WHERE servicename LIKE N'SQL Server Agent%';

GO

USE msdb;
IF EXISTS (SELECT 1 FROM dbo.sysjobs WHERE name = N'S14_BackupLab_Demo')
    THROW 51000, 'Job ya existe; no se modificara.', 1;
DECLARE @job uniqueidentifier;
EXEC dbo.sp_add_job @job_name = N'S14_BackupLab_Demo',
    @enabled = 0, @description = N'Laboratorio: respaldo manual',
    @job_id = @job OUTPUT;
EXEC dbo.sp_add_jobstep @job_id = @job, @step_name = N'Backup copy-only',
    @subsystem = N'TSQL', @database_name = N'master',
    @command = N'USE master;
DECLARE @dir nvarchar(4000) = CONVERT(nvarchar(4000),
    SERVERPROPERTY(''InstanceDefaultBackupPath''));
IF @dir IS NULL THROW 51000, ''Ruta de backup no disponible.'', 1;
DECLARE @file nvarchar(4000) = CONCAT(@dir,
    CASE WHEN RIGHT(@dir,1) = N''\'' THEN N'''' ELSE N''\'' END,
    N''S14_EJ09_AGENT_'', CONVERT(nvarchar(36), NEWID()), N''.bak'');
BACKUP DATABASE [S14_BackupLab]
TO DISK = @file
WITH COPY_ONLY, CHECKSUM, NAME = N''S14_EJ09_AGENT'', STATS = 10;
SELECT @file AS ArchivoGenerado;',
    @on_success_action = 1, @on_fail_action = 2;
EXEC dbo.sp_add_jobschedule @job_id = @job,
    @name = N'S14_Diario_2300', @enabled = 0,
    @freq_type = 4, @freq_interval = 1, @active_start_time = 230000;
EXEC dbo.sp_add_jobserver @job_id = @job;

GO

USE msdb;
SELECT j.name AS Job, j.enabled AS JobHabilitado,
    s.name AS Horario, s.enabled AS HorarioHabilitado,
    s.freq_type, s.freq_interval, s.active_start_time
FROM dbo.sysjobs AS j
JOIN dbo.sysjobschedules AS js ON j.job_id = js.job_id
JOIN dbo.sysschedules AS s ON js.schedule_id = s.schedule_id
WHERE j.name = N'S14_BackupLab_Demo';

GO

USE msdb;
EXEC dbo.sp_start_job @job_name = N'S14_BackupLab_Demo';

GO

USE msdb;
SELECT TOP (1) j.name, h.run_status, h.run_date, h.run_time, h.message
FROM dbo.sysjobhistory AS h
JOIN dbo.sysjobs AS j ON h.job_id = j.job_id
WHERE j.name = N'S14_BackupLab_Demo' AND h.step_id = 0
ORDER BY h.instance_id DESC;
SELECT TOP (1) name, type, is_copy_only, backup_finish_date
FROM dbo.backupset
WHERE database_name = N'S14_BackupLab' AND name = N'S14_EJ09_AGENT'
ORDER BY backup_set_id DESC;
```

## Antes de ejecutar o validar

Predice: ¿Por qué consultar dos historiales? Explica la consecuencia concreta de cambiar el orden, usando los datos y los respaldos de este ejemplo.

## Ejecución y resultado esperado

Ejecuta únicamente los bloques pendientes, en orden, con las condiciones de la sección Preparación. Job y horario deshabilitados; si Agent disponible y se inicia manualmente, historial exitoso y D/COPY_ONLY.

## Interpretación

Un job permite gestionar ejecución y supervisión, pero este full copy-only no sustituye el calendario de full ordinarios, diferenciales y logs de EJ06. Maintenance Plans permiten definir tareas gráficamente y suelen depender de Agent; Task Scheduler ejecuta comandos del sistema con una identidad autorizada. No se activan horarios ni se eliminan archivos.

## Variación propuesta

Calcula cómo se expresaría 01:30 como active_start_time (13000); no cambies el horario real.

## Error o caso límite controlado

Agent no existe en Express, está detenido o el job no tiene permisos de backup. No provoques errores destructivos ni alteres bases ajenas.

**Corrección razonada:** No actives servicios ni cambies propietarios sin autorización. Si el job falla, revisa el mensaje y ruta de servicio; mantén horario deshabilitado. El ejemplo queda como demostración estructural si Agent no está disponible.

**Qué debes poder explicar:** Diseñar una automatización verificable sin activar tareas periódicas no supervisadas. ¿Por qué consultar dos historiales?

## Evidencia e interpretación del ejercicio

**Lectura esperada de configuración:** JobHabilitado=0, HorarioHabilitado=0, freq_type=4, freq_interval=1 y active_start_time=230000. Si se autorizó inicio manual y termina con éxito: run_status=1 y conjunto D/COPY_ONLY de la ejecución actual. Si Agent no está instalado, este ejemplo es de análisis; no inventes filas de historial. Maintenance Plans ofrece un diseño gráfico de tareas y Task Scheduler permite invocar scripts bajo una identidad autorizada; ninguno se configura como tarea desatendida aquí.

**Pregunta de cierre:** ¿Por qué el mensaje de sp_start_job no demuestra que el respaldo ya existe?

## T09 — Tarea espejo de EJ09

**Enunciado:** Audita el paso T-SQL y el horario, y demuestra que la automatización permanece deshabilitada y que usa COPY_ONLY.

**Artefacto:** nueva pestaña SSMS; conserva el ejemplo original. Ejecutar después de los ejemplos, con las restricciones de preparación.

**Razonamiento previo de la tarea:** Audita la configuración existente en msdb. Comprueba el texto del paso, la opción COPY_ONLY y las dos banderas deshabilitadas. No cambies la configuración ni inicies el job para resolver esta tarea.

**Pista:** Consulta sysjobsteps, sysjobs y sysschedules; identifica el comando y ambas banderas.

**Evidencia y criterio:** Una fila con el comando COPY_ONLY y ambas banderas en 0; si Agent no existe, análisis documentado sin evidencia falsa.

**Error que debes evitar:** Confundir una definición existente con un job activo o ejecutado.

## Cierre de sesión

Hoy hemos comprobado que proteger una base de datos requiere algo más que crear un archivo. Comenzamos con una fotografía de los pedidos y del modelo SIMPLE; esa referencia hizo posible entender el propósito de un full y de los cambios que aparecieron después. Al crear dos diferenciales, distinguimos acumulación de cambios y dependencia: el último diferencial no requiere el anterior, sino su full base. Después establecimos el modelo FULL y creamos una nueva referencia de datos para mantener respaldos del registro. La diferencia entre confirmar una transacción y respaldarla nos permitió reconocer por qué una cadena debe conservarse íntegra. El grupo PRIMARY nos permitió identificar la sintaxis de selección; en una base con varios grupos el alcance puede ser selectivo y que la recuperación de archivos de lectura/escritura necesita los logs pertinentes. Al revisar el historial y VERIFYONLY, diferenciamos la evidencia de creación de la comprobación de legibilidad y de una verdadera prueba de recuperación. Los ejemplos de cursor, PowerShell y Agent mostraron formas de automatizar, siempre con alcance acotado, sin eliminar medios ni habilitar horarios sin autorización. Repasen la relación entre RPO, RTO, frecuencia y dependencias; no confundan una política propuesta con una medición real. La siguiente sesión podrá retomar los respaldos para practicar restauración en un entorno separado. En Lideratec Academy, el objetivo es construir soluciones comprensibles, verificables y documentadas. El laboratorio FASE 15 es un recurso opcional de comparación; la guía contiene todo el código necesario.

Blog: https://lideratecacademy.com/blog/  
YouTube: https://www.youtube.com/@LideratecAcademy

## Recursos oficiales de contraste técnico

- [Información general de backups](https://learn.microsoft.com/sql/relational-databases/backup-restore/backup-overview-sql-server)
- [BACKUP (Transact-SQL)](https://learn.microsoft.com/sql/t-sql/statements/backup-transact-sql)
- [Copias copy-only](https://learn.microsoft.com/sql/relational-databases/backup-restore/copy-only-backups-sql-server)
- [Backups de archivos y grupos](https://learn.microsoft.com/sql/relational-databases/backup-restore/back-up-files-and-filegroups-sql-server)
- [RESTORE VERIFYONLY](https://learn.microsoft.com/sql/t-sql/statements/restore-statements-verifyonly-transact-sql)
- [Backup-SqlDatabase](https://learn.microsoft.com/powershell/module/sqlserver/backup-sqldatabase)
- [SQL Server Agent](https://learn.microsoft.com/sql/ssms/agent/sql-server-agent)
