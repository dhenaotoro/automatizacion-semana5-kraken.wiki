# Ventajas Kraken

* Se pueden reutilizar los steps entre escenarios.
* Se pueden realizar pruebas de rendimiento si fuese el caso por la simultaneidad de escenarios.
* El proceso de la ejecución de las pruebas es bastante rápida. 
* Detecta los elementos de HTML con eficacia.
* Control de diferentes usuarios.
* Funciona tanto para móviles como para web

# Desventajas kraken

* Es complicado elegir el selector correcto por tanto puede llevar a test flaky.
* Para validar el assert en el then, se requiere de bastante tiempo de espera mientras la prueba se ejecuta, haciendo que se tarde el cierre de un test.
* La libreria esta acoplada a los selectores css de los elementos html.
* La configuración en windows de la herramienta de Kraken es bastante larga ya que requiere de configuración del android studio.
* La curva de aprendizaje es bastante larga, ya que se tuvo que familiarizarse con las funciones propias de kraken para seleccionar y también el uso de la librería chai para realizar expects a nivel de la sentencia Then.
* La interfaz grafica no es muy amigable y tiende a ser complicado detectar un error.






