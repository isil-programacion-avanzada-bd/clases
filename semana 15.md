# Restauración de bases de datos en SQL Server
Lideratec Academy | Programación Avanzada de Base de Datos | S15 · UA4

## Propósito de la sesión
Hoy aprenderemos a recuperar información, no solamente a generar respaldos. Imagina que una aplicación de pedidos registra una modificación incorrecta: disponer de un archivo BAK es importante, pero no basta para saber qué información recuperaremos. Necesitamos identificar el respaldo, escoger una secuencia compatible y comprobar que los datos recuperados corresponden al estado que buscamos. Trabajaremos en SQL Server Management Studio (SSMS), combinando consultas T-SQL y el Explorador de objetos. El caso de pedidos está inspirado en Northwind, pero utilizaremos una base pequeña independiente para que todos puedan reproducir los mismos resultados sin alterar Northwind_S02_Lab. Primero prepararemos estados de referencia y respaldos completos, diferenciales y de registro; después recuperaremos copias independientes y observaremos cómo cambia el resultado según el punto elegido. Finalmente distinguiremos una recuperación por archivos de la acción de adjuntar archivos físicos. El objetivo no es memorizar comandos, sino poder explicar por qué una restauración requiere determinados respaldos, cuándo debe mantenerse la base sin recuperar y qué evidencia confirma que la operación ha funcionado. Al terminar podrás comparar los pedidos y los importes de cada copia y justificar una estrategia de recuperación con datos verificables.

## Resultados observables
- Identificar tipo, posición y nombres lógicos de un respaldo.
- Restaurar un full en un destino independiente y comprobar sus datos.
- Aplicar full, diferencial y logs en secuencia.
- Distinguir RESTORING de ONLINE y recuperar hasta una hora concreta.
- Configurar una restauración en SSMS y distinguirla de ATTACH.
- Interpretar archivos y grupos de archivos y diseñar una recuperación parcial.

Criterio de dominio: explicar qué respaldo se necesita, por qué se ejecuta cada operación y demostrarlo con filas, total y estado; una captura de éxito aislada no basta.

## Antes de iniciar
Debes saber SELECT, INSERT, UPDATE, transacciones y backups (sesiones anteriores). Se usará SQL Server 2019/2022 o compatible en Windows, instancia local de laboratorio y SSMS instalado. No se requiere descargar Northwind ni recuperar respaldos de sesiones anteriores. No asumimos administración avanzada, recuperación de producción ni configuraciones de alta disponibilidad. El docente debe autorizar la creación, respaldo, restauración y separación de bases en esta instancia; no otorgar permisos de servidor a usuarios sin autorización.

### Preparación física y reglas de ejecución
1. Abre SSMS, conecta a la instancia de laboratorio y abre New Query. Comprueba que no es producción. Si no tienes motor instalado, utiliza la instancia institucional; SSMS por sí solo no es el motor.
2. En el equipo donde corre el motor, crea mediante Explorador de archivos las carpetas C:\S15Lab\Backup y C:\S15Lab\Data. Deben estar vacías y la cuenta del servicio SQL Server debe tener los permisos necesarios sobre ellas. Si no puedes crearlas, solicita una carpeta autorizada y sustituye ambas rutas en todos los bloques antes de iniciar. No uses carpetas compartidas de producción. Reserva espacio suficiente para varias copias.
3. Trabaja con una ventana nueva, sin transacción explícita, con autocommit (IMPLICIT_TRANSACTIONS OFF). No ejecutes una selección que deje una transacción abierta. Ejecuta cada bloque completo por separado (selección y F5), espera su resultado y detente ante cualquier error. No ejecutes la guía completa de una sola vez. Los scripts descargables separan pasos con GO; selecciónalos por bloques. Si empleas ejecución completa, activa Query > SQLCMD Mode para que :ON ERROR EXIT detenga el lote ante errores. En los bloques copiados de esta guía no necesitas SQLCMD.
4. No reutilices un destino existente. Para repetir desde cero, usa una instancia limpia o pide al docente un nuevo espacio y nombres; no borres ni sobrescribas bases o archivos. No ejecutes otros backups ni cambios concurrentes sobre S15_Origen durante la práctica.
5. Antes de cada restauración confirma que el nombre destino no existe y que sus archivos físicos previstos no existen. Si un paso falla, no avances hasta diagnosticarlo. Los pasos de validación son de lectura; los de preparación y restauración modifican exclusivamente artefactos S15.

## Ruta de aula (120 minutos)
Preparación y repaso: 20 min. EJ01–EJ08: 85 min aproximadamente. Cierre: 15 min. Las tareas espejo se asignan como práctica posterior o se distribuyen entre equipos para no comprimir las demostraciones. Se recomienda preparar respaldos antes de clase si el equipo es lento.

## Preparación del entorno y de los respaldos

### Paso 01 — Comprobar instancia y rutas

**Situación antes de escribir.** Todavía no se ha creado el laboratorio. Es necesario conocer el motor al que SSMS está conectado.

**Por qué esta operación y por qué ahora.** Antes de crear archivos, identificamos la instancia y sus ubicaciones predeterminadas. Así evitamos trabajar en producción o confundir el equipo cliente con el servidor.

**Qué queremos comprobar.** Una fila con instancia, versión y rutas (alguna propiedad puede ser NULL en versiones antiguas).

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
SELECT @@SERVERNAME AS Instancia,
 SERVERPROPERTY('ProductVersion') AS Version,
 SERVERPROPERTY('InstanceDefaultDataPath') AS RutaDatos,
 SERVERPROPERTY('InstanceDefaultBackupPath') AS RutaBackup;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `SELECT @@SERVERNAME AS Instancia,`. SELECT obtiene el nombre de instancia registrado en el motor; AS Instancia asigna un encabezado legible. Comprueba el resultado contra tu instancia autorizada, no contra el nombre de la computadora cliente.

**Línea 2:** `SERVERPROPERTY('ProductVersion') AS Version,`. SERVERPROPERTY lee la versión exacta del motor. AS asigna una etiqueta a la columna. No modifica la configuración ni prueba permisos.

**Línea 3:** `SERVERPROPERTY('InstanceDefaultDataPath') AS RutaDatos,`. SERVERPROPERTY lee la carpeta predeterminada de datos del motor. AS asigna una etiqueta a la columna. No modifica la configuración ni prueba permisos.

**Línea 4:** `SERVERPROPERTY('InstanceDefaultBackupPath') AS RutaBackup;`. SERVERPROPERTY lee la carpeta predeterminada de respaldos del motor. AS asigna una etiqueta a la columna. No modifica la configuración ni prueba permisos.


**Explicación durante la construcción.** @@SERVERNAME identifica la instancia; SERVERPROPERTY devuelve propiedades del motor. Las rutas predeterminadas son informativas; en esta práctica usamos carpetas independientes autorizadas.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** Una fila con instancia, versión y rutas (alguna propiedad puede ser NULL en versiones antiguas). Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si la instancia no es la de laboratorio, desconéctate y elige la correcta. Si no tienes permisos de carpetas, consulta al responsable.

**Puente.** Con el entorno confirmado podemos crear un origen aislado.

### Paso 02 — Confirmar que no hay transacciones abiertas

**Situación antes de escribir.** La instancia ya está identificada. Antes de crear bases o respaldos debemos descartar una transacción pendiente en esta ventana.

**Por qué esta operación y por qué ahora.** CREATE DATABASE y las operaciones de respaldo/restauración necesitan un contexto adecuado. Una transacción pendiente impediría ciertas operaciones y alteraría los tiempos de confirmación.

**Qué queremos comprobar.** 0 y OFF.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
SELECT @@TRANCOUNT AS TransaccionesAbiertas,
 CASE WHEN (@@OPTIONS & 2) = 2 THEN 'ON' ELSE 'OFF' END
 AS ImplicitTransactions;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `SELECT @@TRANCOUNT AS TransaccionesAbiertas,`. Cuenta los niveles de transacción abiertos de esta sesión. Cero es el punto de partida requerido; un valor positivo obliga a investigar antes de crear bases, respaldar o restaurar.

**Línea 2:** `CASE WHEN (@@OPTIONS & 2) = 2 THEN 'ON' ELSE 'OFF' END`. CASE traduce una condición a un texto legible. @@OPTIONS es una máscara de bits; el operador & conserva el bit 2, correspondiente a IMPLICIT_TRANSACTIONS. Si el resultado es 2, está ON; de lo contrario OFF. Esto inspecciona la configuración, no la cambia.

**Línea 3:** `AS ImplicitTransactions;`. AS da nombre a la columna calculada; así se interpreta junto a TransaccionesAbiertas. OFF no impide INSERT: permite que cada sentencia se confirme automáticamente si no hay una transacción explícita.


**Explicación durante la construcción.** @@TRANCOUNT cuenta transacciones abiertas. El bit 2 de @@OPTIONS identifica IMPLICIT_TRANSACTIONS. Es una inspección de la sesión, no modifica ninguna base.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** 0 y OFF. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si aparece una transacción abierta, no la confirmes ni reviertas sin conocer su contenido. Abre una ventana nueva y verifica otra vez; si IMPLICIT_TRANSACTIONS está ON, ejecuta SET IMPLICIT_TRANSACTIONS OFF en esa nueva ventana y repite la consulta.

**Puente.** El contexto es apropiado para crear la base aislada.

### Paso 03 — Crear la base aislada con archivos identificables

**Situación antes de escribir.** Las carpetas Backup y Data están vacías y autorizadas; no existe S15_Origen. Se debe crear antes de ejeuctar el script la carpetas C:\S15Lab\Data\

**Por qué esta operación y por qué ahora.** Necesitamos un origen pequeño con resultados predecibles. Definir nombres lógicos explícitos facilita explicar MOVE sin depender de los nombres variables de Northwind.

**Qué queremos comprobar.** Base S15_Origen creada con dos archivos físicos propios.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
USE master;
IF DB_ID(N'S15_Origen') IS NOT NULL
    THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;
CREATE DATABASE S15_Origen
ON PRIMARY (NAME = N'S15_Data',
 FILENAME = N'C:\S15Lab\Data\S15_Origen.mdf')
LOG ON (NAME = N'S15_Log',
 FILENAME = N'C:\S15Lab\Data\S15_Origen_log.ldf');
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `USE master;`. `USE` cambia el contexto de esta conexión a master. No crea ni copia información. Usamos master porque es una base del sistema independiente del destino que vamos a crear, restaurar o separar; evitamos que nuestra propia conexión ocupe ese destino.

**Línea 2:** `IF DB_ID(N'S15_Origen') IS NOT NULL`. `DB_ID(N'S15_Origen')` pide al motor el identificador numérico de la base visible. Si no existe (o no tenemos visibilidad), devuelve NULL. `IS NOT NULL` hace verdadera la condición si hay un ID: no queremos reutilizar un destino existente. Es un control de nombre, no de existencia de archivos físicos; se requiere visibilidad suficiente y revisar rutas aparte. No elimina ninguna base.

**Línea 3:** `THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;`. THROW genera un error definido por el usuario. 50001 es un número válido para errores personalizados, el texto explica el motivo y 1 es el estado del error (no severidad). Sin TRY/CATCH, termina el lote; SQLCMD con :ON ERROR EXIT impide que continúen lotes posteriores. No basta con imprimir una advertencia porque el comando siguiente podría ejecutarse.

**Línea 4:** `CREATE DATABASE S15_Origen`. CREATE DATABASE registra S15_Origen en la instancia. Creamos un origen propio para generar estados controlados y respaldarlos sin alterar Northwind_S02_Lab. El motor creará archivos de datos y registro; aún no existen los pedidos del caso.

**Línea 5:** `ON PRIMARY (NAME = N'S15_Data',`. ON PRIMARY indica que el archivo de datos pertenece al grupo principal PRIMARY. NAME define el identificador lógico S15_Data, que luego leeremos con FILELISTONLY y usaremos en MOVE. Elegirlo explícitamente hace predecible la restauración; no es el nombre del archivo BAK.

**Línea 6:** `FILENAME = N'C:\S15Lab\Data\S15_Origen.mdf')`. FILENAME señala la ruta física N'C:\S15Lab\Data\S15_Origen.mdf'). El servicio del motor (no SSMS) necesita acceso a la carpeta. El MDF almacena datos y estructuras; el LDF contiene el registro activo. La ruta debe estar libre para la creación.

**Línea 7:** `LOG ON (NAME = N'S15_Log',`. LOG ON define el archivo del registro de transacciones, separado del archivo de datos. NAME asigna S15_Log como nombre lógico. El motor utiliza el log para registrar modificaciones y mantener consistencia al confirmar o recuperar transacciones. Si omitimos LOG ON, SQL Server crea el log con valores predeterminados; especificarlo nos permite conocer su ruta y nombre para las restauraciones. No activa FULL ni crea un backup del log.

**Línea 8:** `FILENAME = N'C:\S15Lab\Data\S15_Origen_log.ldf');`. FILENAME señala la ruta física N'C:\S15Lab\Data\S15_Origen_log.ldf');. El servicio del motor (no SSMS) necesita acceso a la carpeta. El MDF almacena datos y estructuras; el LDF contiene el registro activo. La ruta debe estar libre para la creación.


**Lectura de la sintaxis y comprobación adicional.** El prefijo N indica una cadena Unicode; las comas separan propiedades dentro de la definición, los paréntesis agrupan las propiedades de cada archivo y el punto y coma termina CREATE DATABASE. No ejecutes por separado ON PRIMARY ni LOG ON: son partes de una misma sentencia. Después de crear la base, la comprobación de nombres y rutas se realiza con el catálogo, como se desarrolla en EJ07.

**Explicación durante la construcción.** ON PRIMARY define el archivo de datos del grupo principal; LOG ON define el registro. NAME es el nombre lógico y FILENAME la ruta real. El motor crea ambos archivos. La protección DB_ID impide reutilizar una base existente.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** Base S15_Origen creada con dos archivos físicos propios. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si la carpeta no existe o el servicio no tiene acceso, no cambies permisos globales; usa una ruta autorizada o solicita apoyo.

**Puente.** Ahora podemos preparar un modelo de recuperación que admita logs.

**Microejemplo de comprobación opcional (solo lectura).** Después de P03, comprueba que la creación produjo los dos archivos esperados. Ejecuta esta consulta como bloque completo:

```sql
SELECT name, type_desc, physical_name
FROM S15_Origen.sys.database_files;
```

- `SELECT name` obtiene el nombre lógico que usaremos más adelante en MOVE; `type_desc` distingue ROWS y LOG; `physical_name` revela la ubicación en el servidor.
- `FROM S15_Origen.sys.database_files` consulta el catálogo de esa base explícitamente, aunque la ventana permanezca en master. No crea ni modifica archivos.
- Espera `S15_Data` con tipo ROWS y ruta MDF, y `S15_Log` con tipo LOG y ruta LDF. Si las rutas no coinciden, revisa la instancia y la creación antes de continuar. Esto demuestra que LOG ON define una ubicación y un identificador reales; no demuestra todavía que exista un respaldo del registro.

**Pregunta docente:** ¿Podríamos crear la base solo con CREATE DATABASE S15_Origen? Sí, el motor elegiría archivos y rutas predeterminados. Aquí especificamos ambos archivos para controlar los nombres lógicos y físicos que servirán en MOVE, y para diferenciar el archivo activo LDF del backup TRN.

### Paso 04 — Configurar recuperación completa

**Situación antes de escribir.** La nueva base existe; su modelo de recuperación puede depender de la configuración de model.

**Por qué esta operación y por qué ahora.** Para practicar restauración del log y STOPAT debemos usar FULL y establecer la cadena con un respaldo de datos posterior.

**Qué queremos comprobar.** FULL. Todavía no existe la cadena de respaldo.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
ALTER DATABASE S15_Origen SET RECOVERY FULL;
SELECT recovery_model_desc FROM sys.databases
WHERE name = N'S15_Origen';
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `ALTER DATABASE S15_Origen SET RECOVERY FULL;`. ALTER DATABASE modifica una propiedad persistente del origen. FULL permite respaldar el registro y recuperar puntos temporales cuando existe una cadena válida. Cambiar el modelo no genera automáticamente ningún respaldo; el full de P06 establece el inicio necesario. Sin backups del log, este puede crecer.

**Línea 2:** `SELECT recovery_model_desc FROM sys.databases`. SELECT consulta el modelo de recuperación como texto en sys.databases. No configura el modelo: comprueba el resultado de ALTER DATABASE.

**Línea 3:** `WHERE name = N'S15_Origen';`. WHERE limita la vista de catálogo al nombre exacto de la base de laboratorio. Si no devuelve fila, verifica nombre, instancia y visibilidad. No confundas ausencia de fila con estado RESTORING.


**Explicación durante la construcción.** ALTER DATABASE cambia una propiedad de la base aislada; SET RECOVERY FULL permite respaldos del log una vez establecida la cadena. La consulta al catálogo comprueba la configuración, no la existencia de backups.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** FULL. Todavía no existe la cadena de respaldo. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si falta permiso, usa la instancia docente autorizada. No cambies el modelo de Northwind ni de producción.

**Puente.** Crearemos datos que nos permitan distinguir visualmente cada estado.

### Paso 05 — Crear tablas y estado inicial

**Situación antes de escribir.** S15_Origen está vacía y en FULL. No hay información que permita comprobar una restauración.

**Por qué esta operación y por qué ahora.** Creamos un caso de pedidos inspirado en Northwind, con montos conocidos y una tabla de control que permitirá registrar el momento previo a un cambio incorrecto.

**Qué queremos comprobar.** Dos pedidos: 100.00 y 200.00; total 300.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
USE S15_Origen;
CREATE TABLE dbo.Pedidos (
 PedidoID int PRIMARY KEY, Importe decimal(10,2) NOT NULL);
CREATE TABLE dbo.ControlRecuperacion (
 Id int PRIMARY KEY, AntesBueno datetime NULL,
 AntesError datetime NULL);
INSERT dbo.Pedidos VALUES (1,100.00),(2,200.00);
INSERT dbo.ControlRecuperacion (Id) VALUES (1);
SELECT * FROM dbo.Pedidos ORDER BY PedidoID;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `USE S15_Origen;`. `USE` cambia el contexto de esta conexión a S15_Origen. No crea ni copia información. Las instrucciones sin nombre de base explícito y las vistas de catálogo de base se resolverán aquí. Si se omite, podríamos consultar o crear objetos en otra base.

**Línea 2:** `CREATE TABLE dbo.Pedidos (`. Creamos dbo.Pedidos  dentro de S15_Origen. Esta tabla representa pedidos con importes sencillos; nos permite comparar filas y sumas antes y después de recuperar.

**Línea 3:** `PedidoID int PRIMARY KEY, Importe decimal(10,2) NOT NULL);`. PedidoID es entero y PRIMARY KEY impide duplicados y NULL. Importe decimal(10,2) reserva diez dígitos totales, dos decimales, apropiados para comparar importes exactos; NOT NULL exige un valor. Así cada pedido puede verificarse individualmente.

**Línea 4:** `CREATE TABLE dbo.ControlRecuperacion (`. Creamos dbo.ControlRecuperacion  dentro de S15_Origen. Esta tabla conserva las marcas temporales del servidor para elegir STOPAT, evitando fechas inventadas.

**Línea 5:** `Id int PRIMARY KEY, AntesBueno datetime NULL,`. Id identifica una única fila de control. AntesBueno usa datetime y admite NULL mientras no se haya registrado el instante anterior al cambio correcto.

**Línea 6:** `AntesError datetime NULL);`. AntesError conserva el instante previo al cambio incorrecto. NULL indica que todavía no se ha medido. No guarda una copia de los pedidos; solo una referencia temporal.

**Línea 7:** `INSERT dbo.Pedidos VALUES (1,100.00),(2,200.00);`. INSERT agrega los pedidos indicados en VALUES; el primer valor identifica el pedido y el segundo es su importe. Los dos pedidos iniciales suman 300.00; este será el estado recuperable desde el full.

**Línea 8:** `INSERT dbo.ControlRecuperacion (Id) VALUES (1);`. INSERT crea la fila de control Id=1. La lista de columnas omite las dos marcas de tiempo, que inicialmente quedan NULL. Más adelante UPDATE completará estas marcas sin insertar filas adicionales.

**Línea 9:** `SELECT * FROM dbo.Pedidos ORDER BY PedidoID;`. SELECT * muestra todas las columnas de la tabla de laboratorio. Aquí sirve para observar los valores iniciales o las dos marcas de control. Es una consulta de lectura, no crea respaldos ni modifica datos.


**Explicación durante la construcción.** USE establece el contexto. CREATE TABLE define identificadores únicos y montos exactos de dos decimales. INSERT crea dos pedidos y un registro de control; los campos datetime admiten NULL hasta conocer las horas. SELECT no modifica filas, permite comprobar el estado inicial.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** Dos pedidos: 100.00 y 200.00; total 300.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si aparece objeto existente, se está repitiendo la preparación. Detente; no elimines tablas para corregirlo.

**Puente.** Este estado será el punto que conservará el respaldo completo.

### Paso 06 — Generar el respaldo completo

**Situación antes de escribir.** El origen tiene 2 pedidos por 300.00 y está configurado en FULL.

**Por qué esta operación y por qué ahora.** El full es el ancla de las restauraciones y la base diferencial. No usamos COPY_ONLY porque queremos un full convencional que establezca la base diferencial.

**Qué queremos comprobar.** Archivo S15_full.bak generado; la base sigue ONLINE.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
BACKUP DATABASE S15_Origen
TO DISK = N'C:\S15Lab\Backup\S15_full.bak'
WITH CHECKSUM, STATS = 10;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `BACKUP DATABASE S15_Origen`. BACKUP DATABASE lee el origen y genera un conjunto de respaldo de datos. El tipo depende de WITH: sin DIFFERENTIAL es completo; con DIFFERENTIAL guarda extensiones modificadas desde su full base. La base original sigue disponible. No confundas crear respaldo con recuperar una copia.

**Línea 2:** `TO DISK = N'C:\S15Lab\Backup\S15_full.bak'`. TO DISK dirige el respaldo a un archivo físico accesible desde el servidor. La extensión BAK o TRN es una convención; el tipo real se verifica en el encabezado. Usamos archivos nuevos para que FILE=1 sea válido; un archivo reutilizado puede contener otros conjuntos.

**Línea 3:** `WITH CHECKSUM, STATS = 10;`. CHECKSUM permite detectar ciertos problemas de lectura y genera checksum del respaldo; no certifica la integridad lógica de todos los datos. STATS=10 muestra progreso aproximado, no cambia la información guardada.


**Explicación durante la construcción.** BACKUP DATABASE lee la base y escribe un conjunto de respaldo en DISK. CHECKSUM solicita comprobaciones de integridad del respaldo; STATS informa progreso. La carpeta debe estar vacía para garantizar FILE = 1.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** Archivo S15_full.bak generado; la base sigue ONLINE. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si el archivo ya existía, no continúes: podría haber varios conjuntos. Usa un directorio nuevo y ajusta todas las rutas.

**Puente.** El siguiente cambio permitirá distinguir full de diferencial.

### Paso 07 — Agregar un pedido posterior al full

**Situación antes de escribir.** El respaldo completo contiene 2 pedidos y no se modifica automáticamente cuando cambian los datos.

**Por qué esta operación y por qué ahora.** Insertamos un tercer pedido para crear una diferencia real y observable entre el estado del full y el diferencial.

**Qué queremos comprobar.** 3 pedidos por 350.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
INSERT S15_Origen.dbo.Pedidos VALUES (3,50.00);
SELECT PedidoID, Importe FROM [S15_Origen].dbo.Pedidos
ORDER BY PedidoID;
SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total
FROM [S15_Origen].dbo.Pedidos;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `INSERT S15_Origen.dbo.Pedidos VALUES (3,50.00);`. INSERT agrega los pedidos indicados en VALUES; el primer valor identifica el pedido y el segundo es su importe. El nuevo pedido diferencia el estado actual del respaldo anterior; el respaldo ya escrito no cambia.

**Línea 2:** `SELECT PedidoID, Importe FROM [S15_Origen].dbo.Pedidos`. SELECT recupera solo las columnas necesarias de la tabla del destino indicado por el nombre de tres partes (base.esquema.tabla). Ver cada pedido permite detectar cuál se perdió o cambió; el total por sí solo podría ocultar cambios compensados.

**Línea 3:** `ORDER BY PedidoID;`. ORDER BY PedidoID ordena el resultado para comparar registros de forma estable. No cambia los datos almacenados ni garantiza orden físico en la tabla.

**Línea 4:** `SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total`. COUNT(*) cuenta todas las filas y SUM(Importe) agrega sus importes. AS Cantidad y AS Total nombran las dos medidas. Comparar ambas con el estado de referencia permite validar el punto recuperado; si no hubiera filas, SUM devolvería NULL.

**Línea 5:** `FROM [S15_Origen].dbo.Pedidos;`. FROM identifica de forma explícita la base y la tabla que se consultan. Esto evita validar accidentalmente S15_Origen cuando queremos comprobar una copia restaurada. dbo es el esquema, no una base adicional.


**Explicación durante la construcción.** INSERT agrega una fila con clave 3 e importe 50. La consulta posterior verifica el efecto en el origen; el archivo full conserva el estado anterior.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** 3 pedidos por 350.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Una clave duplicada indica que ya se ejecutó este paso. No repitas la preparación sobre el mismo origen.

**Puente.** Ahora el diferencial tendrá cambios que recuperar.

### Paso 08 — Generar el respaldo diferencial

**Situación antes de escribir.** El origen contiene un pedido que no existía al realizar el full.

**Por qué esta operación y por qué ahora.** El diferencial permite recuperar los cambios acumulados desde el full base sin tener que aplicar todos los logs para llegar a este punto.

**Qué queremos comprobar.** Archivo S15_diff.bak; estado de referencia: 350.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
BACKUP DATABASE S15_Origen
TO DISK = N'C:\S15Lab\Backup\S15_diff.bak'
WITH DIFFERENTIAL, CHECKSUM, STATS = 10;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `BACKUP DATABASE S15_Origen`. BACKUP DATABASE lee el origen y genera un conjunto de respaldo de datos. El tipo depende de WITH: sin DIFFERENTIAL es completo; con DIFFERENTIAL guarda extensiones modificadas desde su full base. La base original sigue disponible. No confundas crear respaldo con recuperar una copia.

**Línea 2:** `TO DISK = N'C:\S15Lab\Backup\S15_diff.bak'`. TO DISK dirige el respaldo a un archivo físico accesible desde el servidor. La extensión BAK o TRN es una convención; el tipo real se verifica en el encabezado. Usamos archivos nuevos para que FILE=1 sea válido; un archivo reutilizado puede contener otros conjuntos.

**Línea 3:** `WITH DIFFERENTIAL, CHECKSUM, STATS = 10;`. DIFFERENTIAL pide un respaldo acumulativo desde el full convencional base, no desde el diferencial anterior. CHECKSUM verifica checksums de página cuando existen y genera checksum del respaldo; STATS informa progreso aproximado cada 10 %. El diferencial no se restaura por sí solo.


**Explicación durante la construcción.** DIFFERENTIAL selecciona respaldo diferencial, no un respaldo incremental respecto del diferencial anterior. CHECKSUM y STATS mantienen los controles de la preparación.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** Archivo S15_diff.bak; estado de referencia: 350.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si no existe una base diferencial válida, revisa que se haya completado el full convencional.

**Puente.** Creamos un cambio posterior para practicar logs.

### Paso 09 — Registrar una operación posterior al diferencial

**Situación antes de escribir.** El diferencial conserva tres pedidos. El cuarto aún no existe.

**Por qué esta operación y por qué ahora.** El nuevo pedido permite observar qué aporta el log a una secuencia que ya incluye el diferencial.

**Qué queremos comprobar.** 4 pedidos, total 425.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
INSERT S15_Origen.dbo.Pedidos VALUES (4,75.00);
SELECT PedidoID, Importe FROM [S15_Origen].dbo.Pedidos
ORDER BY PedidoID;
SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total
FROM [S15_Origen].dbo.Pedidos;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `INSERT S15_Origen.dbo.Pedidos VALUES (4,75.00);`. INSERT agrega los pedidos indicados en VALUES; el primer valor identifica el pedido y el segundo es su importe. El nuevo pedido diferencia el estado actual del respaldo anterior; el respaldo ya escrito no cambia.

**Línea 2:** `SELECT PedidoID, Importe FROM [S15_Origen].dbo.Pedidos`. SELECT recupera solo las columnas necesarias de la tabla del destino indicado por el nombre de tres partes (base.esquema.tabla). Ver cada pedido permite detectar cuál se perdió o cambió; el total por sí solo podría ocultar cambios compensados.

**Línea 3:** `ORDER BY PedidoID;`. ORDER BY PedidoID ordena el resultado para comparar registros de forma estable. No cambia los datos almacenados ni garantiza orden físico en la tabla.

**Línea 4:** `SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total`. COUNT(*) cuenta todas las filas y SUM(Importe) agrega sus importes. AS Cantidad y AS Total nombran las dos medidas. Comparar ambas con el estado de referencia permite validar el punto recuperado; si no hubiera filas, SUM devolvería NULL.

**Línea 5:** `FROM [S15_Origen].dbo.Pedidos;`. FROM identifica de forma explícita la base y la tabla que se consultan. Esto evita validar accidentalmente S15_Origen cuando queremos comprobar una copia restaurada. dbo es el esquema, no una base adicional.


**Explicación durante la construcción.** INSERT registra el cuarto pedido; el motor escribe la transacción en el log. SELECT y SUM comprueban el estado de negocio antes de respaldarlo.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** 4 pedidos, total 425.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si la fila ya existe, detente: los estados de referencia ya no son confiables.

**Puente.** El log 1 preservará esta operación.

### Paso 10 — Respaldar el primer tramo del log

**Situación antes de escribir.** Existe full válido y se ejecutó una operación posterior al diferencial.

**Por qué esta operación y por qué ahora.** BACKUP LOG conserva el tramo necesario para continuar la recuperación. La siguiente copia de log dependerá de la continuidad de esta cadena.

**Qué queremos comprobar.** S15_log1.trn generado; referencia de 425.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
BACKUP LOG S15_Origen
TO DISK = N'C:\S15Lab\Backup\S15_log1.trn'
WITH CHECKSUM, STATS = 10;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `BACKUP LOG S15_Origen`. BACKUP LOG conserva registros de transacciones para continuar una cadena de recuperación. No es una copia del LDF ni un listado de sentencias SQL. Permite avanzar más allá del respaldo de datos, siempre que no falten tramos necesarios.

**Línea 2:** `TO DISK = N'C:\S15Lab\Backup\S15_log1.trn'`. TO DISK dirige el respaldo a un archivo físico accesible desde el servidor. La extensión BAK o TRN es una convención; el tipo real se verifica en el encabezado. Usamos archivos nuevos para que FILE=1 sea válido; un archivo reutilizado puede contener otros conjuntos.

**Línea 3:** `WITH CHECKSUM, STATS = 10;`. CHECKSUM permite detectar ciertos problemas de lectura y genera checksum del respaldo; no certifica la integridad lógica de todos los datos. STATS=10 muestra progreso aproximado, no cambia la información guardada.


**Explicación durante la construcción.** BACKUP LOG crea un respaldo del registro y no una copia de los archivos MDF/LDF. El log puede contener transacciones anteriores al diferencial; el motor aplica lo necesario según los LSN.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** S15_log1.trn generado; referencia de 425.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si falla por ausencia de backup de datos, verifica el modelo FULL y el full inicial. No cambies a SIMPLE para resolverlo.

**Puente.** Vamos a producir dos momentos distintos dentro del siguiente tramo.

### Paso 11 — Registrar los tiempos y simular dos cambios

**Situación antes de escribir.** El primer log está respaldado. El pedido 4 vale 75 y el pedido 1 vale 100.

**Por qué esta operación y por qué ahora.** Guardaremos una hora antes del cambio correcto y otra antes del cambio incorrecto, separadas por pausas. Esto permite que STOPAT tenga un objetivo reproducible en el reloj del servidor, sin inventar fechas.

**Qué queremos comprobar.** AntesBueno < AntesError; total final 330.00. El estado deseado previo al error es 430.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
UPDATE S15_Origen.dbo.ControlRecuperacion
 SET AntesBueno = GETDATE() WHERE Id = 1;
WAITFOR DELAY '00:00:02';
UPDATE S15_Origen.dbo.Pedidos
 SET Importe = 80.00 WHERE PedidoID = 4;
WAITFOR DELAY '00:00:02';
UPDATE S15_Origen.dbo.ControlRecuperacion
 SET AntesError = GETDATE() WHERE Id = 1;
WAITFOR DELAY '00:00:02';
UPDATE S15_Origen.dbo.Pedidos
 SET Importe = 0.00 WHERE PedidoID = 1;
SELECT * FROM S15_Origen.dbo.ControlRecuperacion;
SELECT PedidoID, Importe FROM [S15_Origen].dbo.Pedidos
ORDER BY PedidoID;
SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total
FROM [S15_Origen].dbo.Pedidos;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `UPDATE S15_Origen.dbo.ControlRecuperacion`. UPDATE modifica la fila de control existente. No crea otro pedido ni cambia sus importes. La cláusula SET siguiente determina cuál de las marcas temporales guardaremos.

**Línea 2:** `SET AntesBueno = GETDATE() WHERE Id = 1;`. GETDATE() obtiene la hora local del servidor y la almacena en AntesBueno. WHERE Id=1 limita el cambio a la fila de control. Esta referencia precede al cambio correcto, por eso T05 recupera 425.00.

**Línea 3:** `WAITFOR DELAY '00:00:02';`. WAITFOR DELAY pausa esta sesión dos segundos para separar claramente los instantes de las operaciones. No es un respaldo, no confirma transacciones ni mejora la recuperación. Evita que dos eventos queden demasiado próximos para distinguirlos en la demostración.

**Línea 4:** `UPDATE S15_Origen.dbo.Pedidos`. UPDATE cambia un pedido existente. Se simula una modificación de negocio para poder distinguir qué operaciones quedaron incluidas en cada respaldo del log.

**Línea 5:** `SET Importe = 80.00 WHERE PedidoID = 4;`. SET asigna el nuevo importe y WHERE PedidoID limita la modificación a un pedido. Sin WHERE se cambiarían todos los pedidos. El valor 80 sustituye 75 (+5); el valor 0 sustituye 100 (-100). Los cambios se confirman automáticamente en el entorno preparado.

**Línea 6:** `WAITFOR DELAY '00:00:02';`. WAITFOR DELAY pausa esta sesión dos segundos para separar claramente los instantes de las operaciones. No es un respaldo, no confirma transacciones ni mejora la recuperación. Evita que dos eventos queden demasiado próximos para distinguirlos en la demostración.

**Línea 7:** `UPDATE S15_Origen.dbo.ControlRecuperacion`. UPDATE modifica la fila de control existente. No crea otro pedido ni cambia sus importes. La cláusula SET siguiente determina cuál de las marcas temporales guardaremos.

**Línea 8:** `SET AntesError = GETDATE() WHERE Id = 1;`. GETDATE() obtiene la hora local del servidor y la almacena en AntesError. WHERE Id=1 limita el cambio a la fila de control. Esta referencia queda después del cambio correcto y antes del incorrecto; EJ05 debe recuperar 430.00.

**Línea 9:** `WAITFOR DELAY '00:00:02';`. WAITFOR DELAY pausa esta sesión dos segundos para separar claramente los instantes de las operaciones. No es un respaldo, no confirma transacciones ni mejora la recuperación. Evita que dos eventos queden demasiado próximos para distinguirlos en la demostración.

**Línea 10:** `UPDATE S15_Origen.dbo.Pedidos`. UPDATE cambia un pedido existente. Se simula una modificación de negocio para poder distinguir qué operaciones quedaron incluidas en cada respaldo del log.

**Línea 11:** `SET Importe = 0.00 WHERE PedidoID = 1;`. SET asigna el nuevo importe y WHERE PedidoID limita la modificación a un pedido. Sin WHERE se cambiarían todos los pedidos. El valor 80 sustituye 75 (+5); el valor 0 sustituye 100 (-100). Los cambios se confirman automáticamente en el entorno preparado.

**Línea 12:** `SELECT * FROM S15_Origen.dbo.ControlRecuperacion;`. SELECT * muestra todas las columnas de la tabla de laboratorio. Aquí sirve para observar los valores iniciales o las dos marcas de control. Es una consulta de lectura, no crea respaldos ni modifica datos.

**Línea 13:** `SELECT PedidoID, Importe FROM [S15_Origen].dbo.Pedidos`. SELECT recupera solo las columnas necesarias de la tabla del destino indicado por el nombre de tres partes (base.esquema.tabla). Ver cada pedido permite detectar cuál se perdió o cambió; el total por sí solo podría ocultar cambios compensados.

**Línea 14:** `ORDER BY PedidoID;`. ORDER BY PedidoID ordena el resultado para comparar registros de forma estable. No cambia los datos almacenados ni garantiza orden físico en la tabla.

**Línea 15:** `SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total`. COUNT(*) cuenta todas las filas y SUM(Importe) agrega sus importes. AS Cantidad y AS Total nombran las dos medidas. Comparar ambas con el estado de referencia permite validar el punto recuperado; si no hubiera filas, SUM devolvería NULL.

**Línea 16:** `FROM [S15_Origen].dbo.Pedidos;`. FROM identifica de forma explícita la base y la tabla que se consultan. Esto evita validar accidentalmente S15_Origen cuando queremos comprobar una copia restaurada. dbo es el esquema, no una base adicional.


**Explicación durante la construcción.** GETDATE toma la hora local del motor; los WHERE restringen cada UPDATE a una fila. WAITFOR separa temporalmente las operaciones. El primer cambio lleva el total a 430; el segundo, simulado como error, lo lleva a 330. Las operaciones se ejecutan en autocommit, sin una transacción envolvente.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** AntesBueno < AntesError; total final 330.00. El estado deseado previo al error es 430.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si ejecutas dentro de BEGIN TRAN o con IMPLICIT_TRANSACTIONS ON, los puntos podrían no representar commits separados. Usa una ventana nueva con autocommit y no repitas este paso.

**Puente.** Respaldamos el tramo que contiene ambos cambios para poder elegir el punto de recuperación.

### Paso 12 — Respaldar el segundo tramo del log

**Situación antes de escribir.** Los cambios correctos e incorrectos están confirmados en el origen; el segundo tramo todavía no se ha respaldado.

**Por qué esta operación y por qué ahora.** Necesitamos conservar ambas operaciones para comparar recuperación completa del log con una recuperación detenida antes del error.

**Qué queremos comprobar.** S15_log2.trn generado; cuatro archivos de respaldo independientes.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
BACKUP LOG S15_Origen
TO DISK = N'C:\S15Lab\Backup\S15_log2.trn'
WITH CHECKSUM, STATS = 10;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `BACKUP LOG S15_Origen`. BACKUP LOG conserva registros de transacciones para continuar una cadena de recuperación. No es una copia del LDF ni un listado de sentencias SQL. Permite avanzar más allá del respaldo de datos, siempre que no falten tramos necesarios.

**Línea 2:** `TO DISK = N'C:\S15Lab\Backup\S15_log2.trn'`. TO DISK dirige el respaldo a un archivo físico accesible desde el servidor. La extensión BAK o TRN es una convención; el tipo real se verifica en el encabezado. Usamos archivos nuevos para que FILE=1 sea válido; un archivo reutilizado puede contener otros conjuntos.

**Línea 3:** `WITH CHECKSUM, STATS = 10;`. CHECKSUM permite detectar ciertos problemas de lectura y genera checksum del respaldo; no certifica la integridad lógica de todos los datos. STATS=10 muestra progreso aproximado, no cambia la información guardada.


**Explicación durante la construcción.** BACKUP LOG registra el siguiente tramo de la cadena; el archivo .trn es un respaldo, no el LDF activo. No generes otros respaldos del log durante la práctica.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** S15_log2.trn generado; cuatro archivos de respaldo independientes. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si un trabajo automático generó un log intermedio, la cadena puede requerirlo. Usa una instancia dedicada sin trabajos de backup concurrentes.

**Puente.** Ya podemos practicar las distintas formas de recuperar datos sin modificar el origen.


# EJ01 — Inspeccionar un respaldo antes de restaurar

**Objetivo técnico y problema.** Identificar qué contiene el archivo, qué nombres lógicos usar y qué significa verificarlo. El objetivo es tomar una decisión informada antes de crear una copia.

**Punto de partida y recursos.** Preparación completa, instancia de laboratorio y archivos S15. Utiliza un destino nuevo cuando el ejemplo crea una copia.

### Paso 01 — Leer los encabezados del full

**Situación antes de escribir.** Tenemos un archivo BAK pero su extensión no prueba qué tipo de respaldo contiene.

**Por qué esta operación y por qué ahora.** Antes de restaurar, identificamos el conjunto de respaldo y su posición. HEADERONLY permite elegir el FILE correcto sin crear una base.

**Qué queremos comprobar.** DatabaseName S15_Origen, BackupType 1 y Position 1.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
RESTORE HEADERONLY
FROM DISK = N'C:\S15Lab\Backup\S15_full.bak';
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `RESTORE HEADERONLY`. HEADERONLY lee metadatos de los conjuntos de respaldo sin crear una base. DatabaseName identifica el origen, BackupType permite distinguir full (1), log (2) y diferencial (5), Position indica qué valor usar en FILE. No asumas que la extensión identifica el tipo.

**Línea 2:** `FROM DISK = N'C:\S15Lab\Backup\S15_full.bak';`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. La ruta debe coincidir con la preparación; si cambia el archivo, cambia el estado potencialmente recuperable.


**Explicación durante la construcción.** HEADERONLY devuelve metadatos como DatabaseName, BackupType, Position y fechas. BackupType 1 corresponde a full de base de datos. Position identifica el conjunto dentro del medio.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** DatabaseName S15_Origen, BackupType 1 y Position 1. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si el archivo no es legible, verifica ruta en el servidor y permisos; si hay varios conjuntos, no supongas FILE = 1.

**Puente.** Ahora necesitamos identificar los archivos internos que moveremos a otro destino.

### Paso 02 — Consultar los nombres lógicos

**Situación antes de escribir.** Ya sabemos que el conjunto 1 es un full. Todavía no conocemos la correspondencia de sus archivos internos.

**Por qué esta operación y por qué ahora.** FILELISTONLY descubre nombres lógicos reales para no adivinarlos en WITH MOVE. El nombre lógico no equivale al nombre físico del archivo BAK.

**Qué queremos comprobar.** Dos filas: S15_Data (D) y S15_Log (L).

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
RESTORE FILELISTONLY
FROM DISK = N'C:\S15Lab\Backup\S15_full.bak' WITH FILE = 1;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `RESTORE FILELISTONLY`. FILELISTONLY muestra los archivos contenidos en el conjunto: LogicalName, PhysicalName y Type (D datos, L log). Necesitamos LogicalName para MOVE; no debemos copiar sin revisar las rutas originales.

**Línea 2:** `FROM DISK = N'C:\S15Lab\Backup\S15_full.bak' WITH FILE = 1;`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. WITH FILE=1 selecciona el primer conjunto dentro de ese medio, no el primer MDF. 


**Explicación durante la construcción.** LogicalName identifica cada archivo en la base respaldada; PhysicalName muestra su ubicación original; Type D indica datos y L registro. FILE selecciona el conjunto.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** Dos filas: S15_Data (D) y S15_Log (L). Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si hay más archivos, todos necesitan rutas de destino adecuadas. No reutilices rutas de la base original.

**Puente.** Podemos comprobar si el respaldo es legible antes de invertir tiempo en restaurarlo.

### Paso 03 — Verificar la legibilidad del respaldo

**Situación antes de escribir.** Ya conocemos tipo y nombres lógicos, pero eso no comprueba el contenido del medio.

**Por qué esta operación y por qué ahora.** VERIFYONLY permite un control preliminar sin generar una base. No sustituye una restauración de prueba ni DBCC CHECKDB.

**Qué queremos comprobar.** Mensaje de conjunto válido; ninguna base nueva.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
RESTORE VERIFYONLY
FROM DISK = N'C:\S15Lab\Backup\S15_full.bak' WITH FILE = 1, CHECKSUM;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `RESTORE VERIFYONLY`. VERIFYONLY verifica que el conjunto está completo y legible sin restaurarlo. Con CHECKSUM comprueba los checksums disponibles. Un resultado favorable no sustituye restaurar realmente, consultar datos o ejecutar controles de integridad.

**Línea 2:** `FROM DISK = N'C:\S15Lab\Backup\S15_full.bak' WITH FILE = 1, CHECKSUM;`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. WITH FILE=1 selecciona el primer conjunto dentro de ese medio, no el primer MDF. CHECKSUM pide comprobar el checksum del respaldo.


**Explicación durante la construcción.** VERIFYONLY revisa que el conjunto esté completo y legible; CHECKSUM verifica las sumas disponibles en el backup. No ejecuta la recuperación lógica de la base.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** Mensaje de conjunto válido; ninguna base nueva. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si falla, conserva el archivo y busca un respaldo alternativo autorizado; no desactives CHECKSUM para ocultar un error.

**Puente.** Con el respaldo identificado y verificado podemos restaurarlo en un nombre nuevo.

## Auditoría y resultado final
Metadatos y mensaje de verificación; sin cambios. Comprueba los resultados de los pasos en el orden indicado. No confundas una salida esperada con una ejecución ya realizada.

## Caso límite y corrección
VERIFYONLY no equivale a recuperar una base; comparar la base diferencial del encabezado con el full.

## Qué debes poder explicar
Justifica el orden de las operaciones y la evidencia que distingue el estado recuperado.

## T01 — Tarea espejo
Inspecciona S15_diff.bak: identifica tipo, posición, nombres lógicos y ejecuta VERIFYONLY. Explica por qué el diferencial no basta por sí solo.

**Restricción:** no reutilizar ni sobrescribir destinos. **Pista:** conserva la secuencia que acaba de funcionar y modifica únicamente lo solicitado. **Evidencia:** registra salidas, estado o plan de recuperación según corresponda; compara con el objetivo.


# EJ02 — Restaurar el full en un destino nuevo

**Objetivo técnico y problema.** Recuperar el estado inicial de pedidos y demostrar que el origen permanece intacto. Usaremos MOVE para separar archivos físicos y RECOVERY para terminar la secuencia.

**Punto de partida y recursos.** Preparación completa, instancia de laboratorio y archivos S15. Utiliza un destino nuevo cuando el ejemplo crea una copia.

### Paso 01 — Restaurar el respaldo completo en otro destino

**Situación antes de escribir.** El archivo completo existe, pero todavía no existe la base destino. Los nombres lógicos del respaldo son S15_Data y S15_Log.

**Por qué esta operación y por qué ahora.** El respaldo completo es la base de toda secuencia de este laboratorio. Usamos archivos físicos nuevos para que el origen siga disponible y para evitar colisiones; no usamos REPLACE.

**Qué queremos comprobar.** El destino queda ONLINE; contiene 2 pedidos por 300.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
USE master;
IF DB_ID(N'S15_EJ02') IS NOT NULL
    THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;
RESTORE DATABASE [S15_EJ02]
FROM DISK = N'C:\S15Lab\Backup\S15_full.bak'
WITH FILE = 1, RECOVERY,
 MOVE N'S15_Data' TO N'C:\S15Lab\Data\S15_EJ02.mdf',
 MOVE N'S15_Log' TO N'C:\S15Lab\Data\S15_EJ02_log.ldf',
 STATS = 10;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `USE master;`. `USE` cambia el contexto de esta conexión a master. No crea ni copia información. Usamos master porque es una base del sistema independiente del destino que vamos a crear, restaurar o separar; evitamos que nuestra propia conexión ocupe ese destino.

**Línea 2:** `IF DB_ID(N'S15_EJ02') IS NOT NULL`. `DB_ID(N'S15_EJ02')` pide al motor el identificador numérico de la base visible. Si no existe (o no tenemos visibilidad), devuelve NULL. `IS NOT NULL` hace verdadera la condición si hay un ID: no queremos reutilizar un destino existente. Es un control de nombre, no de existencia de archivos físicos; se requiere visibilidad suficiente y revisar rutas aparte. No elimina ninguna base.

**Línea 3:** `THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;`. THROW genera un error definido por el usuario. 50001 es un número válido para errores personalizados, el texto explica el motivo y 1 es el estado del error (no severidad). Sin TRY/CATCH, termina el lote; SQLCMD con :ON ERROR EXIT impide que continúen lotes posteriores. No basta con imprimir una advertencia porque el comando siguiente podría ejecutarse.

**Línea 4:** `RESTORE DATABASE [S15_EJ02]`. RESTORE DATABASE aplica un respaldo de datos al destino indicado. El full reconstruye la base y sus archivos; si el destino es nuevo no hay que crearlo primero. La copia no altera los pedidos del origen.

**Línea 5:** `FROM DISK = N'C:\S15Lab\Backup\S15_full.bak'`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. La ruta debe coincidir con la preparación; si cambia el archivo, cambia el estado potencialmente recuperable.

**Línea 6:** `WITH FILE = 1, RECOVERY,`. FILE=1 selecciona el primer conjunto de un archivo recién creado. RECOVERY termina la secuencia, revierte transacciones no confirmadas y permite usar la base. No se puede seguir aplicando logs a esta misma secuencia.

**Línea 7:** `MOVE N'S15_Data' TO N'C:\S15Lab\Data\S15_EJ02.mdf',`. MOVE asocia el nombre lógico del archivo que figura en FILELISTONLY con una ruta física nueva. Este MOVE asigna el MDF de datos; evita colisionar con los archivos de S15_Origen. No cambia el nombre lógico ni mueve físicamente el archivo original.

**Línea 8:** `MOVE N'S15_Log' TO N'C:\S15Lab\Data\S15_EJ02_log.ldf',`. MOVE asocia el nombre lógico del archivo que figura en FILELISTONLY con una ruta física nueva. Este MOVE asigna el LDF del registro; es tan necesario como reubicar el MDF cuando las rutas originales están ocupadas. No cambia el nombre lógico ni mueve físicamente el archivo original.

**Línea 9:** `STATS = 10;`. STATS=10 informa avance aproximado cada diez puntos porcentuales. Facilita observar una operación larga; no altera el contenido restaurado ni verifica su integridad.


**Explicación durante la construcción.** USE master evita depender del contexto de la base destino. DB_ID y THROW detienen la operación si el nombre ya existe. RESTORE DATABASE crea S15_EJ02 desde DISK. FILE = 1 elige el primer conjunto del archivo nuevo. Cada MOVE relaciona un nombre lógico del respaldo con una ruta física única. RECOVERY finaliza la recuperación y permite consultas. STATS = 10 informa progreso aproximado.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** El destino queda ONLINE; contiene 2 pedidos por 300.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si aparece un conflicto de archivos o acceso denegado, comprueba las rutas y permisos de la cuenta de servicio. No uses REPLACE ni borres archivos ajenos.

**Puente.** Ahora podemos comprobar el contenido recuperado.

### Paso 02 — Observar el estado de la base

**Situación antes de escribir.** La restauración anterior modificó el estado interno del destino. No sabemos todavía si puede aceptar consultas o nuevos respaldos.

**Por qué esta operación y por qué ahora.** Consultamos el catálogo de la instancia antes de avanzar. Este control evita confundir una base RESTORING con una base ONLINE.

**Qué queremos comprobar.** ONLINE.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
SELECT name, state_desc FROM sys.databases
WHERE name = N'S15_EJ02';
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `SELECT name, state_desc FROM sys.databases`. sys.databases expone el estado de bases visibles. name identifica el destino y state_desc traduce el estado a texto. ONLINE permite consultas normales; RESTORING indica una secuencia aún abierta, no necesariamente un fallo.

**Línea 2:** `WHERE name = N'S15_EJ02';`. WHERE limita la vista de catálogo al nombre exacto de la base de laboratorio. Si no devuelve fila, verifica nombre, instancia y visibilidad. No confundas ausencia de fila con estado RESTORING.


**Explicación durante la construcción.** sys.databases contiene metadatos de las bases visibles. name filtra solo el destino y state_desc expresa el estado en texto.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** ONLINE. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si no aparece la fila, verifica instancia y nombre. Si aparece ONLINE cuando se requiere otro respaldo, no intentes encadenarlo; usa un destino nuevo con NORECOVERY.

**Puente.** El estado observado determina si debemos continuar la secuencia o consultar los datos.

### Paso 03 — Comprobar datos recuperados

**Situación antes de escribir.** La secuencia ha terminado; un mensaje de éxito no demuestra qué pedidos sobrevivieron.

**Por qué esta operación y por qué ahora.** Consultamos el destino y no el origen para contrastar el estado de negocio con la evidencia prevista. El listado permite descubrir qué fila cambió; el agregado resume el efecto.

**Qué queremos comprobar.** 2 pedidos: 100.00 y 200.00; total 300.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
SELECT PedidoID, Importe FROM [S15_EJ02].dbo.Pedidos
ORDER BY PedidoID;
SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total
FROM [S15_EJ02].dbo.Pedidos;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `SELECT PedidoID, Importe FROM [S15_EJ02].dbo.Pedidos`. SELECT recupera solo las columnas necesarias de la tabla del destino indicado por el nombre de tres partes (base.esquema.tabla). Ver cada pedido permite detectar cuál se perdió o cambió; el total por sí solo podría ocultar cambios compensados.

**Línea 2:** `ORDER BY PedidoID;`. ORDER BY PedidoID ordena el resultado para comparar registros de forma estable. No cambia los datos almacenados ni garantiza orden físico en la tabla.

**Línea 3:** `SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total`. COUNT(*) cuenta todas las filas y SUM(Importe) agrega sus importes. AS Cantidad y AS Total nombran las dos medidas. Comparar ambas con el estado de referencia permite validar el punto recuperado; si no hubiera filas, SUM devolvería NULL.

**Línea 4:** `FROM [S15_EJ02].dbo.Pedidos;`. FROM identifica de forma explícita la base y la tabla que se consultan. Esto evita validar accidentalmente S15_Origen cuando queremos comprobar una copia restaurada. dbo es el esquema, no una base adicional.


**Explicación durante la construcción.** PedidoID identifica el pedido; Importe es su valor decimal. ORDER BY hace estable la lectura. COUNT(*) cuenta filas y SUM suma importes; ambos se calculan sobre la copia, sin modificar datos.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** 2 pedidos: 100.00 y 200.00; total 300.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si la base sigue RESTORING, no intentes consultarla. Revisa el orden de respaldos y si corresponde finalizar con RECOVERY. Si el total difiere, revisa el conjunto aplicado.

**Puente.** Con la evidencia de filas y total podemos comparar el destino con otros puntos de recuperación.

## Auditoría y resultado final
ONLINE; 300.00. Comprueba los resultados de los pasos en el orden indicado. No confundas una salida esperada con una ejecución ya realizada.

## Caso límite y corrección
Si se intenta repetir el mismo destino, el guard lo impide. No uses REPLACE.

## Qué debes poder explicar
Justifica el orden de las operaciones y la evidencia que distingue el estado recuperado.

## T02 — Tarea espejo
Restaura el mismo full como S15_T02; verifica la copia y compara con el origen actual.

**Restricción:** no reutilizar ni sobrescribir destinos. **Pista:** conserva la secuencia que acaba de funcionar y modifica únicamente lo solicitado. **Evidencia:** registra salidas, estado o plan de recuperación según corresponda; compara con el objetivo.


# EJ03 — Restaurar full más diferencial

**Objetivo técnico y problema.** Recuperar un estado posterior al full, incorporando el pedido 3 sin aplicar logs. Aprenderemos por qué NORECOVERY debe preceder al diferencial.

**Punto de partida y recursos.** Preparación completa, instancia de laboratorio y archivos S15. Utiliza un destino nuevo cuando el ejemplo crea una copia.

### Paso 01 — Restaurar el respaldo completo en otro destino

**Situación antes de escribir.** El archivo completo existe, pero todavía no existe la base destino. Los nombres lógicos del respaldo son S15_Data y S15_Log.

**Por qué esta operación y por qué ahora.** El respaldo completo es la base de toda secuencia de este laboratorio. Usamos archivos físicos nuevos para que el origen siga disponible y para evitar colisiones; no usamos REPLACE.

**Qué queremos comprobar.** El destino queda RESTORING; todavía no debe consultarse.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
USE master;
IF DB_ID(N'S15_EJ03') IS NOT NULL
    THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;
RESTORE DATABASE [S15_EJ03]
FROM DISK = N'C:\S15Lab\Backup\S15_full.bak'
WITH FILE = 1, NORECOVERY,
 MOVE N'S15_Data' TO N'C:\S15Lab\Data\S15_EJ03.mdf',
 MOVE N'S15_Log' TO N'C:\S15Lab\Data\S15_EJ03_log.ldf',
 STATS = 10;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `USE master;`. `USE` cambia el contexto de esta conexión a master. No crea ni copia información. Usamos master porque es una base del sistema independiente del destino que vamos a crear, restaurar o separar; evitamos que nuestra propia conexión ocupe ese destino.

**Línea 2:** `IF DB_ID(N'S15_EJ03') IS NOT NULL`. `DB_ID(N'S15_EJ03')` pide al motor el identificador numérico de la base visible. Si no existe (o no tenemos visibilidad), devuelve NULL. `IS NOT NULL` hace verdadera la condición si hay un ID: no queremos reutilizar un destino existente. Es un control de nombre, no de existencia de archivos físicos; se requiere visibilidad suficiente y revisar rutas aparte. No elimina ninguna base.

**Línea 3:** `THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;`. THROW genera un error definido por el usuario. 50001 es un número válido para errores personalizados, el texto explica el motivo y 1 es el estado del error (no severidad). Sin TRY/CATCH, termina el lote; SQLCMD con :ON ERROR EXIT impide que continúen lotes posteriores. No basta con imprimir una advertencia porque el comando siguiente podría ejecutarse.

**Línea 4:** `RESTORE DATABASE [S15_EJ03]`. RESTORE DATABASE aplica un respaldo de datos al destino indicado. El full reconstruye la base y sus archivos; si el destino es nuevo no hay que crearlo primero. La copia no altera los pedidos del origen.

**Línea 5:** `FROM DISK = N'C:\S15Lab\Backup\S15_full.bak'`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. La ruta debe coincidir con la preparación; si cambia el archivo, cambia el estado potencialmente recuperable.

**Línea 6:** `WITH FILE = 1, NORECOVERY,`. FILE=1 selecciona el primer conjunto de un archivo recién creado. NORECOVERY deja la base en RESTORING y conserva la posibilidad de aplicar el siguiente respaldo; no es un error ni un estado consultable normalmente.

**Línea 7:** `MOVE N'S15_Data' TO N'C:\S15Lab\Data\S15_EJ03.mdf',`. MOVE asocia el nombre lógico del archivo que figura en FILELISTONLY con una ruta física nueva. Este MOVE asigna el MDF de datos; evita colisionar con los archivos de S15_Origen. No cambia el nombre lógico ni mueve físicamente el archivo original.

**Línea 8:** `MOVE N'S15_Log' TO N'C:\S15Lab\Data\S15_EJ03_log.ldf',`. MOVE asocia el nombre lógico del archivo que figura en FILELISTONLY con una ruta física nueva. Este MOVE asigna el LDF del registro; es tan necesario como reubicar el MDF cuando las rutas originales están ocupadas. No cambia el nombre lógico ni mueve físicamente el archivo original.

**Línea 9:** `STATS = 10;`. STATS=10 informa avance aproximado cada diez puntos porcentuales. Facilita observar una operación larga; no altera el contenido restaurado ni verifica su integridad.


**Explicación durante la construcción.** USE master evita depender del contexto de la base destino. DB_ID y THROW detienen la operación si el nombre ya existe. RESTORE DATABASE crea S15_EJ03 desde DISK. FILE = 1 elige el primer conjunto del archivo nuevo. Cada MOVE relaciona un nombre lógico del respaldo con una ruta física única. NORECOVERY deja la base en RESTORING para aplicar respaldos posteriores. STATS = 10 informa progreso aproximado.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** El destino queda RESTORING; todavía no debe consultarse. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si aparece un conflicto de archivos o acceso denegado, comprueba las rutas y permisos de la cuenta de servicio. No uses REPLACE ni borres archivos ajenos.

**Puente.** Ahora podemos verificar el estado y aplicar el siguiente respaldo compatible.

### Paso 02 — Observar el estado de la base

**Situación antes de escribir.** La restauración anterior modificó el estado interno del destino. No sabemos todavía si puede aceptar consultas o nuevos respaldos.

**Por qué esta operación y por qué ahora.** Consultamos el catálogo de la instancia antes de avanzar. Este control evita confundir una base RESTORING con una base ONLINE.

**Qué queremos comprobar.** RESTORING.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
SELECT name, state_desc FROM sys.databases
WHERE name = N'S15_EJ03';
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `SELECT name, state_desc FROM sys.databases`. sys.databases expone el estado de bases visibles. name identifica el destino y state_desc traduce el estado a texto. ONLINE permite consultas normales; RESTORING indica una secuencia aún abierta, no necesariamente un fallo.

**Línea 2:** `WHERE name = N'S15_EJ03';`. WHERE limita la vista de catálogo al nombre exacto de la base de laboratorio. Si no devuelve fila, verifica nombre, instancia y visibilidad. No confundas ausencia de fila con estado RESTORING.


**Explicación durante la construcción.** sys.databases contiene metadatos de las bases visibles. name filtra solo el destino y state_desc expresa el estado en texto.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** RESTORING. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si no aparece la fila, verifica instancia y nombre. Si aparece ONLINE cuando se requiere otro respaldo, no intentes encadenarlo; usa un destino nuevo con NORECOVERY.

**Puente.** El estado observado determina si debemos continuar la secuencia o consultar los datos.

### Paso 03 — Aplicar el respaldo diferencial compatible

**Situación antes de escribir.** Ya se restauró el respaldo completo base y el destino permanece RESTORING. La copia diferencial contiene los cambios desde ese respaldo.

**Por qué esta operación y por qué ahora.** Aplicamos el diferencial para incorporar el tercer pedido sin reconstruir manualmente transacciones. Debe corresponder a la misma base completa; no es un respaldo autónomo.

**Qué queremos comprobar.** 3 pedidos, total 350.00 si termina ONLINE; de lo contrario sigue RESTORING.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
RESTORE DATABASE [S15_EJ03]
FROM DISK = N'C:\S15Lab\Backup\S15_diff.bak'
WITH FILE = 1, RECOVERY;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `RESTORE DATABASE [S15_EJ03]`. RESTORE DATABASE aplica un respaldo de datos al destino indicado. El diferencial añade cambios acumulados desde su full base compatible; requiere que ese destino siga en RESTORING.

**Línea 2:** `FROM DISK = N'C:\S15Lab\Backup\S15_diff.bak'`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. La ruta debe coincidir con la preparación; si cambia el archivo, cambia el estado potencialmente recuperable.

**Línea 3:** `WITH FILE = 1, RECOVERY;`. FILE=1 selecciona el primer conjunto de un archivo recién creado. RECOVERY termina la secuencia, revierte transacciones no confirmadas y permite usar la base. No se puede seguir aplicando logs a esta misma secuencia.


**Explicación durante la construcción.** RESTORE DATABASE vuelve a apuntar al mismo destino; DISK cambia al archivo diferencial. FILE = 1 selecciona el conjunto. RECOVERY deja el destino operativo. No repetimos MOVE porque los archivos ya fueron ubicados por el full.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** 3 pedidos, total 350.00 si termina ONLINE; de lo contrario sigue RESTORING. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si el motor informa base diferencial incompatible, comprueba DifferentialBaseLSN y el full correcto; no fuerces la restauración.

**Puente.** El diferencial deja un punto más reciente; podemos validar o seguir con registros de transacciones.

### Paso 04 — Comprobar datos recuperados

**Situación antes de escribir.** La secuencia ha terminado; un mensaje de éxito no demuestra qué pedidos sobrevivieron.

**Por qué esta operación y por qué ahora.** Consultamos el destino y no el origen para contrastar el estado de negocio con la evidencia prevista. El listado permite descubrir qué fila cambió; el agregado resume el efecto.

**Qué queremos comprobar.** 3 pedidos, total 350.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
SELECT PedidoID, Importe FROM [S15_EJ03].dbo.Pedidos
ORDER BY PedidoID;
SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total
FROM [S15_EJ03].dbo.Pedidos;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `SELECT PedidoID, Importe FROM [S15_EJ03].dbo.Pedidos`. SELECT recupera solo las columnas necesarias de la tabla del destino indicado por el nombre de tres partes (base.esquema.tabla). Ver cada pedido permite detectar cuál se perdió o cambió; el total por sí solo podría ocultar cambios compensados.

**Línea 2:** `ORDER BY PedidoID;`. ORDER BY PedidoID ordena el resultado para comparar registros de forma estable. No cambia los datos almacenados ni garantiza orden físico en la tabla.

**Línea 3:** `SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total`. COUNT(*) cuenta todas las filas y SUM(Importe) agrega sus importes. AS Cantidad y AS Total nombran las dos medidas. Comparar ambas con el estado de referencia permite validar el punto recuperado; si no hubiera filas, SUM devolvería NULL.

**Línea 4:** `FROM [S15_EJ03].dbo.Pedidos;`. FROM identifica de forma explícita la base y la tabla que se consultan. Esto evita validar accidentalmente S15_Origen cuando queremos comprobar una copia restaurada. dbo es el esquema, no una base adicional.


**Explicación durante la construcción.** PedidoID identifica el pedido; Importe es su valor decimal. ORDER BY hace estable la lectura. COUNT(*) cuenta filas y SUM suma importes; ambos se calculan sobre la copia, sin modificar datos.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** 3 pedidos, total 350.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si la base sigue RESTORING, no intentes consultarla. Revisa el orden de respaldos y si corresponde finalizar con RECOVERY. Si el total difiere, revisa el conjunto aplicado.

**Puente.** Con la evidencia de filas y total podemos comparar el destino con otros puntos de recuperación.

## Auditoría y resultado final
ONLINE; 350.00. Comprueba los resultados de los pasos en el orden indicado. No confundas una salida esperada con una ejecución ya realizada.

## Caso límite y corrección
RECOVERY prematuro cierra la secuencia; reconstruir en un nuevo destino con NORECOVERY.

## Qué debes poder explicar
Justifica el orden de las operaciones y la evidencia que distingue el estado recuperado.

## T03 — Tarea espejo
Crea S15_T03 usando el full y diferencial; conserva el destino RESTORING después del diferencial y finaliza mediante RESTORE DATABASE ... WITH RECOVERY.

**Restricción:** no reutilizar ni sobrescribir destinos. **Pista:** conserva la secuencia que acaba de funcionar y modifica únicamente lo solicitado. **Evidencia:** registra salidas, estado o plan de recuperación según corresponda; compara con el objetivo.


# EJ04 — Aplicar una cadena de registros de transacciones

**Objetivo técnico y problema.** Recuperar todos los cambios registrados, incluidos los no deseados. Entenderemos por qué el log conserva operaciones confirmadas y no selecciona únicamente las convenientes.

**Punto de partida y recursos.** Preparación completa, instancia de laboratorio y archivos S15. Utiliza un destino nuevo cuando el ejemplo crea una copia.

### Paso 01 — Restaurar el respaldo completo en otro destino

**Situación antes de escribir.** El archivo completo existe, pero todavía no existe la base destino. Los nombres lógicos del respaldo son S15_Data y S15_Log.

**Por qué esta operación y por qué ahora.** El respaldo completo es la base de toda secuencia de este laboratorio. Usamos archivos físicos nuevos para que el origen siga disponible y para evitar colisiones; no usamos REPLACE.

**Qué queremos comprobar.** El destino queda RESTORING; todavía no debe consultarse.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
USE master;
IF DB_ID(N'S15_EJ04') IS NOT NULL
    THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;
RESTORE DATABASE [S15_EJ04]
FROM DISK = N'C:\S15Lab\Backup\S15_full.bak'
WITH FILE = 1, NORECOVERY,
 MOVE N'S15_Data' TO N'C:\S15Lab\Data\S15_EJ04.mdf',
 MOVE N'S15_Log' TO N'C:\S15Lab\Data\S15_EJ04_log.ldf',
 STATS = 10;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `USE master;`. `USE` cambia el contexto de esta conexión a master. No crea ni copia información. Usamos master porque es una base del sistema independiente del destino que vamos a crear, restaurar o separar; evitamos que nuestra propia conexión ocupe ese destino.

**Línea 2:** `IF DB_ID(N'S15_EJ04') IS NOT NULL`. `DB_ID(N'S15_EJ04')` pide al motor el identificador numérico de la base visible. Si no existe (o no tenemos visibilidad), devuelve NULL. `IS NOT NULL` hace verdadera la condición si hay un ID: no queremos reutilizar un destino existente. Es un control de nombre, no de existencia de archivos físicos; se requiere visibilidad suficiente y revisar rutas aparte. No elimina ninguna base.

**Línea 3:** `THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;`. THROW genera un error definido por el usuario. 50001 es un número válido para errores personalizados, el texto explica el motivo y 1 es el estado del error (no severidad). Sin TRY/CATCH, termina el lote; SQLCMD con :ON ERROR EXIT impide que continúen lotes posteriores. No basta con imprimir una advertencia porque el comando siguiente podría ejecutarse.

**Línea 4:** `RESTORE DATABASE [S15_EJ04]`. RESTORE DATABASE aplica un respaldo de datos al destino indicado. El full reconstruye la base y sus archivos; si el destino es nuevo no hay que crearlo primero. La copia no altera los pedidos del origen.

**Línea 5:** `FROM DISK = N'C:\S15Lab\Backup\S15_full.bak'`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. La ruta debe coincidir con la preparación; si cambia el archivo, cambia el estado potencialmente recuperable.

**Línea 6:** `WITH FILE = 1, NORECOVERY,`. FILE=1 selecciona el primer conjunto de un archivo recién creado. NORECOVERY deja la base en RESTORING y conserva la posibilidad de aplicar el siguiente respaldo; no es un error ni un estado consultable normalmente.

**Línea 7:** `MOVE N'S15_Data' TO N'C:\S15Lab\Data\S15_EJ04.mdf',`. MOVE asocia el nombre lógico del archivo que figura en FILELISTONLY con una ruta física nueva. Este MOVE asigna el MDF de datos; evita colisionar con los archivos de S15_Origen. No cambia el nombre lógico ni mueve físicamente el archivo original.

**Línea 8:** `MOVE N'S15_Log' TO N'C:\S15Lab\Data\S15_EJ04_log.ldf',`. MOVE asocia el nombre lógico del archivo que figura en FILELISTONLY con una ruta física nueva. Este MOVE asigna el LDF del registro; es tan necesario como reubicar el MDF cuando las rutas originales están ocupadas. No cambia el nombre lógico ni mueve físicamente el archivo original.

**Línea 9:** `STATS = 10;`. STATS=10 informa avance aproximado cada diez puntos porcentuales. Facilita observar una operación larga; no altera el contenido restaurado ni verifica su integridad.


**Explicación durante la construcción.** USE master evita depender del contexto de la base destino. DB_ID y THROW detienen la operación si el nombre ya existe. RESTORE DATABASE crea S15_EJ04 desde DISK. FILE = 1 elige el primer conjunto del archivo nuevo. Cada MOVE relaciona un nombre lógico del respaldo con una ruta física única. NORECOVERY deja la base en RESTORING para aplicar respaldos posteriores. STATS = 10 informa progreso aproximado.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** El destino queda RESTORING; todavía no debe consultarse. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si aparece un conflicto de archivos o acceso denegado, comprueba las rutas y permisos de la cuenta de servicio. No uses REPLACE ni borres archivos ajenos.

**Puente.** Ahora podemos verificar el estado y aplicar el siguiente respaldo compatible.

### Paso 02 — Aplicar el respaldo diferencial compatible

**Situación antes de escribir.** Ya se restauró el respaldo completo base y el destino permanece RESTORING. La copia diferencial contiene los cambios desde ese respaldo.

**Por qué esta operación y por qué ahora.** Aplicamos el diferencial para incorporar el tercer pedido sin reconstruir manualmente transacciones. Debe corresponder a la misma base completa; no es un respaldo autónomo.

**Qué queremos comprobar.** 3 pedidos, total 350.00 si termina ONLINE; de lo contrario sigue RESTORING.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
RESTORE DATABASE [S15_EJ04]
FROM DISK = N'C:\S15Lab\Backup\S15_diff.bak'
WITH FILE = 1, NORECOVERY;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `RESTORE DATABASE [S15_EJ04]`. RESTORE DATABASE aplica un respaldo de datos al destino indicado. El diferencial añade cambios acumulados desde su full base compatible; requiere que ese destino siga en RESTORING.

**Línea 2:** `FROM DISK = N'C:\S15Lab\Backup\S15_diff.bak'`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. La ruta debe coincidir con la preparación; si cambia el archivo, cambia el estado potencialmente recuperable.

**Línea 3:** `WITH FILE = 1, NORECOVERY;`. FILE=1 selecciona el primer conjunto de un archivo recién creado. NORECOVERY deja la base en RESTORING y conserva la posibilidad de aplicar el siguiente respaldo; no es un error ni un estado consultable normalmente.


**Explicación durante la construcción.** RESTORE DATABASE vuelve a apuntar al mismo destino; DISK cambia al archivo diferencial. FILE = 1 selecciona el conjunto. NORECOVERY mantiene abierta la secuencia para los logs. No repetimos MOVE porque los archivos ya fueron ubicados por el full.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** 3 pedidos, total 350.00 si termina ONLINE; de lo contrario sigue RESTORING. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si el motor informa base diferencial incompatible, comprueba DifferentialBaseLSN y el full correcto; no fuerces la restauración.

**Puente.** El diferencial deja un punto más reciente; podemos validar o seguir con registros de transacciones.

### Paso 03 — Aplicar el primer log

**Situación antes de escribir.** El destino está RESTORING y la secuencia anterior aporta el punto inicial requerido. El archivo de log conserva cambios registrados después de ese punto.

**Por qué esta operación y por qué ahora.** RESTORE LOG reproduce los cambios necesarios manteniendo continuidad. Aplicamos el archivo completo para avanzar hasta su límite; no seleccionamos filas individuales.

**Qué queremos comprobar.** RESTORING; punto lógico 425.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
RESTORE LOG [S15_EJ04]
FROM DISK = N'C:\S15Lab\Backup\S15_log1.trn'
WITH FILE = 1, NORECOVERY;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `RESTORE LOG [S15_EJ04]`. RESTORE LOG aplica al destino el tramo del registro seleccionado, siguiendo los LSN (números de secuencia del log). El motor comprueba continuidad; no es posible escoger filas individuales o saltar un tramo requerido. El estado final depende de RECOVERY/NORECOVERY y de STOPAT.

**Línea 2:** `FROM DISK = N'C:\S15Lab\Backup\S15_log1.trn'`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. La ruta debe coincidir con la preparación; si cambia el archivo, cambia el estado potencialmente recuperable.

**Línea 3:** `WITH FILE = 1, NORECOVERY;`. FILE=1 selecciona el primer conjunto de un archivo recién creado. NORECOVERY deja la base en RESTORING y conserva la posibilidad de aplicar el siguiente respaldo; no es un error ni un estado consultable normalmente.


**Explicación durante la construcción.** RESTORE LOG se usa para respaldos de registro, a diferencia de RESTORE DATABASE para full y diferencial. FILE = 1 selecciona el conjunto. NORECOVERY conserva el estado RESTORING para el siguiente log.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** RESTORING; punto lógico 425.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si existe un salto en los LSN o el tiempo no está cubierto, revisa el orden y los archivos. No saltes un log requerido ni cambies el reloj del servidor.

**Puente.** La siguiente comprobación distinguirá entre avanzar por toda la cadena y detenerse antes de un cambio no deseado.

### Paso 04 — Aplicar el segundo log

**Situación antes de escribir.** El destino está RESTORING y la secuencia anterior aporta el punto inicial requerido. El archivo de log conserva cambios registrados después de ese punto.

**Por qué esta operación y por qué ahora.** RESTORE LOG reproduce los cambios necesarios manteniendo continuidad. Aplicamos el archivo completo para avanzar hasta su límite; no seleccionamos filas individuales.

**Qué queremos comprobar.** ONLINE; punto final 330.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
RESTORE LOG [S15_EJ04]
FROM DISK = N'C:\S15Lab\Backup\S15_log2.trn'
WITH FILE = 1, RECOVERY;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `RESTORE LOG [S15_EJ04]`. RESTORE LOG aplica al destino el tramo del registro seleccionado, siguiendo los LSN (números de secuencia del log). El motor comprueba continuidad; no es posible escoger filas individuales o saltar un tramo requerido. El estado final depende de RECOVERY/NORECOVERY y de STOPAT.

**Línea 2:** `FROM DISK = N'C:\S15Lab\Backup\S15_log2.trn'`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. La ruta debe coincidir con la preparación; si cambia el archivo, cambia el estado potencialmente recuperable.

**Línea 3:** `WITH FILE = 1, RECOVERY;`. FILE=1 selecciona el primer conjunto de un archivo recién creado. RECOVERY termina la secuencia, revierte transacciones no confirmadas y permite usar la base. No se puede seguir aplicando logs a esta misma secuencia.


**Explicación durante la construcción.** RESTORE LOG se usa para respaldos de registro, a diferencia de RESTORE DATABASE para full y diferencial. FILE = 1 selecciona el conjunto. RECOVERY termina y revierte transacciones no confirmadas.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** ONLINE; punto final 330.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si existe un salto en los LSN o el tiempo no está cubierto, revisa el orden y los archivos. No saltes un log requerido ni cambies el reloj del servidor.

**Puente.** La siguiente comprobación distinguirá entre avanzar por toda la cadena y detenerse antes de un cambio no deseado.

### Paso 05 — Comprobar datos recuperados

**Situación antes de escribir.** La secuencia ha terminado; un mensaje de éxito no demuestra qué pedidos sobrevivieron.

**Por qué esta operación y por qué ahora.** Consultamos el destino y no el origen para contrastar el estado de negocio con la evidencia prevista. El listado permite descubrir qué fila cambió; el agregado resume el efecto.

**Qué queremos comprobar.** 4 pedidos; pedido 1 vale 0 y pedido 4 vale 80; total 330.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
SELECT PedidoID, Importe FROM [S15_EJ04].dbo.Pedidos
ORDER BY PedidoID;
SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total
FROM [S15_EJ04].dbo.Pedidos;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `SELECT PedidoID, Importe FROM [S15_EJ04].dbo.Pedidos`. SELECT recupera solo las columnas necesarias de la tabla del destino indicado por el nombre de tres partes (base.esquema.tabla). Ver cada pedido permite detectar cuál se perdió o cambió; el total por sí solo podría ocultar cambios compensados.

**Línea 2:** `ORDER BY PedidoID;`. ORDER BY PedidoID ordena el resultado para comparar registros de forma estable. No cambia los datos almacenados ni garantiza orden físico en la tabla.

**Línea 3:** `SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total`. COUNT(*) cuenta todas las filas y SUM(Importe) agrega sus importes. AS Cantidad y AS Total nombran las dos medidas. Comparar ambas con el estado de referencia permite validar el punto recuperado; si no hubiera filas, SUM devolvería NULL.

**Línea 4:** `FROM [S15_EJ04].dbo.Pedidos;`. FROM identifica de forma explícita la base y la tabla que se consultan. Esto evita validar accidentalmente S15_Origen cuando queremos comprobar una copia restaurada. dbo es el esquema, no una base adicional.


**Explicación durante la construcción.** PedidoID identifica el pedido; Importe es su valor decimal. ORDER BY hace estable la lectura. COUNT(*) cuenta filas y SUM suma importes; ambos se calculan sobre la copia, sin modificar datos.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** 4 pedidos; pedido 1 vale 0 y pedido 4 vale 80; total 330.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si la base sigue RESTORING, no intentes consultarla. Revisa el orden de respaldos y si corresponde finalizar con RECOVERY. Si el total difiere, revisa el conjunto aplicado.

**Puente.** Con la evidencia de filas y total podemos comparar el destino con otros puntos de recuperación.

## Auditoría y resultado final
ONLINE; 330.00. Comprueba los resultados de los pasos en el orden indicado. No confundas una salida esperada con una ejecución ya realizada.

## Caso límite y corrección
Omitir un log necesario rompe la continuidad; no cambiar modelo de recuperación ni forzar.

## Qué debes poder explicar
Justifica el orden de las operaciones y la evidencia que distingue el estado recuperado.

## T04 — Tarea espejo
Recupera únicamente hasta el fin del log 1 en S15_T04. Justifica por qué se omite el segundo log.

**Restricción:** no reutilizar ni sobrescribir destinos. **Pista:** conserva la secuencia que acaba de funcionar y modifica únicamente lo solicitado. **Evidencia:** registra salidas, estado o plan de recuperación según corresponda; compara con el objetivo.


# EJ05 — Recuperar a un punto en el tiempo con STOPAT

**Objetivo técnico y problema.** Recuperar el cambio correcto del pedido 4 sin incorporar la modificación incorrecta del pedido 1. La hora registrada por el servidor permite seleccionar el punto deseado.

**Punto de partida y recursos.** Preparación completa, instancia de laboratorio y archivos S15. Utiliza un destino nuevo cuando el ejemplo crea una copia.

### Paso 01 — Restaurar el respaldo completo en otro destino

**Situación antes de escribir.** El archivo completo existe, pero todavía no existe la base destino. Los nombres lógicos del respaldo son S15_Data y S15_Log.

**Por qué esta operación y por qué ahora.** El respaldo completo es la base de toda secuencia de este laboratorio. Usamos archivos físicos nuevos para que el origen siga disponible y para evitar colisiones; no usamos REPLACE.

**Qué queremos comprobar.** El destino queda RESTORING; todavía no debe consultarse.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
USE master;
IF DB_ID(N'S15_EJ05') IS NOT NULL
    THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;
RESTORE DATABASE [S15_EJ05]
FROM DISK = N'C:\S15Lab\Backup\S15_full.bak'
WITH FILE = 1, NORECOVERY,
 MOVE N'S15_Data' TO N'C:\S15Lab\Data\S15_EJ05.mdf',
 MOVE N'S15_Log' TO N'C:\S15Lab\Data\S15_EJ05_log.ldf',
 STATS = 10;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `USE master;`. `USE` cambia el contexto de esta conexión a master. No crea ni copia información. Usamos master porque es una base del sistema independiente del destino que vamos a crear, restaurar o separar; evitamos que nuestra propia conexión ocupe ese destino.

**Línea 2:** `IF DB_ID(N'S15_EJ05') IS NOT NULL`. `DB_ID(N'S15_EJ05')` pide al motor el identificador numérico de la base visible. Si no existe (o no tenemos visibilidad), devuelve NULL. `IS NOT NULL` hace verdadera la condición si hay un ID: no queremos reutilizar un destino existente. Es un control de nombre, no de existencia de archivos físicos; se requiere visibilidad suficiente y revisar rutas aparte. No elimina ninguna base.

**Línea 3:** `THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;`. THROW genera un error definido por el usuario. 50001 es un número válido para errores personalizados, el texto explica el motivo y 1 es el estado del error (no severidad). Sin TRY/CATCH, termina el lote; SQLCMD con :ON ERROR EXIT impide que continúen lotes posteriores. No basta con imprimir una advertencia porque el comando siguiente podría ejecutarse.

**Línea 4:** `RESTORE DATABASE [S15_EJ05]`. RESTORE DATABASE aplica un respaldo de datos al destino indicado. El full reconstruye la base y sus archivos; si el destino es nuevo no hay que crearlo primero. La copia no altera los pedidos del origen.

**Línea 5:** `FROM DISK = N'C:\S15Lab\Backup\S15_full.bak'`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. La ruta debe coincidir con la preparación; si cambia el archivo, cambia el estado potencialmente recuperable.

**Línea 6:** `WITH FILE = 1, NORECOVERY,`. FILE=1 selecciona el primer conjunto de un archivo recién creado. NORECOVERY deja la base en RESTORING y conserva la posibilidad de aplicar el siguiente respaldo; no es un error ni un estado consultable normalmente.

**Línea 7:** `MOVE N'S15_Data' TO N'C:\S15Lab\Data\S15_EJ05.mdf',`. MOVE asocia el nombre lógico del archivo que figura en FILELISTONLY con una ruta física nueva. Este MOVE asigna el MDF de datos; evita colisionar con los archivos de S15_Origen. No cambia el nombre lógico ni mueve físicamente el archivo original.

**Línea 8:** `MOVE N'S15_Log' TO N'C:\S15Lab\Data\S15_EJ05_log.ldf',`. MOVE asocia el nombre lógico del archivo que figura en FILELISTONLY con una ruta física nueva. Este MOVE asigna el LDF del registro; es tan necesario como reubicar el MDF cuando las rutas originales están ocupadas. No cambia el nombre lógico ni mueve físicamente el archivo original.

**Línea 9:** `STATS = 10;`. STATS=10 informa avance aproximado cada diez puntos porcentuales. Facilita observar una operación larga; no altera el contenido restaurado ni verifica su integridad.


**Explicación durante la construcción.** USE master evita depender del contexto de la base destino. DB_ID y THROW detienen la operación si el nombre ya existe. RESTORE DATABASE crea S15_EJ05 desde DISK. FILE = 1 elige el primer conjunto del archivo nuevo. Cada MOVE relaciona un nombre lógico del respaldo con una ruta física única. NORECOVERY deja la base en RESTORING para aplicar respaldos posteriores. STATS = 10 informa progreso aproximado.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** El destino queda RESTORING; todavía no debe consultarse. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si aparece un conflicto de archivos o acceso denegado, comprueba las rutas y permisos de la cuenta de servicio. No uses REPLACE ni borres archivos ajenos.

**Puente.** Ahora podemos verificar el estado y aplicar el siguiente respaldo compatible.

### Paso 02 — Aplicar el respaldo diferencial compatible

**Situación antes de escribir.** Ya se restauró el respaldo completo base y el destino permanece RESTORING. La copia diferencial contiene los cambios desde ese respaldo.

**Por qué esta operación y por qué ahora.** Aplicamos el diferencial para incorporar el tercer pedido sin reconstruir manualmente transacciones. Debe corresponder a la misma base completa; no es un respaldo autónomo.

**Qué queremos comprobar.** 3 pedidos, total 350.00 si termina ONLINE; de lo contrario sigue RESTORING.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
RESTORE DATABASE [S15_EJ05]
FROM DISK = N'C:\S15Lab\Backup\S15_diff.bak'
WITH FILE = 1, NORECOVERY;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `RESTORE DATABASE [S15_EJ05]`. RESTORE DATABASE aplica un respaldo de datos al destino indicado. El diferencial añade cambios acumulados desde su full base compatible; requiere que ese destino siga en RESTORING.

**Línea 2:** `FROM DISK = N'C:\S15Lab\Backup\S15_diff.bak'`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. La ruta debe coincidir con la preparación; si cambia el archivo, cambia el estado potencialmente recuperable.

**Línea 3:** `WITH FILE = 1, NORECOVERY;`. FILE=1 selecciona el primer conjunto de un archivo recién creado. NORECOVERY deja la base en RESTORING y conserva la posibilidad de aplicar el siguiente respaldo; no es un error ni un estado consultable normalmente.


**Explicación durante la construcción.** RESTORE DATABASE vuelve a apuntar al mismo destino; DISK cambia al archivo diferencial. FILE = 1 selecciona el conjunto. NORECOVERY mantiene abierta la secuencia para los logs. No repetimos MOVE porque los archivos ya fueron ubicados por el full.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** 3 pedidos, total 350.00 si termina ONLINE; de lo contrario sigue RESTORING. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si el motor informa base diferencial incompatible, comprueba DifferentialBaseLSN y el full correcto; no fuerces la restauración.

**Puente.** El diferencial deja un punto más reciente; podemos validar o seguir con registros de transacciones.

### Paso 03 — Aplicar el primer log

**Situación antes de escribir.** El destino está RESTORING y la secuencia anterior aporta el punto inicial requerido. El archivo de log conserva cambios registrados después de ese punto.

**Por qué esta operación y por qué ahora.** RESTORE LOG reproduce los cambios necesarios manteniendo continuidad. Aplicamos el archivo completo para avanzar hasta su límite; no seleccionamos filas individuales.

**Qué queremos comprobar.** RESTORING.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
RESTORE LOG [S15_EJ05]
FROM DISK = N'C:\S15Lab\Backup\S15_log1.trn'
WITH FILE = 1, NORECOVERY;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `RESTORE LOG [S15_EJ05]`. RESTORE LOG aplica al destino el tramo del registro seleccionado, siguiendo los LSN (números de secuencia del log). El motor comprueba continuidad; no es posible escoger filas individuales o saltar un tramo requerido. El estado final depende de RECOVERY/NORECOVERY y de STOPAT.

**Línea 2:** `FROM DISK = N'C:\S15Lab\Backup\S15_log1.trn'`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. La ruta debe coincidir con la preparación; si cambia el archivo, cambia el estado potencialmente recuperable.

**Línea 3:** `WITH FILE = 1, NORECOVERY;`. FILE=1 selecciona el primer conjunto de un archivo recién creado. NORECOVERY deja la base en RESTORING y conserva la posibilidad de aplicar el siguiente respaldo; no es un error ni un estado consultable normalmente.


**Explicación durante la construcción.** RESTORE LOG se usa para respaldos de registro, a diferencia de RESTORE DATABASE para full y diferencial. FILE = 1 selecciona el conjunto. NORECOVERY conserva el estado RESTORING para el siguiente log.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** RESTORING. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si existe un salto en los LSN o el tiempo no está cubierto, revisa el orden y los archivos. No saltes un log requerido ni cambies el reloj del servidor.

**Puente.** La siguiente comprobación distinguirá entre avanzar por toda la cadena y detenerse antes de un cambio no deseado.

### Paso 04 — Aplicar el log hasta la hora elegida

**Situación antes de escribir.** El destino está RESTORING y la secuencia anterior aporta el punto inicial requerido. El archivo de log conserva cambios registrados después de ese punto.

**Por qué esta operación y por qué ahora.** RESTORE LOG reproduce los cambios necesarios manteniendo continuidad. STOPAT limita la recuperación a una hora del servidor antes del cambio incorrecto.

**Qué queremos comprobar.** ONLINE; se conserva el pedido 1 por 100 y el pedido 4 por 80.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
DECLARE @momento datetime = (
 SELECT AntesError FROM S15_Origen.dbo.ControlRecuperacion
 WHERE Id = 1);
IF @momento IS NULL THROW 50002, 'Falta hora de control.', 1;
RESTORE LOG [S15_EJ05]
FROM DISK = N'C:\S15Lab\Backup\S15_log2.trn'
WITH FILE = 1, RECOVERY, STOPAT = @momento;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `DECLARE @momento datetime = (`. DECLARE crea una variable local datetime en este lote. El SELECT entre paréntesis obtiene la marca temporal de la base origen. Debe existir exactamente una fila de control. La variable deja de existir al ejecutar GO.

**Línea 2:** `SELECT AntesError FROM S15_Origen.dbo.ControlRecuperacion`. Leemos AntesError de S15_Origen, no del destino RESTORING. Selecciona el instante posterior al cambio correcto y previo al error: resultado previsto 430.00.

**Línea 3:** `WHERE Id = 1);`. WHERE Id=1 restringe la lectura a la fila de control única. Sin la condición podrían devolverse varias filas y fallar la asignación escalar.

**Línea 4:** `IF @momento IS NULL THROW 50002, 'Falta hora de control.', 1;`. La condición IS NULL impide iniciar una recuperación temporal sin una marca válida. THROW 50002 detiene el lote con un mensaje específico; hay que revisar la preparación P11 antes de reintentar. Un valor no NULL no garantiza por sí solo que el instante esté cubierto por los logs.

**Línea 5:** `RESTORE LOG [S15_EJ05]`. RESTORE LOG aplica al destino el tramo del registro seleccionado, siguiendo los LSN (números de secuencia del log). El motor comprueba continuidad; no es posible escoger filas individuales o saltar un tramo requerido. El estado final depende de RECOVERY/NORECOVERY y de STOPAT.

**Línea 6:** `FROM DISK = N'C:\S15Lab\Backup\S15_log2.trn'`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. La ruta debe coincidir con la preparación; si cambia el archivo, cambia el estado potencialmente recuperable.

**Línea 7:** `WITH FILE = 1, RECOVERY, STOPAT = @momento;`. FILE=1 selecciona el primer conjunto de un archivo recién creado. RECOVERY termina la secuencia, revierte transacciones no confirmadas y permite usar la base. No se puede seguir aplicando logs a esta misma secuencia. STOPAT limita la reproducción del log al instante guardado en @momento; no filtra por ID ni deshace una única fila de forma selectiva.


**Explicación durante la construcción.** RESTORE LOG se usa para respaldos de registro, a diferencia de RESTORE DATABASE para full y diferencial. FILE = 1 selecciona el conjunto. La variable @momento toma la hora guardada en el origen; el filtro Id = 1 identifica el control y THROW evita un valor ausente. STOPAT usa esa hora para detener la recuperación. RECOVERY termina y revierte transacciones no confirmadas.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** ONLINE; se conserva el pedido 1 por 100 y el pedido 4 por 80. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si existe un salto en los LSN o el tiempo no está cubierto, revisa el orden y los archivos. No saltes un log requerido ni cambies el reloj del servidor.

**Puente.** La siguiente comprobación distinguirá entre avanzar por toda la cadena y detenerse antes de un cambio no deseado.

### Paso 05 — Comprobar datos recuperados

**Situación antes de escribir.** La secuencia ha terminado; un mensaje de éxito no demuestra qué pedidos sobrevivieron.

**Por qué esta operación y por qué ahora.** Consultamos el destino y no el origen para contrastar el estado de negocio con la evidencia prevista. El listado permite descubrir qué fila cambió; el agregado resume el efecto.

**Qué queremos comprobar.** 4 pedidos, total 430.00. El origen conserva 330.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
SELECT PedidoID, Importe FROM [S15_EJ05].dbo.Pedidos
ORDER BY PedidoID;
SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total
FROM [S15_EJ05].dbo.Pedidos;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `SELECT PedidoID, Importe FROM [S15_EJ05].dbo.Pedidos`. SELECT recupera solo las columnas necesarias de la tabla del destino indicado por el nombre de tres partes (base.esquema.tabla). Ver cada pedido permite detectar cuál se perdió o cambió; el total por sí solo podría ocultar cambios compensados.

**Línea 2:** `ORDER BY PedidoID;`. ORDER BY PedidoID ordena el resultado para comparar registros de forma estable. No cambia los datos almacenados ni garantiza orden físico en la tabla.

**Línea 3:** `SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total`. COUNT(*) cuenta todas las filas y SUM(Importe) agrega sus importes. AS Cantidad y AS Total nombran las dos medidas. Comparar ambas con el estado de referencia permite validar el punto recuperado; si no hubiera filas, SUM devolvería NULL.

**Línea 4:** `FROM [S15_EJ05].dbo.Pedidos;`. FROM identifica de forma explícita la base y la tabla que se consultan. Esto evita validar accidentalmente S15_Origen cuando queremos comprobar una copia restaurada. dbo es el esquema, no una base adicional.


**Explicación durante la construcción.** PedidoID identifica el pedido; Importe es su valor decimal. ORDER BY hace estable la lectura. COUNT(*) cuenta filas y SUM suma importes; ambos se calculan sobre la copia, sin modificar datos.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** 4 pedidos, total 430.00. El origen conserva 330.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si la base sigue RESTORING, no intentes consultarla. Revisa el orden de respaldos y si corresponde finalizar con RECOVERY. Si el total difiere, revisa el conjunto aplicado.

**Puente.** Con la evidencia de filas y total podemos comparar el destino con otros puntos de recuperación.

### Paso 06 — Comprobar datos recuperados

**Situación antes de escribir.** La secuencia ha terminado; un mensaje de éxito no demuestra qué pedidos sobrevivieron.

**Por qué esta operación y por qué ahora.** Consultamos el destino y no el origen para contrastar el estado de negocio con la evidencia prevista. El listado permite descubrir qué fila cambió; el agregado resume el efecto.

**Qué queremos comprobar.** 4 pedidos; total 330.00; contraste con 430.00 recuperados.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
SELECT PedidoID, Importe FROM [S15_Origen].dbo.Pedidos
ORDER BY PedidoID;
SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total
FROM [S15_Origen].dbo.Pedidos;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `SELECT PedidoID, Importe FROM [S15_Origen].dbo.Pedidos`. SELECT recupera solo las columnas necesarias de la tabla del destino indicado por el nombre de tres partes (base.esquema.tabla). Ver cada pedido permite detectar cuál se perdió o cambió; el total por sí solo podría ocultar cambios compensados.

**Línea 2:** `ORDER BY PedidoID;`. ORDER BY PedidoID ordena el resultado para comparar registros de forma estable. No cambia los datos almacenados ni garantiza orden físico en la tabla.

**Línea 3:** `SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total`. COUNT(*) cuenta todas las filas y SUM(Importe) agrega sus importes. AS Cantidad y AS Total nombran las dos medidas. Comparar ambas con el estado de referencia permite validar el punto recuperado; si no hubiera filas, SUM devolvería NULL.

**Línea 4:** `FROM [S15_Origen].dbo.Pedidos;`. FROM identifica de forma explícita la base y la tabla que se consultan. Esto evita validar accidentalmente S15_Origen cuando queremos comprobar una copia restaurada. dbo es el esquema, no una base adicional.


**Explicación durante la construcción.** PedidoID identifica el pedido; Importe es su valor decimal. ORDER BY hace estable la lectura. COUNT(*) cuenta filas y SUM suma importes; ambos se calculan sobre la copia, sin modificar datos.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** 4 pedidos; total 330.00; contraste con 430.00 recuperados. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si la base sigue RESTORING, no intentes consultarla. Revisa el orden de respaldos y si corresponde finalizar con RECOVERY. Si el total difiere, revisa el conjunto aplicado.

**Puente.** Con la evidencia de filas y total podemos comparar el destino con otros puntos de recuperación.

## Auditoría y resultado final
ONLINE; 430.00. Comprueba los resultados de los pasos en el orden indicado. No confundas una salida esperada con una ejecución ya realizada.

## Caso límite y corrección
Si el tiempo excede el último respaldo, puede quedar RESTORING. No uses hora del cliente; revisa las horas del control.

## Qué debes poder explicar
Justifica el orden de las operaciones y la evidencia que distingue el estado recuperado.

## T05 — Tarea espejo
Restaura S15_T05 hasta AntesBueno, una hora anterior al cambio correcto. Predice el importe del pedido 4.

**Restricción:** no reutilizar ni sobrescribir destinos. **Pista:** conserva la secuencia que acaba de funcionar y modifica únicamente lo solicitado. **Evidencia:** registra salidas, estado o plan de recuperación según corresponda; compara con el objetivo.


# EJ06 — Restaurar un archivo BAK mediante SSMS

**Objetivo técnico y problema.** Repetir la restauración completa usando el explorador de objetos. Compararemos el diálogo con las cláusulas SQL aprendidas y verificaremos la copia.

**Punto de partida y recursos.** Preparación completa, instancia de laboratorio y archivos S15. Utiliza un destino nuevo cuando el ejemplo crea una copia.

### Paso 01 — Restaurar mediante el Explorador de objetos

**Situación antes de escribir.** El archivo full está disponible; no existe el destino S15_EJ06.

**Por qué esta operación y por qué ahora.** SSMS permite configurar una restauración mediante diálogo. Elegir Device es útil cuando el respaldo no aparece en el historial de la instancia. Debemos comprobar nombre y rutas antes de iniciar.

**Qué queremos comprobar.** Mensaje de restauración correcta y destino visible.

**Acción exacta.** Realiza la acción descrita a continuación; no ejecutes SQL para este paso.


**Explicación durante la construcción.** En Object Explorer, clic derecho en Databases > Restore Database. En General, Source: Device > ... > Add; elige C:\S15Lab\Backup\S15_full.bak. En Destination escribe S15_EJ06. Selecciona solo el full, posición 1. En Files verifica que Restore As apunte a C:\S15Lab\Data\S15_EJ06.mdf y C:\S15Lab\Data\S15_EJ06_log.ldf; modifica las rutas si es necesario. En Options selecciona RESTORE WITH RECOVERY, no marques Overwrite/REPLACE ni tail-log backup si se ofrece para una base existente; el destino debe ser nuevo. Usa Script para revisar la sentencia generada, si está disponible. Confirma que no apunta al origen y pulsa OK. Refresca Databases.

**Microacciones de SSMS y su razón:**

1. **Databases > Restore Database:** abre el asistente de restauración del motor, sin crear antes una base vacía.
2. **Source / Device / Add:** indica el medio físico, en vez de depender del historial de msdb. Un historial vacío no demuestra que no exista un archivo.
3. **Backup sets:** selecciona el full de posición 1; es el estado de dos pedidos y total 300.00.
4. **Destination:** escribe `S15_EJ06`; cambiar solo el nombre de la base no garantiza que las rutas físicas sean distintas.
5. **Files / Restore As:** revisa ambos destinos MDF y LDF; equivalen a las dos cláusulas MOVE.
6. **Options / RECOVERY:** deja la base disponible porque no aplicaremos otro respaldo. No selecciones REPLACE: el laboratorio no necesita sobrescribir nada.
7. **Script:** si está disponible, revisa RESTORE DATABASE, FROM DISK, FILE, MOVE y RECOVERY antes de confirmar. La interfaz construye SQL para el mismo motor.
8. **OK y Refresh:** ejecuta y actualiza el árbol. El mensaje de éxito confirma la operación, pero los SELECT posteriores confirman el estado y el contenido.


**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** Mensaje de restauración correcta y destino visible. Registra la pantalla o el plan escrito como evidencia.

**Si falla.** Si aparece No backupset selected to be restored, selecciona Device y el archivo correcto. El mensaje no prueba que no exista ningún backup. Si la interfaz difiere, localiza las opciones equivalentes sin confirmar hasta revisar las rutas.

**Puente.** La interfaz genera una operación del mismo motor; la comprobación SQL confirma el estado real.

### Paso 02 — Observar el estado de la base

**Situación antes de escribir.** La restauración anterior modificó el estado interno del destino. No sabemos todavía si puede aceptar consultas o nuevos respaldos.

**Por qué esta operación y por qué ahora.** Consultamos el catálogo de la instancia antes de avanzar. Este control evita confundir una base RESTORING con una base ONLINE.

**Qué queremos comprobar.** ONLINE.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
SELECT name, state_desc FROM sys.databases
WHERE name = N'S15_EJ06';
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `SELECT name, state_desc FROM sys.databases`. sys.databases expone el estado de bases visibles. name identifica el destino y state_desc traduce el estado a texto. ONLINE permite consultas normales; RESTORING indica una secuencia aún abierta, no necesariamente un fallo.

**Línea 2:** `WHERE name = N'S15_EJ06';`. WHERE limita la vista de catálogo al nombre exacto de la base de laboratorio. Si no devuelve fila, verifica nombre, instancia y visibilidad. No confundas ausencia de fila con estado RESTORING.


**Explicación durante la construcción.** sys.databases contiene metadatos de las bases visibles. name filtra solo el destino y state_desc expresa el estado en texto.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** ONLINE. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si no aparece la fila, verifica instancia y nombre. Si aparece ONLINE cuando se requiere otro respaldo, no intentes encadenarlo; usa un destino nuevo con NORECOVERY.

**Puente.** El estado observado determina si debemos continuar la secuencia o consultar los datos.

### Paso 03 — Comprobar datos recuperados

**Situación antes de escribir.** La secuencia ha terminado; un mensaje de éxito no demuestra qué pedidos sobrevivieron.

**Por qué esta operación y por qué ahora.** Consultamos el destino y no el origen para contrastar el estado de negocio con la evidencia prevista. El listado permite descubrir qué fila cambió; el agregado resume el efecto.

**Qué queremos comprobar.** 2 pedidos, 300.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
SELECT PedidoID, Importe FROM [S15_EJ06].dbo.Pedidos
ORDER BY PedidoID;
SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total
FROM [S15_EJ06].dbo.Pedidos;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `SELECT PedidoID, Importe FROM [S15_EJ06].dbo.Pedidos`. SELECT recupera solo las columnas necesarias de la tabla del destino indicado por el nombre de tres partes (base.esquema.tabla). Ver cada pedido permite detectar cuál se perdió o cambió; el total por sí solo podría ocultar cambios compensados.

**Línea 2:** `ORDER BY PedidoID;`. ORDER BY PedidoID ordena el resultado para comparar registros de forma estable. No cambia los datos almacenados ni garantiza orden físico en la tabla.

**Línea 3:** `SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total`. COUNT(*) cuenta todas las filas y SUM(Importe) agrega sus importes. AS Cantidad y AS Total nombran las dos medidas. Comparar ambas con el estado de referencia permite validar el punto recuperado; si no hubiera filas, SUM devolvería NULL.

**Línea 4:** `FROM [S15_EJ06].dbo.Pedidos;`. FROM identifica de forma explícita la base y la tabla que se consultan. Esto evita validar accidentalmente S15_Origen cuando queremos comprobar una copia restaurada. dbo es el esquema, no una base adicional.


**Explicación durante la construcción.** PedidoID identifica el pedido; Importe es su valor decimal. ORDER BY hace estable la lectura. COUNT(*) cuenta filas y SUM suma importes; ambos se calculan sobre la copia, sin modificar datos.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** 2 pedidos, 300.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si la base sigue RESTORING, no intentes consultarla. Revisa el orden de respaldos y si corresponde finalizar con RECOVERY. Si el total difiere, revisa el conjunto aplicado.

**Puente.** Con la evidencia de filas y total podemos comparar el destino con otros puntos de recuperación.

## Auditoría y resultado final
ONLINE; 300.00. Comprueba los resultados de los pasos en el orden indicado. No confundas una salida esperada con una ejecución ya realizada.

## Caso límite y corrección
No backupset selected: seleccionar archivo mediante Device; no marcar REPLACE.

## Qué debes poder explicar
Justifica el orden de las operaciones y la evidencia que distingue el estado recuperado.

## T06 — Tarea espejo
Realiza la misma restauración con SSMS como S15_T06; captura General, Files y el resultado SQL.

**Restricción:** no reutilizar ni sobrescribir destinos. **Pista:** conserva la secuencia que acaba de funcionar y modifica únicamente lo solicitado. **Evidencia:** registra salidas, estado o plan de recuperación según corresponda; compara con el objetivo.


# EJ07 — Analizar restauración de archivos y grupos

**Objetivo técnico y problema.** Identificar la estructura física del laboratorio y diseñar un plan de recuperación parcial para una arquitectura con varios grupos. Es un ejercicio de diagnóstico y simulación, no una restauración parcial real.

**Punto de partida y recursos.** Preparación completa, instancia de laboratorio y archivos S15. EJ02 debe estar disponible para la tarea.

### Paso 01 — Identificar archivos y grupos de archivos

**Situación antes de escribir.** La base está ONLINE. Antes de decidir una recuperación parcial necesitamos conocer qué archivos y grupos existen.

**Por qué esta operación y por qué ahora.** Consultar el catálogo permite distinguir archivo físico de agrupación lógica. Restaurar un archivo no equivale a restaurar una tabla ni a aplicar un log aislado.

**Qué queremos comprobar.** S15_Data pertenece a PRIMARY; S15_Log tiene Grupo NULL.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
USE [S15_Origen];
SELECT f.name AS ArchivoLogico, f.type_desc,
 g.name AS Grupo, f.physical_name
FROM sys.database_files AS f
LEFT JOIN sys.filegroups AS g
 ON f.data_space_id = g.data_space_id;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `USE [S15_Origen];`. `USE` cambia el contexto de esta conexión a [S15_Origen]. No crea ni copia información. Las instrucciones sin nombre de base explícito y las vistas de catálogo de base se resolverán aquí. Si se omite, podríamos consultar o crear objetos en otra base.

**Línea 2:** `SELECT f.name AS ArchivoLogico, f.type_desc,`. Seleccionamos el nombre lógico del archivo y su tipo. f es un alias de sys.database_files; type_desc distingue ROWS (datos) de LOG (registro).

**Línea 3:** `g.name AS Grupo, f.physical_name`. g.name identifica el grupo de archivos y physical_name muestra la ruta real. El grupo organiza archivos de datos; el log no pertenece a un grupo de datos.

**Línea 4:** `FROM sys.database_files AS f`. sys.database_files devuelve archivos de la base del contexto USE, no de todas las bases. El alias f simplifica las referencias a sus columnas.

**Línea 5:** `LEFT JOIN sys.filegroups AS g`. LEFT JOIN mantiene todos los archivos, incluso el log sin grupo asociado. INNER JOIN ocultaría ese archivo y perderíamos una evidencia importante.

**Línea 6:** `ON f.data_space_id = g.data_space_id;`. ON relaciona los identificadores de espacio de datos de ambos catálogos. El grupo del log aparece NULL porque no tiene correspondencia; no indica corrupción.


**Explicación durante la construcción.** sys.database_files describe los archivos de la base actual. sys.filegroups describe grupos de datos. LEFT JOIN conserva el archivo del log, que no pertenece a un grupo de datos. data_space_id vincula ambos catálogos.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** S15_Data pertenece a PRIMARY; S15_Log tiene Grupo NULL. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** No confundas LOG con un grupo de archivos. Si consultas otra base, los nombres pueden diferir.

**Puente.** Con el mapa identificado podemos decidir si una recuperación parcial tiene sentido.

### Paso 02 — Diseñar una recuperación por grupo de archivos

**Situación antes de escribir.** Caso simulado: una BD comercial grande tiene PRIMARY y FG_Historico de lectura/escritura. Existe un respaldo del grupo a las 08:00, un log de 08:00–09:00 y otro de 09:00–10:00. Se necesita recuperar FG_Historico a las 10:00.

**Por qué esta operación y por qué ahora.** La modalidad de archivos/grupos reduce el alcance de restauración cuando la arquitectura y los respaldos lo permiten. No es apropiada para este laboratorio de un solo grupo; simulamos el plan sin dañar archivos.

**Qué queremos comprobar.** Plan justificado que conserva coherencia hasta las 10:00; no hay cambios en la instancia.

**Acción exacta.** Realiza la acción descrita a continuación; no ejecutes SQL para este paso.


**Explicación durante la construcción.** Plan: confirmar respaldo del grupo correcto, modelo FULL y cadena de log continua; comprobar si hace falta respaldo de cola; restaurar FG_Historico con NORECOVERY en un entorno autorizado, aplicar los logs requeridos en orden y finalizar con RECOVERY. La edición y el escenario determinan si la restauración es online u offline. No ejecutamos comandos de restauración parcial porque el caso no tiene esos archivos reales.

**Decisiones del plan parcial:** primero identifica el grupo afectado y sus archivos: un grupo puede contener varias tablas y no equivale a una tabla. Luego identifica el respaldo de ese grupo y los tramos del log necesarios para alcanzar un punto coherente; un respaldo de cola solo se considera si el escenario y el estado del log lo permiten. NORECOVERY conserva la posibilidad de aplicar respaldos adicionales. RECOVERY termina la secuencia cuando se han satisfecho los requisitos de consistencia. La edición y el escenario determinan la disponibilidad durante el proceso. Aquí solo se diseña el plan: FG_Historico no existe en S15_Origen y no debe ejecutarse un RESTORE FILEGROUP contra esta base.


**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** Plan justificado que conserva coherencia hasta las 10:00; no hay cambios en la instancia. Registra la pantalla o el plan escrito como evidencia.

**Si falla.** Si falta el log 09:00–10:00 no puedes prometer recuperar hasta las 10:00. Verifica respaldos alternativos y alcance.

**Puente.** La modalidad parcial queda diferenciada de recuperar toda una base o adjuntar archivos.

## Auditoría y resultado final
Mapa de archivos y plan escrito. Comprueba los resultados de los pasos en el orden indicado. No confundas una salida esperada con una ejecución ya realizada.

## Caso límite y corrección
Caso simulado; no se induce daño en archivos ni se ejecuta restauración parcial.

## Qué debes poder explicar
Justifica el orden de las operaciones y la evidencia que distingue el estado recuperado.

## T07 — Tarea espejo
Consulta S15_EJ02 y resuelve el caso simulado si falta el primer log de 08:00–09:00. Indica qué evidencia falta y si puedes garantizar el objetivo.

**Restricción:** no reutilizar ni sobrescribir destinos. **Pista:** conserva la secuencia que acaba de funcionar y modifica únicamente lo solicitado. **Evidencia:** registra salidas, estado o plan de recuperación según corresponda; compara con el objetivo.


# EJ08 — Separar y adjuntar una copia de laboratorio

**Objetivo técnico y problema.** Distinguir RESTORE desde un BAK de ATTACH desde archivos MDF/LDF coherentes. Primero crearemos una copia exclusiva, luego la separaremos limpiamente y finalmente la adjuntaremos con otro nombre.

**Punto de partida y recursos.** Preparación completa, instancia de laboratorio y archivos S15. Utiliza un destino nuevo cuando el ejemplo crea una copia.

### Paso 01 — Restaurar el respaldo completo en otro destino

**Situación antes de escribir.** El archivo completo existe, pero todavía no existe la base destino. Los nombres lógicos del respaldo son S15_Data y S15_Log.

**Por qué esta operación y por qué ahora.** El respaldo completo es la base de toda secuencia de este laboratorio. Usamos archivos físicos nuevos para que el origen siga disponible y para evitar colisiones; no usamos REPLACE.

**Qué queremos comprobar.** El destino queda ONLINE; contiene 2 pedidos por 300.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
USE master;
IF DB_ID(N'S15_EJ08_Pre') IS NOT NULL
    THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;
RESTORE DATABASE [S15_EJ08_Pre]
FROM DISK = N'C:\S15Lab\Backup\S15_full.bak'
WITH FILE = 1, RECOVERY,
 MOVE N'S15_Data' TO N'C:\S15Lab\Data\S15_EJ08_Pre.mdf',
 MOVE N'S15_Log' TO N'C:\S15Lab\Data\S15_EJ08_Pre_log.ldf',
 STATS = 10;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `USE master;`. `USE` cambia el contexto de esta conexión a master. No crea ni copia información. Usamos master porque es una base del sistema independiente del destino que vamos a crear, restaurar o separar; evitamos que nuestra propia conexión ocupe ese destino.

**Línea 2:** `IF DB_ID(N'S15_EJ08_Pre') IS NOT NULL`. `DB_ID(N'S15_EJ08_Pre')` pide al motor el identificador numérico de la base visible. Si no existe (o no tenemos visibilidad), devuelve NULL. `IS NOT NULL` hace verdadera la condición si hay un ID: no queremos reutilizar un destino existente. Es un control de nombre, no de existencia de archivos físicos; se requiere visibilidad suficiente y revisar rutas aparte. No elimina ninguna base.

**Línea 3:** `THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;`. THROW genera un error definido por el usuario. 50001 es un número válido para errores personalizados, el texto explica el motivo y 1 es el estado del error (no severidad). Sin TRY/CATCH, termina el lote; SQLCMD con :ON ERROR EXIT impide que continúen lotes posteriores. No basta con imprimir una advertencia porque el comando siguiente podría ejecutarse.

**Línea 4:** `RESTORE DATABASE [S15_EJ08_Pre]`. RESTORE DATABASE aplica un respaldo de datos al destino indicado. El full reconstruye la base y sus archivos; si el destino es nuevo no hay que crearlo primero. La copia no altera los pedidos del origen.

**Línea 5:** `FROM DISK = N'C:\S15Lab\Backup\S15_full.bak'`. FROM DISK señala el archivo de respaldo que el motor debe leer en el servidor. La ruta debe coincidir con la preparación; si cambia el archivo, cambia el estado potencialmente recuperable.

**Línea 6:** `WITH FILE = 1, RECOVERY,`. FILE=1 selecciona el primer conjunto de un archivo recién creado. RECOVERY termina la secuencia, revierte transacciones no confirmadas y permite usar la base. No se puede seguir aplicando logs a esta misma secuencia.

**Línea 7:** `MOVE N'S15_Data' TO N'C:\S15Lab\Data\S15_EJ08_Pre.mdf',`. MOVE asocia el nombre lógico del archivo que figura en FILELISTONLY con una ruta física nueva. Este MOVE asigna el MDF de datos; evita colisionar con los archivos de S15_Origen. No cambia el nombre lógico ni mueve físicamente el archivo original.

**Línea 8:** `MOVE N'S15_Log' TO N'C:\S15Lab\Data\S15_EJ08_Pre_log.ldf',`. MOVE asocia el nombre lógico del archivo que figura en FILELISTONLY con una ruta física nueva. Este MOVE asigna el LDF del registro; es tan necesario como reubicar el MDF cuando las rutas originales están ocupadas. No cambia el nombre lógico ni mueve físicamente el archivo original.

**Línea 9:** `STATS = 10;`. STATS=10 informa avance aproximado cada diez puntos porcentuales. Facilita observar una operación larga; no altera el contenido restaurado ni verifica su integridad.


**Explicación durante la construcción.** USE master evita depender del contexto de la base destino. DB_ID y THROW detienen la operación si el nombre ya existe. RESTORE DATABASE crea S15_EJ08_Pre desde DISK. FILE = 1 elige el primer conjunto del archivo nuevo. Cada MOVE relaciona un nombre lógico del respaldo con una ruta física única. RECOVERY finaliza la recuperación y permite consultas. STATS = 10 informa progreso aproximado.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** El destino queda ONLINE; contiene 2 pedidos por 300.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si aparece un conflicto de archivos o acceso denegado, comprueba las rutas y permisos de la cuenta de servicio. No uses REPLACE ni borres archivos ajenos.

**Puente.** Ahora podemos comprobar el contenido recuperado.

### Paso 02 — Separar la copia de laboratorio

**Situación antes de escribir.** Existe una copia independiente que está ONLINE y no es necesaria para otros ejercicios.

**Por qué esta operación y por qué ahora.** ATTACH utiliza archivos de datos y log existentes, no un BAK. Para disponer de archivos coherentes, separamos limpiamente una copia exclusiva y conservamos ambos archivos.

**Qué queremos comprobar.** La copia deja de aparecer en Databases tras Refresh; MDF y LDF permanecen en Data.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
USE master;
EXEC sys.sp_detach_db @dbname = N'S15_EJ08_Pre';
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `USE master;`. `USE` cambia el contexto de esta conexión a master. No crea ni copia información. Usamos master porque es una base del sistema independiente del destino que vamos a crear, restaurar o separar; evitamos que nuestra propia conexión ocupe ese destino.

**Línea 2:** `EXEC sys.sp_detach_db @dbname = N'S15_EJ08_Pre';`. EXEC invoca el procedimiento de sistema sp_detach_db. @dbname identifica exclusivamente la copia Pre. La separación elimina su registro en la instancia, no sus archivos MDF/LDF. Debe estar sin conexiones activas; no fuerces desconexiones ajenas. Después se reutilizan esos archivos con FOR ATTACH.


**Explicación durante la construcción.** sp_detach_db separa la base de la instancia sin eliminar sus archivos. @dbname identifica únicamente la copia dedicada. Cierra antes las ventanas y conexiones que usen esa copia; no uses terminación forzada de sesiones.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** La copia deja de aparecer en Databases tras Refresh; MDF y LDF permanecen en Data. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si hay conexiones activas, cierra solo tus ventanas de la copia; no fuerces desconexiones ajenas.

**Puente.** Ahora podemos adjuntar exactamente los archivos coherentes que acabamos de separar.

### Paso 03 — Adjuntar los archivos a la instancia

**Situación antes de escribir.** La copia está separada y sus archivos físicos existen. No hay ninguna base con el nombre destino.

**Por qué esta operación y por qué ahora.** CREATE DATABASE FOR ATTACH registra los archivos existentes. A diferencia de RESTORE, no lee un respaldo ni reproduce una cadena de logs desde archivos .trn.

**Qué queremos comprobar.** Destino adjuntado y ONLINE, con 2 pedidos.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
USE master;
IF DB_ID(N'S15_EJ08') IS NOT NULL
    THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;
CREATE DATABASE [S15_EJ08] ON
 (FILENAME = N'C:\S15Lab\Data\S15_EJ08_Pre.mdf'),
 (FILENAME = N'C:\S15Lab\Data\S15_EJ08_Pre_log.ldf')
FOR ATTACH;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `USE master;`. `USE` cambia el contexto de esta conexión a master. No crea ni copia información. Usamos master porque es una base del sistema independiente del destino que vamos a crear, restaurar o separar; evitamos que nuestra propia conexión ocupe ese destino.

**Línea 2:** `IF DB_ID(N'S15_EJ08') IS NOT NULL`. `DB_ID(N'S15_EJ08')` pide al motor el identificador numérico de la base visible. Si no existe (o no tenemos visibilidad), devuelve NULL. `IS NOT NULL` hace verdadera la condición si hay un ID: no queremos reutilizar un destino existente. Es un control de nombre, no de existencia de archivos físicos; se requiere visibilidad suficiente y revisar rutas aparte. No elimina ninguna base.

**Línea 3:** `THROW 50001, 'Destino existente: detener y elegir otro nombre.', 1;`. THROW genera un error definido por el usuario. 50001 es un número válido para errores personalizados, el texto explica el motivo y 1 es el estado del error (no severidad). Sin TRY/CATCH, termina el lote; SQLCMD con :ON ERROR EXIT impide que continúen lotes posteriores. No basta con imprimir una advertencia porque el comando siguiente podría ejecutarse.

**Línea 4:** `CREATE DATABASE [S15_EJ08] ON`. CREATE DATABASE registra [S15_EJ08] en la instancia. Con FOR ATTACH registra archivos existentes; no genera un respaldo ni reconstruye desde BAK.

**Línea 5:** `(FILENAME = N'C:\S15Lab\Data\S15_EJ08_Pre.mdf'),`. FILENAME señala la ruta física N'C:\S15Lab\Data\S15_EJ08_Pre.mdf'),. Debe apuntar a un archivo existente, coherente y accesible para el servicio; ATTACH no debe apuntar a un BAK.

**Línea 6:** `(FILENAME = N'C:\S15Lab\Data\S15_EJ08_Pre_log.ldf')`. FILENAME señala la ruta física N'C:\S15Lab\Data\S15_EJ08_Pre_log.ldf'). Debe apuntar a un archivo existente, coherente y accesible para el servicio; ATTACH no debe apuntar a un BAK.

**Línea 7:** `FOR ATTACH;`. FOR ATTACH cambia el significado de CREATE DATABASE: conecta archivos de datos y registro ya existentes. No se ejecuta RESTORE ni se puede elegir STOPAT. Deben provenir de una separación limpia y compatible con la versión del motor.


**Explicación durante la construcción.** ON enumera los archivos físicos existentes y FOR ATTACH indica que no se crearán archivos vacíos. El nombre de la base puede cambiar, pero los nombres de archivos físicos y lógicos pueden conservarse.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** Destino adjuntado y ONLINE, con 2 pedidos. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si falta un archivo o está en uso, no reconstruyas el log ni copies archivos activos. Recupera el par coherente de laboratorio y revisa permisos.

**Puente.** Validamos datos y diferenciamos la operación de restaurar un respaldo.

### Paso 04 — Comprobar datos recuperados

**Situación antes de escribir.** La secuencia ha terminado; un mensaje de éxito no demuestra qué pedidos sobrevivieron.

**Por qué esta operación y por qué ahora.** Consultamos el destino y no el origen para contrastar el estado de negocio con la evidencia prevista. El listado permite descubrir qué fila cambió; el agregado resume el efecto.

**Qué queremos comprobar.** 2 pedidos, total 300.00.

**Acción exacta.** En SSMS, selecciona y ejecuta solamente este bloque completo; si falla, detente.

```sql
SELECT PedidoID, Importe FROM [S15_EJ08].dbo.Pedidos
ORDER BY PedidoID;
SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total
FROM [S15_EJ08].dbo.Pedidos;
```

**Desglose instrucción por instrucción — qué escribimos, por qué y qué cambia.**

**Línea 1:** `SELECT PedidoID, Importe FROM [S15_EJ08].dbo.Pedidos`. SELECT recupera solo las columnas necesarias de la tabla del destino indicado por el nombre de tres partes (base.esquema.tabla). Ver cada pedido permite detectar cuál se perdió o cambió; el total por sí solo podría ocultar cambios compensados.

**Línea 2:** `ORDER BY PedidoID;`. ORDER BY PedidoID ordena el resultado para comparar registros de forma estable. No cambia los datos almacenados ni garantiza orden físico en la tabla.

**Línea 3:** `SELECT COUNT(*) AS Cantidad, SUM(Importe) AS Total`. COUNT(*) cuenta todas las filas y SUM(Importe) agrega sus importes. AS Cantidad y AS Total nombran las dos medidas. Comparar ambas con el estado de referencia permite validar el punto recuperado; si no hubiera filas, SUM devolvería NULL.

**Línea 4:** `FROM [S15_EJ08].dbo.Pedidos;`. FROM identifica de forma explícita la base y la tabla que se consultan. Esto evita validar accidentalmente S15_Origen cuando queremos comprobar una copia restaurada. dbo es el esquema, no una base adicional.


**Explicación durante la construcción.** PedidoID identifica el pedido; Importe es su valor decimal. ORDER BY hace estable la lectura. COUNT(*) cuenta filas y SUM suma importes; ambos se calculan sobre la copia, sin modificar datos.

**Antes de ejecutar, predice.** ¿Qué evidencia debería aparecer y qué cambiará? Anota tu predicción antes de contrastarla con el resultado de referencia.

**Observación, interpretación y control.** 2 pedidos, total 300.00. Contrasta esta evidencia con la salida de SSMS y no avances si difiere.

**Si falla.** Si la base sigue RESTORING, no intentes consultarla. Revisa el orden de respaldos y si corresponde finalizar con RECOVERY. Si el total difiere, revisa el conjunto aplicado.

**Puente.** Con la evidencia de filas y total podemos comparar el destino con otros puntos de recuperación.

## Auditoría y resultado final
ONLINE; 300.00. Comprueba los resultados de los pasos en el orden indicado. No confundas una salida esperada con una ejecución ya realizada.

## Caso límite y corrección
No adjuntar archivos activos ni archivos desconocidos; no copiar MDF/LDF mientras la base está en uso.

## Qué debes poder explicar
Justifica el orden de las operaciones y la evidencia que distingue el estado recuperado.

## T08 — Tarea espejo
Crea S15_T08_Pre, separa únicamente esa copia y adjúntala como S15_T08. En SSMS ubica la alternativa Databases > Attach sin ejecutar una segunda vez.

**Restricción:** no reutilizar ni sobrescribir destinos. **Pista:** conserva la secuencia que acaba de funcionar y modifica únicamente lo solicitado. **Evidencia:** registra salidas, estado o plan de recuperación según corresponda; compara con el objetivo.


## Cierre de sesión
En esta sesión comprobamos que una copia de seguridad y una restauración tienen responsabilidades diferentes. El respaldo conserva información que podremos utilizar más adelante; la restauración permite recuperar una base de datos en un estado coherente, siempre que los conjuntos seleccionados y su secuencia sean compatibles. Observamos cómo el mismo origen puede producir copias con dos, tres o cuatro pedidos, y cómo el importe total cambia según el respaldo aplicado. No fue suficiente ver un mensaje de éxito: contrastamos el contenido de cada destino y aprendimos a interpretar el estado RESTORING frente a ONLINE. También distinguimos el punto de recuperación que incorpora todos los cambios del punto anterior a una modificación incorrecta. El uso de SSMS nos permitió entender que la interfaz gráfica configura las mismas decisiones técnicas: origen, destino, archivos físicos y recuperación final. Revisamos los grupos de archivos mediante una simulación de diagnóstico, y comprobamos la diferencia entre restaurar un respaldo y adjuntar archivos físicos coherentes. Debes repasar especialmente la compatibilidad del diferencial, la continuidad del log y el momento adecuado para finalizar con RECOVERY. Para aplicar estos conocimientos en nuevos casos, explica primero qué estado necesitas recuperar y después qué evidencias utilizarás para demostrarlo. Lideratec Academy ofrece recursos complementarios en https://lideratecacademy.com/blog/ y https://www.youtube.com/@LideratecAcademy. El laboratorio descargable es una ayuda opcional: esta guía contiene los pasos necesarios para reproducirlos.
