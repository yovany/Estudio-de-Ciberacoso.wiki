### Script de transformación para la Pregunta 3
```SQL
CREATE TABLE P3
as
select
	ID_ENCUESTA,
	'En el último año, esto es, de julio de 2018 a la fecha, ¿ha recibido correo basura (spam) o virus para dañar sus equipos o información?' as P3,
	case		
		when P3=1 then 'Si'
		when P3=2 then 'No'
		when P3=9 then 'No sabe/no responde'
		else 'Otro'
	end P3_R
from tbl_mociba2020;

select p3,p3_r, count(*) from p3 group by 1,2
```