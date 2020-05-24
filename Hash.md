A las funciones hash también se les llama funciones resumen o funciones digest.
Tiene como entrada un conjunto de elementos, que suelen ser cadenas, y los convierte en un rango de salida finito, normalmente cadenas de longitud fija. La idea básica de un valor hash es que sirva como una representación compacta de la cadena de entrada. Por esta razón se dice que estas funciones resumen datos del conjunto dominio.

Este sistema de criptografía usa algoritmos que aseguran que con la respuesta (o hash) nunca se podrá saber cuales han sido los datos insertados, lo que indica que es una función unidireccional. Sabiendo que se puede generar cualquier resumen a partir de cualquier dato nos podemos preguntar si se podrían repetir estos resúmenes (hash) y la respuesta es que teóricamente si, podría haber colisiones, ya que no es fácil tener una función hash perfecta (que consiga que no se repita la respuesta), pero esto no supone un problema, ya que si se consiguieran (con un buen algoritmo) dos hash iguales los contenidos serían totalmente distintos.

### Ejemplo de codificación hash

Según un generador online de hash SHA-1 (SHA-1 es una de las funciones hash más ampliamente utilizadas en la informática, junto con MD 5 y SHA-2) el hash de brian es: _760e7dab2836853c63805033e514668301fa9c47_. En cambio el hash SHA-1 para “brain” (cerebro), siempre según el generador online de hash SHA-1, es _8b9248a4e0b64bbccf82e7723a3734279bf9bbc4_. Como puedes ver, estas dos series son muy diferentes, a pesar de que la diferencia entre el nombre “Brian” y la palabra “brain”, radica en la disposición de dos vocales consecutivas (‘ia’ y ‘ai’, respectivamente). 


### Tipos de algoritmos Hash implementados en criptoKit:
* MD5 (es un algoritmo de reducción criptográfico de 128 bits. Su cifrado es representado típicamente como un número de 32 símbolos hexadecimales)
* SHA1 (produce una salida resumen de 160 bits (20 bytes) de un mensaje que puede tener un tamaño máximo de 2^64 bits, y se basa en principios similares a los algoritmos de resumen de mensaje MD4 y MD5)

### Codificadores online
http://www.sha1-online.com/
MD5: https://www.md5hashgenerator.com/


### Fuentes
https://es.wikipedia.org/wiki/Funci%C3%B3n_hash
https://www.genbeta.com/desarrollo/que-son-y-para-que-sirven-los-hash-funciones-de-resumen-y-firmas-digitales
https://latam.kaspersky.com/blog/que-es-un-hash-y-como-funciona/2806/