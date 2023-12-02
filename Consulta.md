# Ingreso de datos por teclado en Python
## Qué función tiene Input?
### En si este permite obtener un texto escrito por teclado de parte del usuario. Al llegar a la función el programa se pausa hasta que el usuario ingrese algo por teclado y presione "enter", de esta manera continuando el programa pero ahora con información ingresada. Como se muestra en el siguiente ejemplo:
![image](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Aldrin-Dux/assets/147664340/f9ea8252-3f43-4c5f-9180-d33f63d597d9)
### En caso de preferir que se escriba la respuesta después de la pregunta y no debajo de esta, entonces se puede utilizar la opción de poner end en la función print() que indica el carácter o caracteres a utilizar en vez del salto de linea. Para que no salga pegado se añade un espacio en banco al final de la pregunta para que se presente de forma correcta al escribir. Por ejemplo:
![image](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Aldrin-Dux/assets/147664340/11db8900-40e5-4394-86bd-116949ec95c0)
### como se puede notar al inicio escribe todo junto, pero añadiendo el espacio se arregla
## Conversión de tipos
### Predeterminadamente, la función input() convierte la entrada en una cadena, aunque escribamos un número, lo cual genera que pareciera que todo va bien pero a la hora de hacer una operación con estos números ingresados, no serán ni enteros ni decimales sino cadenas por ende saldrá un error. Por ejemplo:
![image](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Aldrin-Dux/assets/147664340/87b95281-9019-4c05-bfe1-7e8d21357ab9)
### El error a producir será que en si en el ejemplo 10 más 20 son 30, claro esto en una operación con números, pero al solo ingresar con input se suman cadenas por ende no serán 30 sino 1020 lo cual es una respuesta errónea. Para arreglar este problema se debe utilizar la función int() de la forma:
![image](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Aldrin-Dux/assets/147664340/3edd504a-ec86-40d1-b221-fceb7261f5dc)
### Ahora, si queremos ingresar números decimales se utiliza la función float() de la siguiente forma:
![image](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Aldrin-Dux/assets/147664340/777870e6-6b4d-441f-8ada-2ad5b24a13a5)
# Bibliografía:
https://www.youtube.com/watch?v=xOVDXoBRkd0
# Condicionales en Python y ciclo while en Python
## El bucle while
### Este bucle permite el repetir un el proceso de una o mas instrucciones siempre cuando una condición sea verdadera
## Sintaxis:
![image](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Aldrin-Dux/assets/147664340/28af30c1-0f37-4166-adea-e7ca5c449cd4)
### El ejemplo indicado nos da a entender que:
#### * Primero se pone una condicional la cual se debe cumplir para ingresar al cuerpo del bucle, este se puede repetir de forma indeterminada, determinada o ninguna vez
##### * indeterminada: cuando la condicional se cumple siempre y se crea un bucle infinito
##### * determinada: cuando la condicional se cumple hasta cierto punto de 1 a n veces dependiendo la ejecución del cuerpo de este
##### * ninguna vez: cuando la condicional no se cumple ni una sola vez dando así que no se ejecute nada
# IF ELIF ELSE
## Sintaxis:
![image](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Aldrin-Dux/assets/147664340/6a97c59f-5ae8-40ed-b241-ef7116a5fb95)
### Mediante el ejemplo se puede entender como funciona esto:
#### Para ejecutar esto se debe saber su construcción que es lo siguiente
#### * La condición se evalúa siempre: como se puede ver en el IF o ELIF hay dos condiciones, si el numero ingresado cumple esta toda la líneas que estén debajo hasta que la condicional finalice serán ejecutadas
#### * Si el resultado es verdadero en las condicionales se cumple lo que este en la sentencia, en caso dos condicionales se cumplan, esta se ingresara en el que pase primero, digamos, se ingresa un numero y la condicional del IF que va primero se cumple esta ingresara a la ejecución de líneas de las demás, si hay después un ELIF que también se cumpla su condición, esta no será tomada en cuenta ya que al finalizar la primera condición esta se dirige al final de todas IF y ahí termina
#### * Si el resultado en las condicionales el falso, este solo saltara y seguirá la sentencia hasta llegar al final, en caso se encuentre un ELSE se cumplirá la sentencia de este, debido a que no hay condición ingresara de una.
# Bibliografía:
https://www.youtube.com/watch?v=-kFBwApYVtA


