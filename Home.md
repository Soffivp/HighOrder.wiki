 #  Higher Order Functions

 ## 1. Crear una función con nombre (integración) que use el método de Simpson para calcular el valor aproximado de cualquier función . Se recomienda analizar lo siguiente:
* ###  1. El tipo de dato que devolverá la función integración
> La función devuelve un Double
* ### 2. ¿Cuáles son los parámetros que recibe la función?
>La función recibe principalmente dos variables de tipo double
y una función de tipo double<p> 
`val fx = (a:Double) => - Math.pow(a,2) + 8*a -12`<p> 
`def integracion(a: Double, b: Double,f: (Double) => Double): Double = (b-a)*(f(a)+4*f((a+b)/2)+f(b))/6`<p> 
`fx(3)`<p> 
`integracion(3,5,fx)`<p> 

## 2. Aproxima el valor de las siguientes integrales definidas usando la función integración creada en el paso 1.
![m](https://github.com/Soffivp/HighOrder/blob/main/imagenes/ejercicio1.jpg) <p>
>La función Lambda fx cumple con las condiciones expuestas en el ejercicio. <p> 
`val fx = (a: Double) => - Math.pow(a,2) + 8*a -12`  <p> 
La siguiente función definida llamada integración realiza el calculo según lasa condiciones del método Simpson.<p> 
Esta función recibe principalmente 3 parámetros, a y b que son de tipo Double y f que es una función <p> 
`def integracion(a: Double, b: Double, f: (Double) => Double): Double = (b-a)*(f(a)+4*f((a + b)/2)+f(b))/6`  <p> 
Las siguientes líneas tienen la finalidad de llamar a las funciones y dar valores a las variables, además a través de ellas podemos confirmar el resultado de las mismas,, en este caso son a = 3, y b = 5. En este caso el resultado fue 7.33.<p>
`fx(3) `  <p> 
`integracion(3,5,fx)` <p> 

![m](https://github.com/Soffivp/HighOrder/blob/main/imagenes/ejercicio2.jpg) <p>
>La función Lambda fx cumple con las condiciones expuestas en el ejercicio. <p> 
`val fx = (a: Double) => Math.pow(a,2) * 3`  <p> 
La siguiente función definida llamada integración realiza el calculo según lasa condiciones del método Simpson.<p> 
Esta función recibe principalmente 3 parámetros, a y b que son de tipo Double y f que es una función <p> 
`def integracion(a: Double, b: Double, f: (Double) => Double): Double = (b-a)*(f(a)+4*f((a + b)/2)+f(b))/6`  <p> 
Las siguientes líneas tienen la finalidad de llamar a las funciones y dar valores a las variables, además a través de ellas podemos confirmar el resultado de las mismas. Los valores que toman a y b son los limites de la integral principal, en este caso son a = 0, y b = 2. En este caso el resultado fue 8.<p> 
`fx(0)`  <p> 
`integracion(0,2,fx)` <p> 

![m](https://github.com/Soffivp/HighOrder/blob/main/imagenes/ejercicio3.jpg) <p>
>La función Lambda fx cumple con las condiciones expuestas en el ejercicio. <p> 
`val fx = (a:Double) => a + 2 * Math.pow(a,2) - Math.pow(a,3) + 5 * Math.pow(a,4)`  <p> 
La siguiente función definida llamada integración realiza el calculo según lasa condiciones del método Simpson.<p> 
Esta función recibe principalmente 3 parámetros, a y b que son de tipo Double y f que es una función <p> 
`def integracion(a: Double, b: Double, f: (Double) => Double): Double = (b-a)*(f(a)+4*f((a + b)/2)+f(b))/6`  <p> 
Las siguientes líneas tienen la finalidad de llamar a las funciones y dar valores a las variables, además a través de ellas podemos confirmar el resultado de las mismas. Los valores que toman a y b son los limites de la integral principal, en este caso son a = -1, y b = 1. En este caso el resultado fue 4.666.<p> 
`fx(-1)`  <p> 
`integracion(-1,1,fx)` <p> 
![m](https://github.com/Soffivp/HighOrder/blob/main/imagenes/ejercicio4.jpg) <p>
>La función Lambda fx cumple con las condiciones expuestas en el ejercicio. <p> 
`val fx = (a:Double) => (2 * a + 1)/ ( Math.pow(a,2) + a)`  <p> 
La siguiente función definida llamada integración realiza el calculo según lasa condiciones del método Simpson.<p> 
Esta función recibe principalmente 3 parámetros, a y b que son de tipo Double y f que es una función <p> 
`def integracion(a: Double, b: Double, f: (Double) => Double): Double = (b-a)*(f(a)+4*f((a + b)/2)+f(b))/6`  <p> 
Las siguientes líneas tienen la finalidad de llamar a las funciones y dar valores a las variables, además a través de ellas podemos confirmar el resultado de las mismas. Los valores que toman a y b son los limites de la integral principal, en este caso son a = 1, y b = 2. En este caso el resultado fue 1.99999.<p> 
`fx(1)`  <p> 
`integracion(1,2,fx)` <p> 
![m](https://github.com/Soffivp/HighOrder/blob/main/imagenes/ejercicio5.jpg) <p>
>La función Lambda fx cumple con las condiciones expuestas en el ejercicio. <p> 
`val fx = scala.math.exp(a)`  <p> 
La siguiente función definida llamada integración realiza el calculo según lasa condiciones del método Simpson.<p> 
Esta función recibe principalmente 3 parámetros, a y b que son de tipo Double y f que es una función <p> 
`def integracion(a: Double, b: Double, f: (Double) => Double): Double = (b-a)*(f(a)+4*f((a + b)/2)+f(b))/6`  <p> 
Las siguientes líneas tienen la finalidad de llamar a las funciones y dar valores a las variables, además a través de ellas podemos confirmar el resultado de las mismas. Los valores que toman a y b son los limites de la integral principal, en este caso son a = 0, y b = 1. En este caso el resultado fue 1.71886.<p> 
`fx(0)`  <p> 
`integracion(0,1,fx)` <p> 
![m](https://github.com/Soffivp/HighOrder/blob/main/imagenes/ejercicio6.jpg) <p>
>La función Lambda fx cumple con las condiciones expuestas en el ejercicio. <p> 
`val fx = (a:Double) => 1 /  Math.sqrt(a-1)`  <p> 
La siguiente función definida llamada integración realiza el calculo según lasa condiciones del método Simpson.<p> 
Esta función recibe principalmente 3 parámetros, a y b que son de tipo Double y f que es una función <p> 
`def integracion(a: Double, b: Double, f: (Double) => Double): Double = (b-a)*(f(a)+4*f((a + b)/2)+f(b))/6`  <p> 
Las siguientes líneas tienen la finalidad de llamar a las funciones y dar valores a las variables, además a través de ellas podemos confirmar el resultado de las mismas. Los valores que toman a y b son los limites de la integral principal, en este caso son a = 2, y b = 3. En este caso el resultado fue 0.828848.<p> 
`fx(2)`  <p> 
`integracion(2,3,fx)` <p> 
![m](https://github.com/Soffivp/HighOrder/blob/main/imagenes/ejercicio7.jpg) <p>
>La función Lambda fx cumple con las condiciones expuestas en el ejercicio. <p> 
`val fx = (a:Double) => 1 /  (1 + Math.pow(a,2))`  <p> 
La siguiente función definida llamada integración realiza el calculo según lasa condiciones del método Simpson.<p> 
Esta función recibe principalmente 3 parámetros, a y b que son de tipo Double y f que es una función <p> 
`def integracion(a: Double, b: Double, f: (Double) => Double): Double = (b-a)*(f(a)+4*f((a + b)/2)+f(b))/6`  <p> 
Las siguientes líneas tienen la finalidad de llamar a las funciones y dar valores a las variables, además a través de ellas podemos confirmar el resultado de las mismas. Los valores que toman a y b son los limites de la integral principal, en este caso son a = 0, y b = 1. En este caso el resultado fue 0.783333.<p> 
`fx(0)`  <p> 
`integracion(0,1,fx)` <p> 

## 3. Calcula el error que se presenta en cada aproximación. El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido. 
**Ejercicio 1**
Resultado del error de aproximación: -0.00 <p> 
> `def errorAprox ( vobt: Double): Double =` <p> 
`val vesp = 7.33` <p> 
`(vesp - vobt).abs` <p> 
`errorAprox(integracion(3,5,fx))` <p> 

**Ejercicio 2**
Resultado del error de aproximación: 0.0 <p> 
> `def errorAprox ( vobt: Double): Double =` <p> 
`val vesp = 8` <p> 
`(vesp - vobt).abs` <p> 
`errorAprox(integracion(0,2,fx))` <p> 

**Ejercicio 3**
Resultado del error de aproximación: -1.333 <p> 
> `def errorAprox ( vobt: Double): Double =` <p> 
`val vesp = 3.333` <p> 
`(vesp - vobt).abs` <p> 
`errorAprox(integracion(-1,1,fx))` <p> 

**Ejercicio 4**
Resultado del error de aproximación: -0.00138<p> 
> `def errorAprox ( vobt: Double): Double =` <p> 
`val vesp = 1.09861` <p> 
`v(vesp - vobt).abs` <p> 
`errorAprox(integracion(1,2,fx))` <p> 

**Ejercicio 5**
Resultado del error de aproximación: 5.811518 <p> 
> `def errorAprox ( vobt: Double): Double =` <p> 
`val vesp = 1.71828` <p> 
`(vesp - vobt).abs` <p> 
`errorAprox(integracion(-1,1,fx))` <p> 

**Ejercicio 6**
Resultado del error de aproximación: 4.21850816 <p> 
> `def errorAprox ( vobt: Double): Double =` <p> 
`val vesp = 0.828427` <p> 
`(vesp - vobt).abs` <p> 
`errorAprox(integracion(2,3,fx))` <p> 

**Ejercicio 7**
Resultado del error de aproximación: 0.783333 <p> 
> `def errorAprox ( vobt: Double): Double =` <p> 
`val vesp = 0.785398` <p> 
`(vesp - vobt).abs` <p> 
`errorAprox(integracion(0,1,fx))` <p> 


