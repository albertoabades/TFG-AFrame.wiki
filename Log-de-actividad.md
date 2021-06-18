***
Tarea del día
> 01/05/2021:
* Descarga y vistazo de artículos sobre el estado del arte de la visualización de redes.
* Consulta al profesor Jesús González Barahona para la generación de líneas desde el .js
* Búsqueda adicional de artículos sobre el estado del arte en scholar.google.com
* Duración aproximada: 3 horas
> 03/05/2021:
* Búsqueda de artículos para ver el estado del arte
* Duración aproximada: 1.5 horas
> 04/05/2021:
* Enlaces creados con cilindros desde el .js, (sólo uno). 
* Revisión de fórmulas de cálculo de ángulos.
* Revisión de lectura de matrices en js para sacar los valores de todos los del array.
* Duración aproximada: 1.5 horas
> 08/05/2021
* Matriz para los enlaces creados con cilindros, red de ejemplo completa desde el js.
* Búsqueda de artículos para ver el estado del arte.
* Subida a Git los papers interesantes encontrados.
* Duración aproximada: 2 horas
> 16/05/2021
* Cambio en el algoritmo de la generación de cilindros para calcular la distancia entre dos router y crearlo con el tamaño adecuado. Se recuperan las coordenadas de los routers a partir de sus ID y se hace el cálculo de la distancia.
* Al realizar estos cambios me ha surgido un problema en la recuperación de las coordenadas, se guarda correctamente el objeto pero no recupero correctamente las coordenadas. He escrito un correo al profesor Barahona para ver si me puede echar una mano.
* Duración aproximada: 2 horas
> 19/05/2021
* Pruebas de la solución de Jesús Barahona al problema de las coordenadas (no ha funcionado).
* Búsqueda de la solución y pruebas para el problema de las coordenadas.
* Duración aproximada: 2 horas
> 20/05/2021
* Reunión con Pedro.
* Revisar las inherited properties de los objetos en javascript para recuperar los valores correctamente
* Duración aproximada: 2 horas
> 21/05/2021
* Revisar las inherited properties de los objetos en javascript para recuperar los valores correctamente.
* Duración aproximada: 2.5 horas
> 23/05/2021
* Revisar las inherited properties de los objetos en javascript para recuperar los valores correctamente
* Comentar los archivos .js.
* Generar por separado los .html y .js que funcionan desde una matriz de datos y los .html y .js que recuperan posiciones a partir de IDs y no funcionan correctamente.
* Subir los archivos a la carpeta de Github.
* Crear el README.md con los pasos para cargar en el navegador los diferentes HTML.
* Duración aproximada: 4 horas
> 24/05/2021
* Revisar el TFG de Alejandro para intentar encontrar la solución al problema de recuperar las coordenadas.
* Duración aproximada: 1.5 horas
> 25/05/2021
* Analizar el TFG de Alejandro para entender la forma en la que utiliza A-Frame y el DOM para ver si necesito cambiar mi forma de usarlo.
* Duración aproximada: 2 horas
> 26/05/2021
* Analizar el TFG de Alejandro para entender la forma en la que utiliza A-Frame y el DOM para ver si necesito cambiar mi forma de usarlo.
* Duración aproximada: 2 horas
> 29/05/2021
* Pruebas de adaptación del código del TFG de Alejandro para crear una única caja y recuperar sus coordenadas. No funciona.
* Duración aproximada: 3 horas.
> 31/05/2021
* Tras varias pruebas de adaptación del código de Alejandro he llegado a dos escenarios distintos en el que en cada uno funciona una cosa diferente:
1. Creo un cubo, se pinta correctamente en el browser y trato de recuperar sus coordenadas y su escala, me devuelve algo que parecen valores por defecto y no las que yo le he asignado.
2. Creo un cubo, en el inspector aparece como una entidad más pero no aparece pintado en el browser, trato de recuperar, y lo consigo, las coordenadas y la escala que yo le he asignado en la creación.
* Reunión con Pedro para punto de control del estado de avance con el problema de las coordenadas.
* Subida Github de los archivos necesarios para ejecutar los dos escenarios a los que he llegado.
* Exposición en un correo para el profesor Jesús del problema al que me enfrento y los escenarios a los que he llegado y así ver si puede ayudarme a encontrar una solución.
* Duración aproximada: 4 horas.
> 03/06/2021
* Seguir probando cambios sobre los dos escenarios que he creado para ver si consigo solucionar los problemas.
* Duración aproximada: 2 horas.
> 08/06/2021
* Seguir probando cambios sobre los dos escenarios que he creado para ver si consigo solucionar los problemas.
* Duración aproximada: 2 horas.
> 09/06/2021
* Reunión con Jesús.
* Búsqueda de información sobre lectura y formato de archivos JSON.
* Duración aproximada: 2 horas.
> 10/06/2021
* Leer un fichero JSON y pintarlo por consola, de momento es un fichero JSON genérico que no tiene relación con el objetivo del TFG.
* Duración aproximada: 1.5 horas.
> 11/06/2021
* Reunión con Pedro.
* Poner en marcha la máquina virtual con la OVA que ha preparado Pedro.
* Revisar los errores que me ha dado tras arrancar la máquina virtual.
* Duración aproximada: 3.5 horas
> 12/06/2021
* Solucionar los errores que me he encontrado al arrancar la máquina virtual.
* Arrancar mininet en la máquina virtual y probar diferentes escenarios.
* Me he encontrado diferentes problemas para recuperar los JSON de la máquina virtual y bajarlos a mi ordenador para trabajar offline.
* Solucionar los diferentes problemas que me he encontrado.
* Diseñar el esqueleto de la memoria y enviárselo a Pedro para que dé el OK
* Duración aproximada: 5 horas
> 13/06/2021
* Descargar dos tipos de JSON (switches y links) para trabajar offline.
* Leer los JSON desde el .js y analizar la estructura para poder trabajar con ella.
* Seleccionar como JSON definitivo el de links, ya que tiene toda la información disponible.
* Diseñar sobre papel diferentes algoritmos para leer y discriminar la información del JSON. Faltaría desarrollarlo.
* Revisar la plantilla de Gregorio para la memoria e ir rellenando algunos campos sencillos.
* Duración aproximada: 6 horas
> 16/06/2021
* Desarrollar la lógica para generar coordenadas
* Desarrollar la lógica para crear un objeto del que recuperar las coordenadas para pintar los cubos y los enlaces
* Probar con con el escenario de links con el JSON recuperado del escenario tree_depth=3
* Duración aproximada: 2 horas
> 17/06/2021
* Descargar de la máquina virtual los JSON del resto de escenarios.
* Probar todos los escenarios (a lo mejor hay que cambiar la lógica de generación de coordenadas).
* Generar un html para cada JSON y subirlo a Github.
* Revisar para descargar los scripts en lugar de tenerlos como URL. (Posible solución)
* Duración aproximada: 3 horas
> 18/06/2021
* Descargar los scripts de aframe.min.js y aframe-extras.min.js para mantenerlos en local y no depender de la URL
* Adaptar los html para que lea los scripts de manera local
* Cambiar la jerarquía de archivos
* Buscar información sobre las tecnologías usadas para completar la memoria.
* Duración aproximada: 2.5 horas
***
Reuniones
> 28/04/2021
* Crear esta Wiki
* Buscar cómo está el estado del arte para la visualización de redes
* Agregar en la wiki los documentos encontrados
* Revisar por parte de Pedro la interfaz del controlador para acceder a los datos desde el .js y explicarlo el próximo día
* Contar el próximo día qué hacen los diferentes .js
> 20/05/2021
* Revisar el problema con la recuperación de las posiciones de los routers.
* Posible solución: revisar las inherited properties de los objetos en javascript
* Limitar la funcionalidad debido al tiempo reducido para terminarlo, una vez terminada la funcionalidad básica tratar de incluir pequeñas mejoras hasta el momento de la entrega.
> 31/05/2021
* Ver el punto en el que estaba con el problema de recuperar las coordenadas de un objeto ya creado.
* Quedar en mandar un correo al profesor Jesús para que me ayude con los dos escenarios a los que había llegado.
> 09/06/2021 (Jesús)
* Hablar sobre el formato aproximado de la memoria y cómo abordarla, ver plantilla en LATEX para escribir la memoria.
* Consejo sobre crear un objeto que sea un array de arrays y a partir de ahí obtener los datos para pintar la escena.
* Recomendaciones para hacer una lectura de un fichero JSON.
> 11/06/2021
* Explicación de cómo funciona mininet y pasos para arrancarlo en la máquina virtual y cómo se pueden recuperar los distintos JSON para obtener información de los escenarios.
* Hablar sobre la memoria, poner la tarea de diseñar el esqueleto de la memoria y enviárselo a Pedro antes del lunes.
***
Documentación encontrada
1. WEBS:
* https://aframe.io/
* https://jgbarah.github.io/aframe-playground/
* https://github.com/andreasplesch/aframe-meshline-component

2. DOCS:
* https://github.com/albertoabades/TFG-AFrame/tree/main/Estado_del_arte