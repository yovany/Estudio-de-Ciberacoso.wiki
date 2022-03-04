### Script de transformación para la Pregunta 11
```SQL
CREATE TABLE P11
AS
select
	ID_ENCUESTA,
	'¿Para usted qué tan importante es cuidar su información en Internet?' as P11,
	case 
		when P11 = 1 then 'Muy importante'
		when P11 = 2 then 'Algo importante'
		when P11 = 3 then '́Poco importante'	
		when P11 = 4 then 'Nada importante'		
		when P11 = 9 then 'No sabe / no responde'		
	end as P11_R
from tbl_mociba2020 ORDER BY ID_ENCUESTA;
```