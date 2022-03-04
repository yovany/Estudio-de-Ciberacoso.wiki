### Script de transformación para la Pregunta 2

```SQL
CREATE TABLE P2
AS
select
	ID_ENCUESTA,
	'¿Qué medidas de seguridad realiza?' AS P2,
	'Crear o poner contraseñas (claves, huella digital, patrón, etcétera)' AS P2_R
from tbl_mociba2020 WHERE P2_1=1
UNION ALL
select
	ID_ENCUESTA,
	'¿Qué medidas de seguridad realiza?' AS P2,
	'Instalar o actualizar programas antivirus, cortafuegos o antiespías' AS P2_R
from tbl_mociba2020 WHERE P2_2=1
UNION ALL	
select
	ID_ENCUESTA,
	'¿Qué medidas de seguridad realiza?' AS P2,
	'Bloquear ventanas emergentes del navegador' as P2_R
from tbl_mociba2020 WHERE P2_3=1
UNION ALL	
select
	ID_ENCUESTA,
	'¿Qué medidas de seguridad realiza?' AS P2,
	'Cambiar periódicamente las contraseñas'AS P2_R
from tbl_mociba2020 WHERE P2_4=1
UNION ALL	
select
	ID_ENCUESTA,
	'¿Qué medidas de seguridad realiza?' AS P2,
	'No abrir ni guardar archivos que envían personas desconocidas'AS P2_R
from tbl_mociba2020 WHERE P2_5=1
UNION ALL	
select
	ID_ENCUESTA,
	'¿Qué medidas de seguridad realiza?' AS P2,
	'Otra'AS P2_R
from tbl_mociba2020 WHERE P2_6=1;
```