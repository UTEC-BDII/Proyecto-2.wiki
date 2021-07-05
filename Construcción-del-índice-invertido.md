## Estructura de la clase
El índice invertido se implementó a través de la clase InvertedIndex, la cual cuenta con cuatro atributos y seis métodos (sin contar el constructor).

Los atributos considerados son los siguientes:
* **filename:** Es una variable de tipo string. Contiene el nombre del archivo de texto en el que se va a guardar el índice (correspondiente al atributo index). Es asignado al instanciar la clase.
* **normsfile:** Es una variable de tipo string. Contiene el nombre del archivo de texto en el que se va a guardar las normas de los tweets (correspondiente al atributo norms). Es asignado al instanciar la clase.
* **index:** Es un diccionario. Mapea todos los términos en la colección (luego de aplicar el preprocesamiento) con otro diccionario que contiene el peso idf del término bejo el key "idf" y su lista de publicaciones bajo el key "pub", esta última esta compuesta por pares que contienen el id del tweet en el que aparece el término y el peso tf ya suavizado correspondiente.
* **norms:** Es un diccionario. Mapea los ids de los tweets con sus normas respectivas las cuales se calculan en base al contenido de estos una vez hecho el preprocesamiento.

Los métodos implementados son los siguientes:
* **createIndex:** Construye el índice index en base a un diccionario tweets que mapea un id único por tweet a su contenido correspondiente generado por la función readData. Llama a las funciones getNorms y save.
* **getNorms:** Recibe como parámetro el diccionario de tweets generado en createIndex. Para cada lista en el diccionario, aplica las funciones getTFIDF y computeNorm para computar las normas de cada tweet y asignarlas al diccionario de normas norms.
* **load:** Lee el archivo de texto filename y en base a este construye el índice index. Notifica de errores al trabajar con el archivo. Llama a la función loadNorms.
* **loadNorms:** Lee el archivo de texto normsfile y en base a este construye el diccionario de normas norms. Notifica de errores al trabajar con el archivo.
* **save:** Escribe el índice index en el archivo de texto filename. Notifica de errores al trabajar con el archivo. Llama a la función saveNorms.
* **saveNorms:** Escribe el diccionario de normas norms en el archivo de texto normsfile. Notifica de errores al trabajar con el archivo.

## Construcción del índice
Para construir el índice se llama a la función createIndex de la clase InvertedIndex. 

Lo primero que se hace es asignar a la variable tweets el valor retornado por la función readData. Esta función lee el diccionario data, el cual contiene todos los tweets recuperados por el tracker leídos desde el archivo json generado, y por cada tweet extrae el campo que corresponde al texto (en caso sea un retweet, toma el texto retweeteado). Sobre el texto extraído se le aplica la función getTerms (preprocesamiento) y el resultado se agrega a un diccionario que lo mapea con un id y que al finalizar la función es retornado.

Una vez hecho esto, concatenamos las listas correpondientes a los términos de cada tweet, guardamos el resultado en un set para eliminar los repetidos y lo ordenamos en orden alfabético. Por cada término en el set creado recorremos la lista de términos de todos los tweets y, si el término está en la lista, agregamos el id del tweet a la lista de publicaciones del término con su respectivo peso tf ya suavizado. Luego, calculamos el idf y lo agregamos junto con la lista de publicaciones como un diccionario al índice.

## Cálculo de las normas
El cálculo de las normas se hace a través de la función getNorms, la cual aplica las funciones getTFIDF y computeNorm sobre cada lista de términos de los tweets. Los resultados son asignados a la entrada correspondiente al id del tweet en el diccionario norms.

La función getTFIDF recibe como parámetros una lista de términos, un diccionario que corresponde al índice y el id de un documento o tweet (en el caso de una consulta, este valor es -1) y retorna la lista de pesos tf-idf correspondiente a la lista de términos. Primero, construye una nueva lista a partir de la que recibe pero removiendo los términos repetidos y manteniendo el orden de la lista original. Por cada término en esta nueva lista, si la lista corresponde a un documento (docID es diferente de -1) se extrae el peso tf previamente calculado al crear el índice. En caso se aplique la función sobre una consulta, se calcula el tf contando las veces que el término se repite en la lista original y se suaviza con un logaritmo para obtener el peso. Luego, se obtiene el idf del término previamente calculado del índice teniendo en cuenta que es el mismo sin importar si se aplica sobre un documento o una consulta (en caso el término no esté en el diccionario, su idf es 0). Finalmente, se multiplican el peso tf y el idf para obtener el peso tf-idf que es agregado a la lista resultante. 

La función computeNorm recibe una lista de pesos tf-idf, la transforma en un array de numpy y aplica sobre este la función de la misma librería linalg.norm, la cual computa la norma buscada.