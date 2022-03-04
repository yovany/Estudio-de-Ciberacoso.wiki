### Script de transformación para la Pregunta 4
```SQL
CREATE TABLE P4
as
select
	ID_ENCUESTA,
	'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
	'Le envió mensajes ofensivos, con insultos o burlas'as SITUACION,
	case		
		when P4_01=1 then 'Si'
		when P4_01=2 then 'No'
		when P4_01=9 then 'No sabe/no responde'
		else 'Otro'
	end P4_R
from tbl_mociba2020
UNION ALL
select
	ID_ENCUESTA,
	'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
	'Le hizo llamadas ofensivas, con insultos o burlas'as SITUACION,
	case		
		when P4_02=1 then 'Si'
		when P4_02=2 then 'No'
		when P4_02=9 then 'No sabe/no responde'
		else 'Otro'
	end P4_R
from tbl_mociba2020
UNION ALL
select
	ID_ENCUESTA,
	'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
	'Publicó información personal, fotos o vídeos (falsos o verdaderos) de usted para dañarlo(a)'as SITUACION,
	case		
		when P4_03=1 then 'Si'
		when P4_03=2 then 'No'
		when P4_03=9 then 'No sabe/no responde'
		else 'Otro'
	end P4_R
from tbl_mociba2020
UNION ALL
select
	ID_ENCUESTA,
	'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
	'Lo(a) criticó en línea por su apariencia (forma de vestir, tono de piel, peso, estatura, etc.) o clase social'as SITUACION,
	case		
		when P4_04=1 then 'Si'
		when P4_04=2 then 'No'
		when P4_04=9 then 'No sabe/no responde'
		else 'Otro'
	end P4_R
from tbl_mociba2020
UNION ALL
select
	ID_ENCUESTA,
	'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
	'Le hizo insinuaciones o propuestas de tipo sexual que le molestaron' as SITUACION,
	case		
		when P4_05=1 then 'Si'
		when P4_05=2 then 'No'
		when P4_05=9 then 'No sabe/no responde'
		else 'Otro'
	end P4_R
from tbl_mociba2020
UNION ALL
select
	ID_ENCUESTA,
	'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
	'Se hizo pasar por usted para enviar información falsa, insultar o agredir a otras personas' AS SITUACION,
	case		
		when P4_06=1 then 'Si'
		when P4_06=2 then 'No'
		when P4_06=9 then 'No sabe/no responde'
		else 'Otro'
	end P4_R
from tbl_mociba2020
UNION ALL
select
	ID_ENCUESTA,
	'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
	'Lo(a) contactó con nombres falsos para molestarle o dañarle' AS SITUACION,
	case		
		when P4_07=1 then 'Si'
		when P4_07=2 then 'No'
		when P4_07=9 then 'No sabe/no responde'
		else 'Otro'
	end P4_R
from tbl_mociba2020
UNION ALL
select
	ID_ENCUESTA,
	'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
	'Vigiló sus sitios o cuentas en Internet para causarle molestia o daño' AS SITUACION,
	case		
		when P4_08=1 then 'Si'
		when P4_08=2 then 'No'
		when P4_08=9 then 'No sabe/no responde'
		else 'Otro'
	end P4_R
from tbl_mociba2020
UNION ALL
select
	ID_ENCUESTA,
	'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
	'Lo(a) provocó (molestó o retó) en línea para que reaccione de forma negativa' AS SITUACION,
	case		
		when P4_09=1 then 'Si'
		when P4_09=2 then 'No'
		when P4_09=9 then 'No sabe/no responde'
		else 'Otro'
	end P4_R
from tbl_mociba2020
UNION ALL
select
	ID_ENCUESTA,
	'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
	'Le envió fotos o vídeos de contenido sexual que le molestaron' AS SITUACION,
	case		
		when P4_10=1 then 'Si'
		when P4_10=2 then 'No'
		when P4_10=9 then 'No sabe/no responde'
		else 'Otro'
	end P4_R
from tbl_mociba2020
```