###  Cliente(C++)
El cliente se conecta al servidor por medio de una conexión json, desde el cliente es que los usuarios pueden ingresar los comandos al manejador de versiones y subir los archivos que desean almacenar o modificar. 

###  Servidor
El servidor se conecta mediante un objeto js de conexión, y la base de datos dependiendo de qué se quiera subir es el tipo de dato que le llega, para el archivo inicial se sube el archivo y para los cambios realizados están en un JSON con los cambios comprimidos por el Huffman.