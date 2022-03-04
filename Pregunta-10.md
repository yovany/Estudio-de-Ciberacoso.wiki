### Script de transformación para la Pregunta 10
```SQL
CREATE TABLE P10
AS
select
	ID_ENCUESTA,
	'¿Qué medidas ha tomado ante la(s) situación(es) que vivió (vive)?' as P10,
	case 
		when P10_1 = 1 then 'Bloquear (a la persona, cuenta o página)'
		when P10_2 = 1 then 'Cambiar o cancelar número telefónico, cuenta o contraseña'
		when P10_3 = 1 then '́Eliminar la publicación, el mensaje o vídeo'	
		when P10_4 = 1 then 'Hablar con la persona'
		when P10_5 = 1 then 'Denunciar ante el Ministerio Público o policía'
		when P10_6 = 1 then 'Reportar con el proveedor del servicio o plataforma'	
		when P10_7 = 1 then 'Informar a una persona (padres, amigos, etcétera) '
		when P10_8 = 1 then 'Ignorar o no contestar '
		when P10_9 = 1 then 'Otro'
		when P10_99 = 1 then 'No sabe / no responde'		
	end as P10_R
from tbl_mociba2020 ORDER BY ID_ENCUESTA;
```