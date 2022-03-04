### Script de transformación para la Pregunta 12
```SQL
CREATE TABLE P12
AS
select
	ID_ENCUESTA,
	'¿Para usted qué tan importante es cuidar su información en Internet?' as P12,
	case 
		when P12 = 1 then 'Mucho'
		when P12 = 2 then 'Algo'
		when P12 = 3 then '́Poco'	
		when P12 = 4 then 'Nada'		
		when P12 = 9 then 'No sabe / no responde'		
	end as P12_R
from tbl_mociba2020 ORDER BY ID_ENCUESTA;
```