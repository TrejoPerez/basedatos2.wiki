Welcome to the basedatos2 wiki!
<pre>
<code>
-- set serveroutput ON=Inicia los servicios de PL SQL
set serveroutput on;
CREATE OR REPLACE PROCEDURE suma(v1 IN INTEGER,v2 IN INTEGER)
AS
--AS=Marca el inicio del programa
--Aqui van las variables
BEGIN
--DBMS_OUTPUT.PUT_LINE('La suma es: ');
--Aqui se invoca al procedimiento creado
imprimir('La suma es: ');
DBMS_OUTPUT.PUT_LINE(v1+v2);
END;
/
set serveroutput on;
--Prueba de procedimiento con bloque sql
BEGIN
suma(1,2);
END;
/
--EJERCICIO: Crear um procedimiento que sobreescriba la funcionalidad de 
-- DBMS_OUTPUT.PUT_LINE Y PROBARLO

CREATE OR REPLACE PROCEDURE imprimir(VALOR IN VARCHAR2)
AS
BEGIN
DBMS_OUTPUT.PUT_LINE(VALOR);
END;
/
</code>
</pre>
