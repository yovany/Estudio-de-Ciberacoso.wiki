### Script de transformación para los datos Demográficos
```SQL
create table ENTIDAD ( 
	Clave INT,
	Estado VARCHAR(60),
	Estado_Abreviado VARCHAR(60),
	Pob_total INT,
	Pob_masculina INT,
	Pob_femenina INT,
	Total_viviendas_habitadas INT
);

copy ENTIDAD from '/Users/yovany/Documents/MIAD/Storytelling/Datos Proyecto/catun_entidad.csv' delimiter ',' ;

create  table tbl_demograficos
as
select
	ID_ENCUESTA,
	ESTADO,
	ESTADO_ABREVIADO,
	EDAD, 
	CASE
		WHEN DOMINIO='U' THEN 'Población urbana'
		WHEN DOMINIO='R' THEN 'Población rural'
	END AS TIPO_POBLACION,
	CASE
		WHEN TLOC=1 THEN '100,000 y más habitantes'
		WHEN TLOC=2 THEN '15,000 a 99,999 habitantes'
		WHEN TLOC=3 THEN '2,500 a 14,999 habitantes'
		WHEN TLOC=4 THEN 'menor a 2500 habitantes'
	END AS TAMAÑO_LOCACION,
	CASE
		WHEN ESTRATO='1' THEN 'Bajo'
		WHEN ESTRATO='2' THEN 'Medio bajo'
		WHEN ESTRATO='3' THEN 'Medio alto'
		WHEN ESTRATO='4' THEN 'Alto'
	END AS ESTRATO,
	CASE
		WHEN SEXO=1 THEN 'Hombre'
		WHEN SEXO=2 THEN 'Mujer'
	END AS SEXO,
	CASE
		WHEN TLOC='0' THEN 'Ninguno'
		WHEN TLOC='1' THEN 'Preescolar o kínder'
		WHEN TLOC='2' THEN 'Primaria'
		WHEN TLOC='3' THEN 'Secundaria'
		WHEN TLOC='4' THEN 'Normal básica'
		WHEN TLOC='5' THEN 'Estudio técnico terminal con secundaria'
		WHEN TLOC='6' THEN 'Preparatoria o bachillerato'
		WHEN TLOC='7' THEN 'Estudio técnico superior con preparatoria terminada'		
		WHEN TLOC='8' THEN 'Licenciatura o ingeniería'		
		WHEN TLOC='9' THEN 'Especialidad'		
		WHEN TLOC='10' THEN 'Maestría'		
		WHEN TLOC='11' THEN 'Doctorado'		
		WHEN TLOC='99' THEN 'No sabe'		
	END AS NIVEL
from tbl_mociba2020 as a
inner join ENTIDAD as b
on a.ent=b.clave
order by ID_ENCUESTA

```