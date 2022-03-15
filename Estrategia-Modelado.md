Para el modelado de datos, se considero que la mejor estrategia para manipular los datos era generar un dataset por cada pregunta del formulario.

Esto debido a que cualquier persona que no este familiarizada con el proyecto podrá acceder de formal ágil a las métricas de más importancia del estudio, ya que el dataset original (contiene más de 200 campos) podría ser abrumador para cualquiera aún con la documentación adecuada.

Esto se hace para las preguntas 1 a la 3 y de la 10 a la 12.

Para la pregunta 4 a la 9 se eligió una estrategia diferente debido a la forma en que esta estructurada ejemplo:

La pregunta 4 describe 10 situaciones: 
> 1. Le envió mensajes ofensivos, con insultos o burlas   
> 2. Le hizo llamadas ofensivas, con insultos o burlas. 
> 3. Publicó información personal, fotos o vídeos (falsos o verdaderos) de usted para dañarlo(a).
> 4. Lo(a) criticó en línea por su apariencia (forma de vestir, tono de piel, peso, estatura, etc.) o clase social 
> 5. Le hizo insinuaciones o propuestas de tipo sexual que le molestaron.
> 6. Se hizo pasar por usted para enviar información falsa, insultar o agredir a otras personas.
> 7. Lo(a) contactó con nombres falsos para molestarle o dañarle.
> 8. Vigiló sus sitios o cuentas en Internet para causarle molestia o daño.
> 9. Lo(a) provocó (molestó o retó) en línea para que reaccione de forma negativa.
> 10. Le envió fotos o vídeos de contenido sexual que le molestaron.


Para cada una de las situaciones descrita se tienen 5 preguntas:
> 5. ¿Quiénes realizaron la situación número (RESPUESTA EN PREGUNTA 4)?
> 6. Esta persona, ¿es hombre o mujer?
> 7. ¿Por qué cree que lo hizo (RESPUESTA EN PREGUNTA 5)?
> 8. Esta situación, ¿ocurrió...
> 9. De la tarjeta 3, dígame ¿qué le provocó esta situación?


Y esta combinación se multiplica por las 3 personas que pudieron ocasionar la situación de acoso.

Lo que genera una combinación de 180 posibles respuestas (campos), todos estos datos se concentran en un solo dataset llamado P4_Situaciones para poderlo trabajar de forma independiente de las demás preguntas.

Por último se tiene un dataset de datos demográficos que permite conocer los estratos donde se desarrollan estas situaciones.


Para trabajar todos estos datos se desarrolló un ELT (Extract Load Transform)

**1. Se extrajeron la datos del sitio web**

**2. Se cargaron los datos en una base de datos en PosgreSQL**

**3. Se transformaron los datos con script en SQL**

Cada Dataset incluye:

1. Un campo identificador que sirve para relacionar las repuestas de todas las preguntas
2. Un campo con la cita textual de la pregunta realizada
3. Y un campo con la respuesta asentada en la encuesta