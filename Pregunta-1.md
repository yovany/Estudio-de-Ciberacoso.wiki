### Script de transformación para la Pregunta 1

```SQL
CREATE TABLE P1
AS
select
	ID_ENCUESTA,
	'¿Usted realiza alguna medida de seguridad para proteger su computadora, tablet, celular o cuentas de internet?' as P1,
	case		
		when P1=1 then 'Si'
		when P1=2 then 'No'
	end P1_R
from tbl_mociba2020;
```