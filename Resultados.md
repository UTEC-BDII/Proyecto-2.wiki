Para comprobar los resultados obtenidos por el programa se hicieron las pruebas sobre un dominio de 868 tweets obtenidos al realizar la recuperación con el tracker por un periodo de 5 minutos (300 segundos). 

[[imgs/res1.png]]

Como se puede ver en la foto de arriba la consulta que se hizo en lenguaje natural es "lapadula es anticomunista". De este consulta se eliminará la palabra "es" pues se considera un stopword. Entonces, quedarán las palabras "lapadula" y "anticomunista" como keywords. Después, en los resultados de la consulta se lee el tweet "Gianluca Lapadula es anticomunista." como el primer resultado (mayor score entre los tweets relevantes). Esto esta bien pues este tweet es el unico que tiene las palabras clave "lapadula" y "anticomunista". Este tweet es más informativo que los demas tweets recuperados pues los demás solo tienen la palabra clave "lapadula". Como el primer resultado tiene las dos palabras claves que se buscan, este tendra más informatividad.

[[imgs/res2.png]]

[[imgs/res3.png]]