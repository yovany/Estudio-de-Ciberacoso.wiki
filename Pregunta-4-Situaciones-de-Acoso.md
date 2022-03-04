### Script de transformación para la Pregunta 3
```SQL

CREATE TABLE P4_SITUACION_1
as
-- SITUACION 1 - PERSONA 1 
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Le envió mensajes ofensivos, con insultos o burlas' as SITUACION,
case		
	when P4_01 = 1 then 'Si'
	when P4_01 = 2 then 'No'
	when P4_01 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_01_1 = 1 then 'Ex novio(a) / ex pareja'
	when P5_01_1 = 2 then 'Familiar'
	when P5_01_1 = 3 then 'Amigo(a)'	
	when P5_01_1 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_01_1 = 5 then 'Conocido(a) de poco trato'
	when P5_01_1 = 6 then 'Conocido(a) solo de vista'	
	when P5_01_1 = 7 then 'Desconocido(a)'
	when P5_01_1 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_01 = 1 then 'Hombre'
	when P6_01 = 2 then 'Mujer'
	when P6_01 = 3 then 'Hombre y mujer'
	when P6_01 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_01_1 = 1 then 'Enojo o frustración'
	when P7_01_1 = 2 then 'Deseo de venganza'
	when P7_01_1 = 3 then 'Por diversión'	
	when P7_01_1 = 4 then 'Odio o desprecio'
	when P7_01_1 = 5 then 'Envidia o celos '
	when P7_01_1 = 6 then 'Otro'	
	when P7_01_1 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_01 = 1 then 'muchas veces?'
	when P8_01 = 2 then 'algunas veces?'
	when P8_01 = 3 then 'pocas veces?'
	when P8_01 = 4 then 'una vez?'
	when P8_01 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,	
case 
	when P9_01_1 = 1 then 'Nervios'
	when P9_01_2 = 1 then 'Miedo'
	when P9_01_3 = 1 then 'Estrés'	
	when P9_01_4 = 1 then 'Desconfianza'
	when P9_01_5 = 1 then 'Frustración'
	when P9_01_6 = 1 then 'Inseguridad'	
	when P9_01_7 = 1 then 'Enojo'
	when P9_01_8 = 1 then 'Nada'
	when P9_01_9 = 1 then 'Otro'
	when P9_01_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_01=1 AND P5_01_1 IS NOT NULL
-- SITUACION 1 - PERSONA 2
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION_2,
'Le envió mensajes ofensivos, con insultos o burlas' as SITUACION,
case		
	when P4_01 = 1 then 'Si'
	when P4_01 = 2 then 'No'
	when P4_01 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_01_2 = 1 then 'Ex novio(a) / ex pareja'
	when P5_01_2 = 2 then 'Familiar'
	when P5_01_2 = 3 then 'Amigo(a)'	
	when P5_01_2 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_01_2 = 5 then 'Conocido(a) de poco trato'
	when P5_01_2 = 6 then 'Conocido(a) solo de vista'	
	when P5_01_2 = 7 then 'Desconocido(a)'
	when P5_01_2 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_01 = 1 then 'Hombre'
	when P6_01 = 2 then 'Mujer'
	when P6_01 = 3 then 'Hombre y mujer'
	when P6_01 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_01_2 = 1 then 'Enojo o frustración'
	when P7_01_2 = 2 then 'Deseo de venganza'
	when P7_01_2 = 3 then 'Por diversión'	
	when P7_01_2 = 4 then 'Odio o desprecio'
	when P7_01_2 = 5 then 'Envidia o celos '
	when P7_01_2 = 6 then 'Otro'	
	when P7_01_2 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_01 = 1 then 'muchas veces?'
	when P8_01 = 2 then 'algunas veces?'
	when P8_01 = 3 then 'pocas veces?'
	when P8_01 = 4 then 'una vez?'
	when P8_01 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_01_1 = 1 then 'Nervios'
	when P9_01_2 = 1 then 'Miedo'
	when P9_01_3 = 1 then 'Estrés'	
	when P9_01_4 = 1 then 'Desconfianza'
	when P9_01_5 = 1 then 'Frustración'
	when P9_01_6 = 1 then 'Inseguridad'	
	when P9_01_7 = 1 then 'Enojo'
	when P9_01_8 = 1 then 'Nada'
	when P9_01_9 = 1 then 'Otro'
	when P9_01_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_01=1 AND P5_01_2 IS NOT NULL

-- SITUACION 1 - PERSONA 3
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Le envió mensajes ofensivos, con insultos o burlas' as SITUACION,
case		
	when P4_01 = 1 then 'Si'
	when P4_01 = 2 then 'No'
	when P4_01 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_01_3 = 1 then 'Ex novio(a) / ex pareja'
	when P5_01_3 = 2 then 'Familiar'
	when P5_01_3 = 3 then 'Amigo(a)'	
	when P5_01_3 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_01_3 = 5 then 'Conocido(a) de poco trato'
	when P5_01_3 = 6 then 'Conocido(a) solo de vista'	
	when P5_01_3 = 7 then 'Desconocido(a)'
	when P5_01_3 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6_3,
case 
	when P6_01 = 1 then 'Hombre'
	when P6_01 = 2 then 'Mujer'
	when P6_01 = 3 then 'Hombre y mujer'
	when P6_01 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_01_3 = 1 then 'Enojo o frustración'
	when P7_01_3 = 2 then 'Deseo de venganza'
	when P7_01_3 = 3 then 'Por diversión'	
	when P7_01_3 = 4 then 'Odio o desprecio'
	when P7_01_3 = 5 then 'Envidia o celos '
	when P7_01_3 = 6 then 'Otro'	
	when P7_01_3 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_01 = 1 then 'muchas veces?'
	when P8_01 = 2 then 'algunas veces?'
	when P8_01 = 3 then 'pocas veces?'
	when P8_01 = 4 then 'una vez?'
	when P8_01 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_01_1 = 1 then 'Nervios'
	when P9_01_2 = 1 then 'Miedo'
	when P9_01_3 = 1 then 'Estrés'	
	when P9_01_4 = 1 then 'Desconfianza'
	when P9_01_5 = 1 then 'Frustración'
	when P9_01_6 = 1 then 'Inseguridad'	
	when P9_01_7 = 1 then 'Enojo'
	when P9_01_8 = 1 then 'Nada'
	when P9_01_9 = 1 then 'Otro'
	when P9_01_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_01=1 AND P5_01_3 IS NOT NULL
ORDER BY ID_ENCUESTA

------------------------------------------------------------------------------------------------------------------------------
-- P4 SITUACION 2
-- En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación (NÚMERO DE SITUACIÓN)?
------------------------------------------------------------------------------------------------------------------------------

CREATE TABLE P4_SITUACION_2
AS
-- SITUACION 2 - PERSONA 1 
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Le hizo llamadas ofensivas, con insultos o burlas' as SITUACION,
case		
	when P4_02 = 1 then 'Si'
	when P4_02 = 2 then 'No'
	when P4_02 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_02_1 = 1 then 'Ex novio(a) / ex pareja'
	when P5_02_1 = 2 then 'Familiar'
	when P5_02_1 = 3 then 'Amigo(a)'	
	when P5_02_1 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_02_1 = 5 then 'Conocido(a) de poco trato'
	when P5_02_1 = 6 then 'Conocido(a) solo de vista'	
	when P5_02_1 = 7 then 'Desconocido(a)'
	when P5_02_1 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_02 = 1 then 'Hombre'
	when P6_02 = 2 then 'Mujer'
	when P6_02 = 3 then 'Hombre y mujer'
	when P6_02 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_02_1 = 1 then 'Enojo o frustración'
	when P7_02_1 = 2 then 'Deseo de venganza'
	when P7_02_1 = 3 then 'Por diversión'	
	when P7_02_1 = 4 then 'Odio o desprecio'
	when P7_02_1 = 5 then 'Envidia o celos '
	when P7_02_1 = 6 then 'Otro'	
	when P7_02_1 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_02 = 1 then 'muchas veces?'
	when P8_02 = 2 then 'algunas veces?'
	when P8_02 = 3 then 'pocas veces?'
	when P8_02 = 4 then 'una vez?'
	when P8_02 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,	
case 
	when P9_02_1 = 1 then 'Nervios'
	when P9_02_2 = 1 then 'Miedo'
	when P9_02_3 = 1 then 'Estrés'	
	when P9_02_4 = 1 then 'Desconfianza'
	when P9_02_5 = 1 then 'Frustración'
	when P9_02_6 = 1 then 'Inseguridad'	
	when P9_02_7 = 1 then 'Enojo'
	when P9_02_8 = 1 then 'Nada'
	when P9_02_9 = 1 then 'Otro'
	when P9_02_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_02=1 AND P5_02_1 IS NOT NULL
-- SITUACION 2 - PERSONA 2
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION_2,
'Le hizo llamadas ofensivas, con insultos o burlas' as SITUACION,
case		
	when P4_02 = 1 then 'Si'
	when P4_02 = 2 then 'No'
	when P4_02 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_02_2 = 1 then 'Ex novio(a) / ex pareja'
	when P5_02_2 = 2 then 'Familiar'
	when P5_02_2 = 3 then 'Amigo(a)'	
	when P5_02_2 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_02_2 = 5 then 'Conocido(a) de poco trato'
	when P5_02_2 = 6 then 'Conocido(a) solo de vista'	
	when P5_02_2 = 7 then 'Desconocido(a)'
	when P5_02_2 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_02 = 1 then 'Hombre'
	when P6_02 = 2 then 'Mujer'
	when P6_02 = 3 then 'Hombre y mujer'
	when P6_02 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_02_2 = 1 then 'Enojo o frustración'
	when P7_02_2 = 2 then 'Deseo de venganza'
	when P7_02_2 = 3 then 'Por diversión'	
	when P7_02_2 = 4 then 'Odio o desprecio'
	when P7_02_2 = 5 then 'Envidia o celos '
	when P7_02_2 = 6 then 'Otro'	
	when P7_02_2 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_02 = 1 then 'muchas veces?'
	when P8_02 = 2 then 'algunas veces?'
	when P8_02 = 3 then 'pocas veces?'
	when P8_02 = 4 then 'una vez?'
	when P8_02 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_02_1 = 1 then 'Nervios'
	when P9_02_2 = 1 then 'Miedo'
	when P9_02_3 = 1 then 'Estrés'	
	when P9_02_4 = 1 then 'Desconfianza'
	when P9_02_5 = 1 then 'Frustración'
	when P9_02_6 = 1 then 'Inseguridad'	
	when P9_02_7 = 1 then 'Enojo'
	when P9_02_8 = 1 then 'Nada'
	when P9_02_9 = 1 then 'Otro'
	when P9_02_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_02=1 AND P5_02_2 IS NOT NULL
-- SITUACION 2 - PERSONA 3
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Le hizo llamadas ofensivas, con insultos o burlas' as SITUACION,
case		
	when P4_02 = 1 then 'Si'
	when P4_02 = 2 then 'No'
	when P4_02 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_02_3 = 1 then 'Ex novio(a) / ex pareja'
	when P5_02_3 = 2 then 'Familiar'
	when P5_02_3 = 3 then 'Amigo(a)'	
	when P5_02_3 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_02_3 = 5 then 'Conocido(a) de poco trato'
	when P5_02_3 = 6 then 'Conocido(a) solo de vista'	
	when P5_02_3 = 7 then 'Desconocido(a)'
	when P5_02_3 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6_3,
case 
	when P6_02 = 1 then 'Hombre'
	when P6_02 = 2 then 'Mujer'
	when P6_02 = 3 then 'Hombre y mujer'
	when P6_02 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_02_3 = 1 then 'Enojo o frustración'
	when P7_02_3 = 2 then 'Deseo de venganza'
	when P7_02_3 = 3 then 'Por diversión'	
	when P7_02_3 = 4 then 'Odio o desprecio'
	when P7_02_3 = 5 then 'Envidia o celos '
	when P7_02_3 = 6 then 'Otro'	
	when P7_02_3 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_02 = 1 then 'muchas veces?'
	when P8_02 = 2 then 'algunas veces?'
	when P8_02 = 3 then 'pocas veces?'
	when P8_02 = 4 then 'una vez?'
	when P8_02 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_02_1 = 1 then 'Nervios'
	when P9_02_2 = 1 then 'Miedo'
	when P9_02_3 = 1 then 'Estrés'	
	when P9_02_4 = 1 then 'Desconfianza'
	when P9_02_5 = 1 then 'Frustración'
	when P9_02_6 = 1 then 'Inseguridad'	
	when P9_02_7 = 1 then 'Enojo'
	when P9_02_8 = 1 then 'Nada'
	when P9_02_9 = 1 then 'Otro'
	when P9_02_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_02=1 AND P5_02_3 IS NOT NULL
ORDER BY ID_ENCUESTA
------------------------------------------------------------------------------------------------------------------------------
-- P4 SITUACION 3
-- En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación (NÚMERO DE SITUACIÓN)?
------------------------------------------------------------------------------------------------------------------------------
CREATE TABLE P4_SITUACION_3
AS
-- SITUACION 3 - PERSONA 1 
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Publicó información personal, fotos o vídeos (falsos o verdaderos) de usted para dañarlo(a)' as SITUACION,
case		
	when P4_03 = 1 then 'Si'
	when P4_03 = 2 then 'No'
	when P4_03 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_03_1 = 1 then 'Ex novio(a) / ex pareja'
	when P5_03_1 = 2 then 'Familiar'
	when P5_03_1 = 3 then 'Amigo(a)'	
	when P5_03_1 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_03_1 = 5 then 'Conocido(a) de poco trato'
	when P5_03_1 = 6 then 'Conocido(a) solo de vista'	
	when P5_03_1 = 7 then 'Desconocido(a)'
	when P5_03_1 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_03 = 1 then 'Hombre'
	when P6_03 = 2 then 'Mujer'
	when P6_03 = 3 then 'Hombre y mujer'
	when P6_03 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_03_1 = 1 then 'Enojo o frustración'
	when P7_03_1 = 2 then 'Deseo de venganza'
	when P7_03_1 = 3 then 'Por diversión'	
	when P7_03_1 = 4 then 'Odio o desprecio'
	when P7_03_1 = 5 then 'Envidia o celos '
	when P7_03_1 = 6 then 'Otro'	
	when P7_03_1 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_03 = 1 then 'muchas veces?'
	when P8_03 = 2 then 'algunas veces?'
	when P8_03 = 3 then 'pocas veces?'
	when P8_03 = 4 then 'una vez?'
	when P8_03 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,	
case 
	when P9_03_1 = 1 then 'Nervios'
	when P9_03_2 = 1 then 'Miedo'
	when P9_03_3 = 1 then 'Estrés'	
	when P9_03_4 = 1 then 'Desconfianza'
	when P9_03_5 = 1 then 'Frustración'
	when P9_03_6 = 1 then 'Inseguridad'	
	when P9_03_7 = 1 then 'Enojo'
	when P9_03_8 = 1 then 'Nada'
	when P9_03_9 = 1 then 'Otro'
	when P9_03_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_03=1 AND P5_03_1 IS NOT NULL
-- SITUACION 3 - PERSONA 2
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION_2,
'Publicó información personal, fotos o vídeos (falsos o verdaderos) de usted para dañarlo(a)' as SITUACION,
case		
	when P4_03 = 1 then 'Si'
	when P4_03 = 2 then 'No'
	when P4_03 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_03_2 = 1 then 'Ex novio(a) / ex pareja'
	when P5_03_2 = 2 then 'Familiar'
	when P5_03_2 = 3 then 'Amigo(a)'	
	when P5_03_2 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_03_2 = 5 then 'Conocido(a) de poco trato'
	when P5_03_2 = 6 then 'Conocido(a) solo de vista'	
	when P5_03_2 = 7 then 'Desconocido(a)'
	when P5_03_2 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_03 = 1 then 'Hombre'
	when P6_03 = 2 then 'Mujer'
	when P6_03 = 3 then 'Hombre y mujer'
	when P6_03 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_03_2 = 1 then 'Enojo o frustración'
	when P7_03_2 = 2 then 'Deseo de venganza'
	when P7_03_2 = 3 then 'Por diversión'	
	when P7_03_2 = 4 then 'Odio o desprecio'
	when P7_03_2 = 5 then 'Envidia o celos '
	when P7_03_2 = 6 then 'Otro'	
	when P7_03_2 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_03 = 1 then 'muchas veces?'
	when P8_03 = 2 then 'algunas veces?'
	when P8_03 = 3 then 'pocas veces?'
	when P8_03 = 4 then 'una vez?'
	when P8_03 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_03_1 = 1 then 'Nervios'
	when P9_03_2 = 1 then 'Miedo'
	when P9_03_3 = 1 then 'Estrés'	
	when P9_03_4 = 1 then 'Desconfianza'
	when P9_03_5 = 1 then 'Frustración'
	when P9_03_6 = 1 then 'Inseguridad'	
	when P9_03_7 = 1 then 'Enojo'
	when P9_03_8 = 1 then 'Nada'
	when P9_03_9 = 1 then 'Otro'
	when P9_03_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_03=1 AND P5_03_2 IS NOT NULL
-- SITUACION 3 - PERSONA 3
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Publicó información personal, fotos o vídeos (falsos o verdaderos) de usted para dañarlo(a)' as SITUACION,
case		
	when P4_03 = 1 then 'Si'
	when P4_03 = 2 then 'No'
	when P4_03 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_03_3 = 1 then 'Ex novio(a) / ex pareja'
	when P5_03_3 = 2 then 'Familiar'
	when P5_03_3 = 3 then 'Amigo(a)'	
	when P5_03_3 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_03_3 = 5 then 'Conocido(a) de poco trato'
	when P5_03_3 = 6 then 'Conocido(a) solo de vista'	
	when P5_03_3 = 7 then 'Desconocido(a)'
	when P5_03_3 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6_3,
case 
	when P6_03 = 1 then 'Hombre'
	when P6_03 = 2 then 'Mujer'
	when P6_03 = 3 then 'Hombre y mujer'
	when P6_03 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_03_3 = 1 then 'Enojo o frustración'
	when P7_03_3 = 2 then 'Deseo de venganza'
	when P7_03_3 = 3 then 'Por diversión'	
	when P7_03_3 = 4 then 'Odio o desprecio'
	when P7_03_3 = 5 then 'Envidia o celos '
	when P7_03_3 = 6 then 'Otro'	
	when P7_03_3 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_03 = 1 then 'muchas veces?'
	when P8_03 = 2 then 'algunas veces?'
	when P8_03 = 3 then 'pocas veces?'
	when P8_03 = 4 then 'una vez?'
	when P8_03 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_03_1 = 1 then 'Nervios'
	when P9_03_2 = 1 then 'Miedo'
	when P9_03_3 = 1 then 'Estrés'	
	when P9_03_4 = 1 then 'Desconfianza'
	when P9_03_5 = 1 then 'Frustración'
	when P9_03_6 = 1 then 'Inseguridad'	
	when P9_03_7 = 1 then 'Enojo'
	when P9_03_8 = 1 then 'Nada'
	when P9_03_9 = 1 then 'Otro'
	when P9_03_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_03=1 AND P5_03_3 IS NOT NULL
ORDER BY ID_ENCUESTA;

------------------------------------------------------------------------------------------------------------------------------
-- P4 SITUACION 4
-- En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación (NÚMERO DE SITUACIÓN)?
------------------------------------------------------------------------------------------------------------------------------

CREATE TABLE P4_SITUACION_4
AS
-- SITUACION 4 - PERSONA 1 
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Lo(a) criticó en línea por su apariencia (forma de vestir, tono de piel, peso, estatura, etc.) o clase social ' as SITUACION,
case		
	when P4_04 = 1 then 'Si'
	when P4_04 = 2 then 'No'
	when P4_04 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_04_1 = 1 then 'Ex novio(a) / ex pareja'
	when P5_04_1 = 2 then 'Familiar'
	when P5_04_1 = 3 then 'Amigo(a)'	
	when P5_04_1 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_04_1 = 5 then 'Conocido(a) de poco trato'
	when P5_04_1 = 6 then 'Conocido(a) solo de vista'	
	when P5_04_1 = 7 then 'Desconocido(a)'
	when P5_04_1 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_04 = 1 then 'Hombre'
	when P6_04 = 2 then 'Mujer'
	when P6_04 = 3 then 'Hombre y mujer'
	when P6_04 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_04_1 = 1 then 'Enojo o frustración'
	when P7_04_1 = 2 then 'Deseo de venganza'
	when P7_04_1 = 3 then 'Por diversión'	
	when P7_04_1 = 4 then 'Odio o desprecio'
	when P7_04_1 = 5 then 'Envidia o celos '
	when P7_04_1 = 6 then 'Otro'	
	when P7_04_1 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_04 = 1 then 'muchas veces?'
	when P8_04 = 2 then 'algunas veces?'
	when P8_04 = 3 then 'pocas veces?'
	when P8_04 = 4 then 'una vez?'
	when P8_04 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,	
case 
	when P9_04_1 = 1 then 'Nervios'
	when P9_04_2 = 1 then 'Miedo'
	when P9_04_3 = 1 then 'Estrés'	
	when P9_04_4 = 1 then 'Desconfianza'
	when P9_04_5 = 1 then 'Frustración'
	when P9_04_6 = 1 then 'Inseguridad'	
	when P9_04_7 = 1 then 'Enojo'
	when P9_04_8 = 1 then 'Nada'
	when P9_04_9 = 1 then 'Otro'
	when P9_04_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_04=1 AND P5_04_1 IS NOT NULL
-- SITUACION 4 - PERSONA 2
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION_2,
'Lo(a) criticó en línea por su apariencia (forma de vestir, tono de piel, peso, estatura, etc.) o clase social ' as SITUACION,
case		
	when P4_04 = 1 then 'Si'
	when P4_04 = 2 then 'No'
	when P4_04 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_04_2 = 1 then 'Ex novio(a) / ex pareja'
	when P5_04_2 = 2 then 'Familiar'
	when P5_04_2 = 3 then 'Amigo(a)'	
	when P5_04_2 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_04_2 = 5 then 'Conocido(a) de poco trato'
	when P5_04_2 = 6 then 'Conocido(a) solo de vista'	
	when P5_04_2 = 7 then 'Desconocido(a)'
	when P5_04_2 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_04 = 1 then 'Hombre'
	when P6_04 = 2 then 'Mujer'
	when P6_04 = 3 then 'Hombre y mujer'
	when P6_04 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_04_2 = 1 then 'Enojo o frustración'
	when P7_04_2 = 2 then 'Deseo de venganza'
	when P7_04_2 = 3 then 'Por diversión'	
	when P7_04_2 = 4 then 'Odio o desprecio'
	when P7_04_2 = 5 then 'Envidia o celos '
	when P7_04_2 = 6 then 'Otro'	
	when P7_04_2 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_04 = 1 then 'muchas veces?'
	when P8_04 = 2 then 'algunas veces?'
	when P8_04 = 3 then 'pocas veces?'
	when P8_04 = 4 then 'una vez?'
	when P8_04 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_04_1 = 1 then 'Nervios'
	when P9_04_2 = 1 then 'Miedo'
	when P9_04_3 = 1 then 'Estrés'	
	when P9_04_4 = 1 then 'Desconfianza'
	when P9_04_5 = 1 then 'Frustración'
	when P9_04_6 = 1 then 'Inseguridad'	
	when P9_04_7 = 1 then 'Enojo'
	when P9_04_8 = 1 then 'Nada'
	when P9_04_9 = 1 then 'Otro'
	when P9_04_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_04=1 AND P5_04_2 IS NOT NULL
-- SITUACION 4 - PERSONA 3
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Lo(a) criticó en línea por su apariencia (forma de vestir, tono de piel, peso, estatura, etc.) o clase social ' as SITUACION,
case		
	when P4_04 = 1 then 'Si'
	when P4_04 = 2 then 'No'
	when P4_04 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_04_3 = 1 then 'Ex novio(a) / ex pareja'
	when P5_04_3 = 2 then 'Familiar'
	when P5_04_3 = 3 then 'Amigo(a)'	
	when P5_04_3 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_04_3 = 5 then 'Conocido(a) de poco trato'
	when P5_04_3 = 6 then 'Conocido(a) solo de vista'	
	when P5_04_3 = 7 then 'Desconocido(a)'
	when P5_04_3 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6_3,
case 
	when P6_04 = 1 then 'Hombre'
	when P6_04 = 2 then 'Mujer'
	when P6_04 = 3 then 'Hombre y mujer'
	when P6_04 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_04_3 = 1 then 'Enojo o frustración'
	when P7_04_3 = 2 then 'Deseo de venganza'
	when P7_04_3 = 3 then 'Por diversión'	
	when P7_04_3 = 4 then 'Odio o desprecio'
	when P7_04_3 = 5 then 'Envidia o celos '
	when P7_04_3 = 6 then 'Otro'	
	when P7_04_3 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_04 = 1 then 'muchas veces?'
	when P8_04 = 2 then 'algunas veces?'
	when P8_04 = 3 then 'pocas veces?'
	when P8_04 = 4 then 'una vez?'
	when P8_04 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_04_1 = 1 then 'Nervios'
	when P9_04_2 = 1 then 'Miedo'
	when P9_04_3 = 1 then 'Estrés'	
	when P9_04_4 = 1 then 'Desconfianza'
	when P9_04_5 = 1 then 'Frustración'
	when P9_04_6 = 1 then 'Inseguridad'	
	when P9_04_7 = 1 then 'Enojo'
	when P9_04_8 = 1 then 'Nada'
	when P9_04_9 = 1 then 'Otro'
	when P9_04_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_04=1 AND P5_04_3 IS NOT NULL
ORDER BY ID_ENCUESTA;
------------------------------------------------------------------------------------------------------------------------------
-- P4 SITUACION 5
-- En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación (NÚMERO DE SITUACIÓN)?
------------------------------------------------------------------------------------------------------------------------------

CREATE TABLE P4_SITUACION_5
AS
-- SITUACION 5 - PERSONA 1 
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Le hizo insinuaciones o propuestas de tipo sexual que le molestaron' as SITUACION,
case		
	when P4_05 = 1 then 'Si'
	when P4_05 = 2 then 'No'
	when P4_05 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_05_1 = 1 then 'Ex novio(a) / ex pareja'
	when P5_05_1 = 2 then 'Familiar'
	when P5_05_1 = 3 then 'Amigo(a)'	
	when P5_05_1 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_05_1 = 5 then 'Conocido(a) de poco trato'
	when P5_05_1 = 6 then 'Conocido(a) solo de vista'	
	when P5_05_1 = 7 then 'Desconocido(a)'
	when P5_05_1 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_05 = 1 then 'Hombre'
	when P6_05 = 2 then 'Mujer'
	when P6_05 = 3 then 'Hombre y mujer'
	when P6_05 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_05_1 = 1 then 'Enojo o frustración'
	when P7_05_1 = 2 then 'Deseo de venganza'
	when P7_05_1 = 3 then 'Por diversión'	
	when P7_05_1 = 4 then 'Odio o desprecio'
	when P7_05_1 = 5 then 'Envidia o celos '
	when P7_05_1 = 6 then 'Otro'	
	when P7_05_1 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_05 = 1 then 'muchas veces?'
	when P8_05 = 2 then 'algunas veces?'
	when P8_05 = 3 then 'pocas veces?'
	when P8_05 = 4 then 'una vez?'
	when P8_05 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,	
case 
	when P9_05_1 = 1 then 'Nervios'
	when P9_05_2 = 1 then 'Miedo'
	when P9_05_3 = 1 then 'Estrés'	
	when P9_05_4 = 1 then 'Desconfianza'
	when P9_05_5 = 1 then 'Frustración'
	when P9_05_6 = 1 then 'Inseguridad'	
	when P9_05_7 = 1 then 'Enojo'
	when P9_05_8 = 1 then 'Nada'
	when P9_05_9 = 1 then 'Otro'
	when P9_05_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_05=1 AND P5_05_1 IS NOT NULL
-- SITUACION 5 - PERSONA 2
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION_2,
'Le hizo insinuaciones o propuestas de tipo sexual que le molestaron' as SITUACION,
case		
	when P4_05 = 1 then 'Si'
	when P4_05 = 2 then 'No'
	when P4_05 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_05_2 = 1 then 'Ex novio(a) / ex pareja'
	when P5_05_2 = 2 then 'Familiar'
	when P5_05_2 = 3 then 'Amigo(a)'	
	when P5_05_2 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_05_2 = 5 then 'Conocido(a) de poco trato'
	when P5_05_2 = 6 then 'Conocido(a) solo de vista'	
	when P5_05_2 = 7 then 'Desconocido(a)'
	when P5_05_2 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_05 = 1 then 'Hombre'
	when P6_05 = 2 then 'Mujer'
	when P6_05 = 3 then 'Hombre y mujer'
	when P6_05 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_05_2 = 1 then 'Enojo o frustración'
	when P7_05_2 = 2 then 'Deseo de venganza'
	when P7_05_2 = 3 then 'Por diversión'	
	when P7_05_2 = 4 then 'Odio o desprecio'
	when P7_05_2 = 5 then 'Envidia o celos '
	when P7_05_2 = 6 then 'Otro'	
	when P7_05_2 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_05 = 1 then 'muchas veces?'
	when P8_05 = 2 then 'algunas veces?'
	when P8_05 = 3 then 'pocas veces?'
	when P8_05 = 4 then 'una vez?'
	when P8_05 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_05_1 = 1 then 'Nervios'
	when P9_05_2 = 1 then 'Miedo'
	when P9_05_3 = 1 then 'Estrés'	
	when P9_05_4 = 1 then 'Desconfianza'
	when P9_05_5 = 1 then 'Frustración'
	when P9_05_6 = 1 then 'Inseguridad'	
	when P9_05_7 = 1 then 'Enojo'
	when P9_05_8 = 1 then 'Nada'
	when P9_05_9 = 1 then 'Otro'
	when P9_05_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_05=1 AND P5_05_2 IS NOT NULL
-- SITUACION 5 - PERSONA 3
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Le hizo insinuaciones o propuestas de tipo sexual que le molestaron' as SITUACION,
case		
	when P4_05 = 1 then 'Si'
	when P4_05 = 2 then 'No'
	when P4_05 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_05_3 = 1 then 'Ex novio(a) / ex pareja'
	when P5_05_3 = 2 then 'Familiar'
	when P5_05_3 = 3 then 'Amigo(a)'	
	when P5_05_3 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_05_3 = 5 then 'Conocido(a) de poco trato'
	when P5_05_3 = 6 then 'Conocido(a) solo de vista'	
	when P5_05_3 = 7 then 'Desconocido(a)'
	when P5_05_3 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6_3,
case 
	when P6_05 = 1 then 'Hombre'
	when P6_05 = 2 then 'Mujer'
	when P6_05 = 3 then 'Hombre y mujer'
	when P6_05 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_05_3 = 1 then 'Enojo o frustración'
	when P7_05_3 = 2 then 'Deseo de venganza'
	when P7_05_3 = 3 then 'Por diversión'	
	when P7_05_3 = 4 then 'Odio o desprecio'
	when P7_05_3 = 5 then 'Envidia o celos '
	when P7_05_3 = 6 then 'Otro'	
	when P7_05_3 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_05 = 1 then 'muchas veces?'
	when P8_05 = 2 then 'algunas veces?'
	when P8_05 = 3 then 'pocas veces?'
	when P8_05 = 4 then 'una vez?'
	when P8_05 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_05_1 = 1 then 'Nervios'
	when P9_05_2 = 1 then 'Miedo'
	when P9_05_3 = 1 then 'Estrés'	
	when P9_05_4 = 1 then 'Desconfianza'
	when P9_05_5 = 1 then 'Frustración'
	when P9_05_6 = 1 then 'Inseguridad'	
	when P9_05_7 = 1 then 'Enojo'
	when P9_05_8 = 1 then 'Nada'
	when P9_05_9 = 1 then 'Otro'
	when P9_05_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_05=1 AND P5_05_3 IS NOT NULL
ORDER BY ID_ENCUESTA;
------------------------------------------------------------------------------------------------------------------------------
-- P4 SITUACION 6
-- En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación (NÚMERO DE SITUACIÓN)?
------------------------------------------------------------------------------------------------------------------------------

CREATE TABLE P4_SITUACION_6
AS
-- SITUACION 6 - PERSONA 1 
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Se hizo pasar por usted para enviar información falsa, insultar o agredir a otras personas' as SITUACION,
case		
	when P4_06 = 1 then 'Si'
	when P4_06 = 2 then 'No'
	when P4_06 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_06_1 = 1 then 'Ex novio(a) / ex pareja'
	when P5_06_1 = 2 then 'Familiar'
	when P5_06_1 = 3 then 'Amigo(a)'	
	when P5_06_1 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_06_1 = 5 then 'Conocido(a) de poco trato'
	when P5_06_1 = 6 then 'Conocido(a) solo de vista'	
	when P5_06_1 = 7 then 'Desconocido(a)'
	when P5_06_1 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_06 = 1 then 'Hombre'
	when P6_06 = 2 then 'Mujer'
	when P6_06 = 3 then 'Hombre y mujer'
	when P6_06 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_06_1 = 1 then 'Enojo o frustración'
	when P7_06_1 = 2 then 'Deseo de venganza'
	when P7_06_1 = 3 then 'Por diversión'	
	when P7_06_1 = 4 then 'Odio o desprecio'
	when P7_06_1 = 5 then 'Envidia o celos '
	when P7_06_1 = 6 then 'Otro'	
	when P7_06_1 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_06 = 1 then 'muchas veces?'
	when P8_06 = 2 then 'algunas veces?'
	when P8_06 = 3 then 'pocas veces?'
	when P8_06 = 4 then 'una vez?'
	when P8_06 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,	
case 
	when P9_06_1 = 1 then 'Nervios'
	when P9_06_2 = 1 then 'Miedo'
	when P9_06_3 = 1 then 'Estrés'	
	when P9_06_4 = 1 then 'Desconfianza'
	when P9_06_5 = 1 then 'Frustración'
	when P9_06_6 = 1 then 'Inseguridad'	
	when P9_06_7 = 1 then 'Enojo'
	when P9_06_8 = 1 then 'Nada'
	when P9_06_9 = 1 then 'Otro'
	when P9_06_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_06=1 AND P5_06_1 IS NOT NULL
-- SITUACION 6 - PERSONA 2
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION_2,
'Se hizo pasar por usted para enviar información falsa, insultar o agredir a otras personas' as SITUACION,
case		
	when P4_06 = 1 then 'Si'
	when P4_06 = 2 then 'No'
	when P4_06 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_06_2 = 1 then 'Ex novio(a) / ex pareja'
	when P5_06_2 = 2 then 'Familiar'
	when P5_06_2 = 3 then 'Amigo(a)'	
	when P5_06_2 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_06_2 = 5 then 'Conocido(a) de poco trato'
	when P5_06_2 = 6 then 'Conocido(a) solo de vista'	
	when P5_06_2 = 7 then 'Desconocido(a)'
	when P5_06_2 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_06 = 1 then 'Hombre'
	when P6_06 = 2 then 'Mujer'
	when P6_06 = 3 then 'Hombre y mujer'
	when P6_06 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_06_2 = 1 then 'Enojo o frustración'
	when P7_06_2 = 2 then 'Deseo de venganza'
	when P7_06_2 = 3 then 'Por diversión'	
	when P7_06_2 = 4 then 'Odio o desprecio'
	when P7_06_2 = 5 then 'Envidia o celos '
	when P7_06_2 = 6 then 'Otro'	
	when P7_06_2 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_06 = 1 then 'muchas veces?'
	when P8_06 = 2 then 'algunas veces?'
	when P8_06 = 3 then 'pocas veces?'
	when P8_06 = 4 then 'una vez?'
	when P8_06 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_06_1 = 1 then 'Nervios'
	when P9_06_2 = 1 then 'Miedo'
	when P9_06_3 = 1 then 'Estrés'	
	when P9_06_4 = 1 then 'Desconfianza'
	when P9_06_5 = 1 then 'Frustración'
	when P9_06_6 = 1 then 'Inseguridad'	
	when P9_06_7 = 1 then 'Enojo'
	when P9_06_8 = 1 then 'Nada'
	when P9_06_9 = 1 then 'Otro'
	when P9_06_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_06=1 AND P5_06_2 IS NOT NULL
-- SITUACION 6 - PERSONA 3
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Se hizo pasar por usted para enviar información falsa, insultar o agredir a otras personas' as SITUACION,
case		
	when P4_06 = 1 then 'Si'
	when P4_06 = 2 then 'No'
	when P4_06 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_06_3 = 1 then 'Ex novio(a) / ex pareja'
	when P5_06_3 = 2 then 'Familiar'
	when P5_06_3 = 3 then 'Amigo(a)'	
	when P5_06_3 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_06_3 = 5 then 'Conocido(a) de poco trato'
	when P5_06_3 = 6 then 'Conocido(a) solo de vista'	
	when P5_06_3 = 7 then 'Desconocido(a)'
	when P5_06_3 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6_3,
case 
	when P6_06 = 1 then 'Hombre'
	when P6_06 = 2 then 'Mujer'
	when P6_06 = 3 then 'Hombre y mujer'
	when P6_06 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_06_3 = 1 then 'Enojo o frustración'
	when P7_06_3 = 2 then 'Deseo de venganza'
	when P7_06_3 = 3 then 'Por diversión'	
	when P7_06_3 = 4 then 'Odio o desprecio'
	when P7_06_3 = 5 then 'Envidia o celos '
	when P7_06_3 = 6 then 'Otro'	
	when P7_06_3 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_06 = 1 then 'muchas veces?'
	when P8_06 = 2 then 'algunas veces?'
	when P8_06 = 3 then 'pocas veces?'
	when P8_06 = 4 then 'una vez?'
	when P8_06 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_06_1 = 1 then 'Nervios'
	when P9_06_2 = 1 then 'Miedo'
	when P9_06_3 = 1 then 'Estrés'	
	when P9_06_4 = 1 then 'Desconfianza'
	when P9_06_5 = 1 then 'Frustración'
	when P9_06_6 = 1 then 'Inseguridad'	
	when P9_06_7 = 1 then 'Enojo'
	when P9_06_8 = 1 then 'Nada'
	when P9_06_9 = 1 then 'Otro'
	when P9_06_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_06=1 AND P5_06_3 IS NOT NULL
ORDER BY ID_ENCUESTA;
------------------------------------------------------------------------------------------------------------------------------
-- P4 SITUACION 7
-- En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación (NÚMERO DE SITUACIÓN)?
------------------------------------------------------------------------------------------------------------------------------

CREATE TABLE P4_SITUACION_7
AS
-- SITUACION 7 - PERSONA 1 
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Lo(a) contactó con nombres falsos para molestarle o dañarle' as SITUACION,
case		
	when P4_07= 1 then 'Si'
	when P4_07= 2 then 'No'
	when P4_07= 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_07_1 = 1 then 'Ex novio(a) / ex pareja'
	when P5_07_1 = 2 then 'Familiar'
	when P5_07_1 = 3 then 'Amigo(a)'	
	when P5_07_1 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_07_1 = 5 then 'Conocido(a) de poco trato'
	when P5_07_1 = 6 then 'Conocido(a) solo de vista'	
	when P5_07_1 = 7 then 'Desconocido(a)'
	when P5_07_1 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_07= 1 then 'Hombre'
	when P6_07= 2 then 'Mujer'
	when P6_07= 3 then 'Hombre y mujer'
	when P6_07= 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_07_1 = 1 then 'Enojo o frustración'
	when P7_07_1 = 2 then 'Deseo de venganza'
	when P7_07_1 = 3 then 'Por diversión'	
	when P7_07_1 = 4 then 'Odio o desprecio'
	when P7_07_1 = 5 then 'Envidia o celos '
	when P7_07_1 = 6 then 'Otro'	
	when P7_07_1 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_07= 1 then 'muchas veces?'
	when P8_07= 2 then 'algunas veces?'
	when P8_07= 3 then 'pocas veces?'
	when P8_07= 4 then 'una vez?'
	when P8_07= 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,	
case 
	when P9_07_1 = 1 then 'Nervios'
	when P9_07_1 = 2 then 'Miedo'
	when P9_07_1 = 3 then 'Estrés'	
	when P9_07_1 = 4 then 'Desconfianza'
	when P9_07_1 = 5 then 'Frustración'
	when P9_07_1 = 6 then 'Inseguridad'	
	when P9_07_1 = 7 then 'Enojo'
	when P9_07_1 = 8 then 'Nada'
	when P9_07_1 = 9 then 'Otro'
	when P9_07_1 = 99 then 'No sabe / no responde'		
end as P9_R
from tbl_mociba2020 WHERE P4_07=1 AND P5_07_1 IS NOT NULL
-- SITUACION 7 - PERSONA 2
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION_2,
'Lo(a) contactó con nombres falsos para molestarle o dañarle' as SITUACION,
case		
	when P4_07= 1 then 'Si'
	when P4_07= 2 then 'No'
	when P4_07= 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_07_2 = 1 then 'Ex novio(a) / ex pareja'
	when P5_07_2 = 2 then 'Familiar'
	when P5_07_2 = 3 then 'Amigo(a)'	
	when P5_07_2 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_07_2 = 5 then 'Conocido(a) de poco trato'
	when P5_07_2 = 6 then 'Conocido(a) solo de vista'	
	when P5_07_2 = 7 then 'Desconocido(a)'
	when P5_07_2 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_07= 1 then 'Hombre'
	when P6_07= 2 then 'Mujer'
	when P6_07= 3 then 'Hombre y mujer'
	when P6_07= 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_07_2 = 1 then 'Enojo o frustración'
	when P7_07_2 = 2 then 'Deseo de venganza'
	when P7_07_2 = 3 then 'Por diversión'	
	when P7_07_2 = 4 then 'Odio o desprecio'
	when P7_07_2 = 5 then 'Envidia o celos '
	when P7_07_2 = 6 then 'Otro'	
	when P7_07_2 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_07= 1 then 'muchas veces?'
	when P8_07= 2 then 'algunas veces?'
	when P8_07= 3 then 'pocas veces?'
	when P8_07= 4 then 'una vez?'
	when P8_07= 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_07_1 = 1 then 'Nervios'
	when P9_07_2 = 1 then 'Miedo'
	when P9_07_3 = 1 then 'Estrés'	
	when P9_07_4 = 1 then 'Desconfianza'
	when P9_07_5 = 1 then 'Frustración'
	when P9_07_6 = 1 then 'Inseguridad'	
	when P9_07_7 = 1 then 'Enojo'
	when P9_07_8 = 1 then 'Nada'
	when P9_07_9 = 1 then 'Otro'
	when P9_07_99 = 1 then 'No sabe / no responde'
end as P9_R
from tbl_mociba2020 WHERE P4_07=1 AND P5_07_2 IS NOT NULL
-- SITUACION 7 - PERSONA 3
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Lo(a) contactó con nombres falsos para molestarle o dañarle' as SITUACION,
case		
	when P4_07= 1 then 'Si'
	when P4_07= 2 then 'No'
	when P4_07= 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_07_3 = 1 then 'Ex novio(a) / ex pareja'
	when P5_07_3 = 2 then 'Familiar'
	when P5_07_3 = 3 then 'Amigo(a)'	
	when P5_07_3 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_07_3 = 5 then 'Conocido(a) de poco trato'
	when P5_07_3 = 6 then 'Conocido(a) solo de vista'	
	when P5_07_3 = 7 then 'Desconocido(a)'
	when P5_07_3 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6_3,
case 
	when P6_07= 1 then 'Hombre'
	when P6_07= 2 then 'Mujer'
	when P6_07= 3 then 'Hombre y mujer'
	when P6_07= 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_07_3 = 1 then 'Enojo o frustración'
	when P7_07_3 = 2 then 'Deseo de venganza'
	when P7_07_3 = 3 then 'Por diversión'	
	when P7_07_3 = 4 then 'Odio o desprecio'
	when P7_07_3 = 5 then 'Envidia o celos '
	when P7_07_3 = 6 then 'Otro'	
	when P7_07_3 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_07= 1 then 'muchas veces?'
	when P8_07= 2 then 'algunas veces?'
	when P8_07= 3 then 'pocas veces?'
	when P8_07= 4 then 'una vez?'
	when P8_07= 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_07_1 = 1 then 'Nervios'
	when P9_07_2 = 1 then 'Miedo'
	when P9_07_3 = 1 then 'Estrés'	
	when P9_07_4 = 1 then 'Desconfianza'
	when P9_07_5 = 1 then 'Frustración'
	when P9_07_6 = 1 then 'Inseguridad'	
	when P9_07_7 = 1 then 'Enojo'
	when P9_07_8 = 1 then 'Nada'
	when P9_07_9 = 1 then 'Otro'
	when P9_07_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_07=1 AND P5_07_3 IS NOT NULL
ORDER BY ID_ENCUESTA;
------------------------------------------------------------------------------------------------------------------------------
-- P4 SITUACION 8
-- En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación (NÚMERO DE SITUACIÓN)?
------------------------------------------------------------------------------------------------------------------------------

CREATE TABLE P4_SITUACION_8
AS
-- SITUACION 8 - PERSONA 1 
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Vigiló sus sitios o cuentas en Internet para causarle molestia o daño' as SITUACION,
case		
	when P4_08 = 1 then 'Si'
	when P4_08 = 2 then 'No'
	when P4_08 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_08_1 = 1 then 'Ex novio(a) / ex pareja'
	when P5_08_1 = 2 then 'Familiar'
	when P5_08_1 = 3 then 'Amigo(a)'	
	when P5_08_1 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_08_1 = 5 then 'Conocido(a) de poco trato'
	when P5_08_1 = 6 then 'Conocido(a) solo de vista'	
	when P5_08_1 = 7 then 'Desconocido(a)'
	when P5_08_1 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_08 = 1 then 'Hombre'
	when P6_08 = 2 then 'Mujer'
	when P6_08 = 3 then 'Hombre y mujer'
	when P6_08 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_08_1 = 1 then 'Enojo o frustración'
	when P7_08_1 = 2 then 'Deseo de venganza'
	when P7_08_1 = 3 then 'Por diversión'	
	when P7_08_1 = 4 then 'Odio o desprecio'
	when P7_08_1 = 5 then 'Envidia o celos '
	when P7_08_1 = 6 then 'Otro'	
	when P7_08_1 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_08 = 1 then 'muchas veces?'
	when P8_08 = 2 then 'algunas veces?'
	when P8_08 = 3 then 'pocas veces?'
	when P8_08 = 4 then 'una vez?'
	when P8_08 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,	
case 
	when P9_08_1 = 1 then 'Nervios'
	when P9_08_2 = 1 then 'Miedo'
	when P9_08_3 = 1 then 'Estrés'	
	when P9_08_4 = 1 then 'Desconfianza'
	when P9_08_5 = 1 then 'Frustración'
	when P9_08_6 = 1 then 'Inseguridad'	
	when P9_08_7 = 1 then 'Enojo'
	when P9_08_8 = 1 then 'Nada'
	when P9_08_9 = 1 then 'Otro'
	when P9_08_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_08=1 AND P5_08_1 IS NOT NULL
-- SITUACION 8 - PERSONA 2
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION_2,
'Vigiló sus sitios o cuentas en Internet para causarle molestia o daño' as SITUACION,
case		
	when P4_08 = 1 then 'Si'
	when P4_08 = 2 then 'No'
	when P4_08 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_08_2 = 1 then 'Ex novio(a) / ex pareja'
	when P5_08_2 = 2 then 'Familiar'
	when P5_08_2 = 3 then 'Amigo(a)'	
	when P5_08_2 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_08_2 = 5 then 'Conocido(a) de poco trato'
	when P5_08_2 = 6 then 'Conocido(a) solo de vista'	
	when P5_08_2 = 7 then 'Desconocido(a)'
	when P5_08_2 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_08 = 1 then 'Hombre'
	when P6_08 = 2 then 'Mujer'
	when P6_08 = 3 then 'Hombre y mujer'
	when P6_08 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_08_2 = 1 then 'Enojo o frustración'
	when P7_08_2 = 2 then 'Deseo de venganza'
	when P7_08_2 = 3 then 'Por diversión'	
	when P7_08_2 = 4 then 'Odio o desprecio'
	when P7_08_2 = 5 then 'Envidia o celos '
	when P7_08_2 = 6 then 'Otro'	
	when P7_08_2 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_08 = 1 then 'muchas veces?'
	when P8_08 = 2 then 'algunas veces?'
	when P8_08 = 3 then 'pocas veces?'
	when P8_08 = 4 then 'una vez?'
	when P8_08 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_08_1 = 1 then 'Nervios'
	when P9_08_2 = 1 then 'Miedo'
	when P9_08_3 = 1 then 'Estrés'	
	when P9_08_4 = 1 then 'Desconfianza'
	when P9_08_5 = 1 then 'Frustración'
	when P9_08_6 = 1 then 'Inseguridad'	
	when P9_08_7 = 1 then 'Enojo'
	when P9_08_8 = 1 then 'Nada'
	when P9_08_9 = 1 then 'Otro'
	when P9_08_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_08=1 AND P5_08_2 IS NOT NULL
-- SITUACION 8 - PERSONA 3
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Vigiló sus sitios o cuentas en Internet para causarle molestia o daño' as SITUACION,
case		
	when P4_08 = 1 then 'Si'
	when P4_08 = 2 then 'No'
	when P4_08 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_08_3 = 1 then 'Ex novio(a) / ex pareja'
	when P5_08_3 = 2 then 'Familiar'
	when P5_08_3 = 3 then 'Amigo(a)'	
	when P5_08_3 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_08_3 = 5 then 'Conocido(a) de poco trato'
	when P5_08_3 = 6 then 'Conocido(a) solo de vista'	
	when P5_08_3 = 7 then 'Desconocido(a)'
	when P5_08_3 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6_3,
case 
	when P6_08 = 1 then 'Hombre'
	when P6_08 = 2 then 'Mujer'
	when P6_08 = 3 then 'Hombre y mujer'
	when P6_08 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_08_3 = 1 then 'Enojo o frustración'
	when P7_08_3 = 2 then 'Deseo de venganza'
	when P7_08_3 = 3 then 'Por diversión'	
	when P7_08_3 = 4 then 'Odio o desprecio'
	when P7_08_3 = 5 then 'Envidia o celos '
	when P7_08_3 = 6 then 'Otro'	
	when P7_08_3 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_08 = 1 then 'muchas veces?'
	when P8_08 = 2 then 'algunas veces?'
	when P8_08 = 3 then 'pocas veces?'
	when P8_08 = 4 then 'una vez?'
	when P8_08 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_08_1 = 1 then 'Nervios'
	when P9_08_2 = 1 then 'Miedo'
	when P9_08_3 = 1 then 'Estrés'	
	when P9_08_4 = 1 then 'Desconfianza'
	when P9_08_5 = 1 then 'Frustración'
	when P9_08_6 = 1 then 'Inseguridad'	
	when P9_08_7 = 1 then 'Enojo'
	when P9_08_8 = 1 then 'Nada'
	when P9_08_9 = 1 then 'Otro'
	when P9_08_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_08=1 AND P5_08_3 IS NOT NULL
ORDER BY ID_ENCUESTA;

------------------------------------------------------------------------------------------------------------------------------
-- P4 SITUACION 9
-- En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación (NÚMERO DE SITUACIÓN)?
------------------------------------------------------------------------------------------------------------------------------

CREATE TABLE P4_SITUACION_9
AS
-- SITUACION 9 - PERSONA 1 
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Lo(a) provocó (molestó o retó) en línea para que reaccione de forma negativa' as SITUACION,
case		
	when P4_09 = 1 then 'Si'
	when P4_09 = 2 then 'No'
	when P4_09 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_09_1 = 1 then 'Ex novio(a) / ex pareja'
	when P5_09_1 = 2 then 'Familiar'
	when P5_09_1 = 3 then 'Amigo(a)'	
	when P5_09_1 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_09_1 = 5 then 'Conocido(a) de poco trato'
	when P5_09_1 = 6 then 'Conocido(a) solo de vista'	
	when P5_09_1 = 7 then 'Desconocido(a)'
	when P5_09_1 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_09 = 1 then 'Hombre'
	when P6_09 = 2 then 'Mujer'
	when P6_09 = 3 then 'Hombre y mujer'
	when P6_09 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_09_1 = 1 then 'Enojo o frustración'
	when P7_09_1 = 2 then 'Deseo de venganza'
	when P7_09_1 = 3 then 'Por diversión'	
	when P7_09_1 = 4 then 'Odio o desprecio'
	when P7_09_1 = 5 then 'Envidia o celos '
	when P7_09_1 = 6 then 'Otro'	
	when P7_09_1 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_09 = 1 then 'muchas veces?'
	when P8_09 = 2 then 'algunas veces?'
	when P8_09 = 3 then 'pocas veces?'
	when P8_09 = 4 then 'una vez?'
	when P8_09 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,	
case 
	when P9_09_1 = 1 then 'Nervios'
	when P9_09_2 = 1 then 'Miedo'
	when P9_09_3 = 1 then 'Estrés'	
	when P9_09_4 = 1 then 'Desconfianza'
	when P9_09_5 = 1 then 'Frustración'
	when P9_09_6 = 1 then 'Inseguridad'	
	when P9_09_7 = 1 then 'Enojo'
	when P9_09_8 = 1 then 'Nada'
	when P9_09_9 = 1 then 'Otro'
	when P9_09_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_09=1 AND P5_09_1 IS NOT NULL
-- SITUACION 9 - PERSONA 2
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION_2,
'Lo(a) provocó (molestó o retó) en línea para que reaccione de forma negativa' as SITUACION,
case		
	when P4_09 = 1 then 'Si'
	when P4_09 = 2 then 'No'
	when P4_09 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_09_2 = 1 then 'Ex novio(a) / ex pareja'
	when P5_09_2 = 2 then 'Familiar'
	when P5_09_2 = 3 then 'Amigo(a)'	
	when P5_09_2 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_09_2 = 5 then 'Conocido(a) de poco trato'
	when P5_09_2 = 6 then 'Conocido(a) solo de vista'	
	when P5_09_2 = 7 then 'Desconocido(a)'
	when P5_09_2 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_09 = 1 then 'Hombre'
	when P6_09 = 2 then 'Mujer'
	when P6_09 = 3 then 'Hombre y mujer'
	when P6_09 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_09_2 = 1 then 'Enojo o frustración'
	when P7_09_2 = 2 then 'Deseo de venganza'
	when P7_09_2 = 3 then 'Por diversión'	
	when P7_09_2 = 4 then 'Odio o desprecio'
	when P7_09_2 = 5 then 'Envidia o celos '
	when P7_09_2 = 6 then 'Otro'	
	when P7_09_2 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_09 = 1 then 'muchas veces?'
	when P8_09 = 2 then 'algunas veces?'
	when P8_09 = 3 then 'pocas veces?'
	when P8_09 = 4 then 'una vez?'
	when P8_09 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_09_1 = 1 then 'Nervios'
	when P9_09_2 = 1 then 'Miedo'
	when P9_09_3 = 1 then 'Estrés'	
	when P9_09_4 = 1 then 'Desconfianza'
	when P9_09_5 = 1 then 'Frustración'
	when P9_09_6 = 1 then 'Inseguridad'	
	when P9_09_7 = 1 then 'Enojo'
	when P9_09_8 = 1 then 'Nada'
	when P9_09_9 = 1 then 'Otro'
	when P9_09_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_09=1 AND P5_09_2 IS NOT NULL
-- SITUACION 9 - PERSONA 3
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Lo(a) provocó (molestó o retó) en línea para que reaccione de forma negativa' as SITUACION,
case		
	when P4_09 = 1 then 'Si'
	when P4_09 = 2 then 'No'
	when P4_09 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_09_3 = 1 then 'Ex novio(a) / ex pareja'
	when P5_09_3 = 2 then 'Familiar'
	when P5_09_3 = 3 then 'Amigo(a)'	
	when P5_09_3 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_09_3 = 5 then 'Conocido(a) de poco trato'
	when P5_09_3 = 6 then 'Conocido(a) solo de vista'	
	when P5_09_3 = 7 then 'Desconocido(a)'
	when P5_09_3 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6_3,
case 
	when P6_09 = 1 then 'Hombre'
	when P6_09 = 2 then 'Mujer'
	when P6_09 = 3 then 'Hombre y mujer'
	when P6_09 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_09_3 = 1 then 'Enojo o frustración'
	when P7_09_3 = 2 then 'Deseo de venganza'
	when P7_09_3 = 3 then 'Por diversión'	
	when P7_09_3 = 4 then 'Odio o desprecio'
	when P7_09_3 = 5 then 'Envidia o celos '
	when P7_09_3 = 6 then 'Otro'	
	when P7_09_3 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_09 = 1 then 'muchas veces?'
	when P8_09 = 2 then 'algunas veces?'
	when P8_09 = 3 then 'pocas veces?'
	when P8_09 = 4 then 'una vez?'
	when P8_09 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_09_1 = 1 then 'Nervios'
	when P9_09_2 = 1 then 'Miedo'
	when P9_09_3 = 1 then 'Estrés'	
	when P9_09_4 = 1 then 'Desconfianza'
	when P9_09_5 = 1 then 'Frustración'
	when P9_09_6 = 1 then 'Inseguridad'	
	when P9_09_7 = 1 then 'Enojo'
	when P9_09_8 = 1 then 'Nada'
	when P9_09_9 = 1 then 'Otro'
	when P9_09_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_09=1 AND P5_09_3 IS NOT NULL
ORDER BY ID_ENCUESTA;

------------------------------------------------------------------------------------------------------------------------------
-- P4 SITUACION 10
-- En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación (NÚMERO DE SITUACIÓN)?
------------------------------------------------------------------------------------------------------------------------------

CREATE TABLE P4_SITUACION_10
AS
-- SITUACION 10 - PERSONA 1 
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Le envió fotos o vídeos de contenido sexual que le molestaron' as SITUACION,
case		
	when P4_10 = 1 then 'Si'
	when P4_10 = 2 then 'No'
	when P4_10 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_10_1 = 1 then 'Ex novio(a) / ex pareja'
	when P5_10_1 = 2 then 'Familiar'
	when P5_10_1 = 3 then 'Amigo(a)'	
	when P5_10_1 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_10_1 = 5 then 'Conocido(a) de poco trato'
	when P5_10_1 = 6 then 'Conocido(a) solo de vista'	
	when P5_10_1 = 7 then 'Desconocido(a)'
	when P5_10_1 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_10 = 1 then 'Hombre'
	when P6_10 = 2 then 'Mujer'
	when P6_10 = 3 then 'Hombre y mujer'
	when P6_10 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_10_1 = 1 then 'Enojo o frustración'
	when P7_10_1 = 2 then 'Deseo de venganza'
	when P7_10_1 = 3 then 'Por diversión'	
	when P7_10_1 = 4 then 'Odio o desprecio'
	when P7_10_1 = 5 then 'Envidia o celos '
	when P7_10_1 = 6 then 'Otro'	
	when P7_10_1 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_10 = 1 then 'muchas veces?'
	when P8_10 = 2 then 'algunas veces?'
	when P8_10 = 3 then 'pocas veces?'
	when P8_10 = 4 then 'una vez?'
	when P8_10 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,	
case 
	when P9_10_1 = 1 then 'Nervios'
	when P9_10_2 = 1 then 'Miedo'
	when P9_10_3 = 1 then 'Estrés'	
	when P9_10_4 = 1 then 'Desconfianza'
	when P9_10_5 = 1 then 'Frustración'
	when P9_10_6 = 1 then 'Inseguridad'	
	when P9_10_7 = 1 then 'Enojo'
	when P9_10_8 = 1 then 'Nada'
	when P9_10_9 = 1 then 'Otro'
	when P9_10_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_10=1 AND P5_10_1 IS NOT NULL
-- SITUACION 10 - PERSONA 2
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION_2,
'Le envió fotos o vídeos de contenido sexual que le molestaron' as SITUACION,
case		
	when P4_10 = 1 then 'Si'
	when P4_10 = 2 then 'No'
	when P4_10 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_10_2 = 1 then 'Ex novio(a) / ex pareja'
	when P5_10_2 = 2 then 'Familiar'
	when P5_10_2 = 3 then 'Amigo(a)'	
	when P5_10_2 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_10_2 = 5 then 'Conocido(a) de poco trato'
	when P5_10_2 = 6 then 'Conocido(a) solo de vista'	
	when P5_10_2 = 7 then 'Desconocido(a)'
	when P5_10_2 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6,
case 
	when P6_10 = 1 then 'Hombre'
	when P6_10 = 2 then 'Mujer'
	when P6_10 = 3 then 'Hombre y mujer'
	when P6_10 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_10_2 = 1 then 'Enojo o frustración'
	when P7_10_2 = 2 then 'Deseo de venganza'
	when P7_10_2 = 3 then 'Por diversión'	
	when P7_10_2 = 4 then 'Odio o desprecio'
	when P7_10_2 = 5 then 'Envidia o celos '
	when P7_10_2 = 6 then 'Otro'	
	when P7_10_2 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_10 = 1 then 'muchas veces?'
	when P8_10 = 2 then 'algunas veces?'
	when P8_10 = 3 then 'pocas veces?'
	when P8_10 = 4 then 'una vez?'
	when P8_10 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_10_1 = 1 then 'Nervios'
	when P9_10_2 = 1 then 'Miedo'
	when P9_10_3 = 1 then 'Estrés'	
	when P9_10_4 = 1 then 'Desconfianza'
	when P9_10_5 = 1 then 'Frustración'
	when P9_10_6 = 1 then 'Inseguridad'	
	when P9_10_7 = 1 then 'Enojo'
	when P9_10_8 = 1 then 'Nada'
	when P9_10_9 = 1 then 'Otro'
	when P9_10_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_10=1 AND P5_10_2 IS NOT NULL
-- SITUACION 10 - PERSONA 3
UNION ALL
select
ID_ENCUESTA,
'En el último año, esto es, de octubre de 2019 a la fecha, dígame si por teléfono celular o Internet, ¿alguien realizó la situación...?' as P4,
1 as ID_SITUACION,
'Le envió fotos o vídeos de contenido sexual que le molestaron' as SITUACION,
case		
	when P4_10 = 1 then 'Si'
	when P4_10 = 2 then 'No'
	when P4_10 = 9 then 'No sabe/no responde'
	else 'Otro'
end P4_R,
'¿Quiénes realizaron la situación?' AS P5,
case 
	when P5_10_3 = 1 then 'Ex novio(a) / ex pareja'
	when P5_10_3 = 2 then 'Familiar'
	when P5_10_3 = 3 then 'Amigo(a)'	
	when P5_10_3 = 4 then 'Compañero(a) de clase / trabajo'
	when P5_10_3 = 5 then 'Conocido(a) de poco trato'
	when P5_10_3 = 6 then 'Conocido(a) solo de vista'	
	when P5_10_3 = 7 then 'Desconocido(a)'
	when P5_10_3 = 8 then 'Otro'
end as P5_R,
'Esta persona, ¿es hombre o mujer?' as P6_3,
case 
	when P6_10 = 1 then 'Hombre'
	when P6_10 = 2 then 'Mujer'
	when P6_10 = 3 then 'Hombre y mujer'
	when P6_10 = 9 then 'No sabe'
end as P6_R,
'¿Por qué cree que lo hizo?' as P7,
case 
	when P7_10_3 = 1 then 'Enojo o frustración'
	when P7_10_3 = 2 then 'Deseo de venganza'
	when P7_10_3 = 3 then 'Por diversión'	
	when P7_10_3 = 4 then 'Odio o desprecio'
	when P7_10_3 = 5 then 'Envidia o celos '
	when P7_10_3 = 6 then 'Otro'	
	when P7_10_3 = 9 then 'No sabe / no responde'		
end as P7_R,
'Esta situación, ¿ocurrió...' as P8,
case 
	when P8_10 = 1 then 'muchas veces?'
	when P8_10 = 2 then 'algunas veces?'
	when P8_10 = 3 then 'pocas veces?'
	when P8_10 = 4 then 'una vez?'
	when P8_10 = 9 then 'No sabe / no responde'
end as P8_R,
'¿Qué le provocó esta situación?' AS P9,
case 
	when P9_10_1 = 1 then 'Nervios'
	when P9_10_2 = 1 then 'Miedo'
	when P9_10_3 = 1 then 'Estrés'	
	when P9_10_4 = 1 then 'Desconfianza'
	when P9_10_5 = 1 then 'Frustración'
	when P9_10_6 = 1 then 'Inseguridad'	
	when P9_10_7 = 1 then 'Enojo'
	when P9_10_8 = 1 then 'Nada'
	when P9_10_9 = 1 then 'Otro'
	when P9_10_99 = 1 then 'No sabe / no responde'	
end as P9_R
from tbl_mociba2020 WHERE P4_10=1 AND P5_10_3 IS NOT NULL
ORDER BY ID_ENCUESTA;

------------------------------------------------------------------------------------------------------------------------------
--
------------------------------------------------------------------------------------------------------------------------------

CREATE TABLE P4_SITUACIONES
AS
SELECT
	* 
FROM
(
	SELECT * FROM P4_SITUACION_1 
	union all
	SELECT * FROM P4_SITUACION_2 
	union all
	SELECT * FROM P4_SITUACION_3 
	union all
	SELECT * FROM P4_SITUACION_4 
	union all
	SELECT * FROM P4_SITUACION_5 
	union all
	SELECT * FROM P4_SITUACION_6 
	union all
	SELECT * FROM P4_SITUACION_7 
	union all
	SELECT * FROM P4_SITUACION_8 
	union all
	SELECT * FROM P4_SITUACION_9 
	union all
	SELECT *  FROM P4_SITUACION_10
) AS A
ORDER BY ID_ENCUESTA;
```