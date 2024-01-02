Descripcion del tipo de dato de las tablas

SELECT COLUMN_NAME, DATA_TYPE 
FROM INFORMATION_SCHEMA.COLUMNS 
WHERE TABLE_NAME = '[Nombre_tabla]';

Eliminar los log
____________________________

ALTER DATABASE BDFONDO_OLAP2018
SET RECOVERY SIMPLE;
GO
-- Reducimos el log de transacciones a  1 MB.
DBCC SHRINKFILE(BDFONDO_OLAP2018_Final_log, 1);
GO
-- Cambiamos nuevamente el modelo de recuperación a Completo.
ALTER DATABASE BDFONDO_OLAP2018
SET RECOVERY FULL;
GO


![image](https://github.com/arangurenalonso/SQL_learning/assets/69709834/8f91d0a0-c938-41ed-8ea4-de7e7ecc8f6d)







