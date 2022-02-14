## Ask A Manager Salary Survey 2021

### Variables en base de datos original.

A continuación se realizara una descripción de los campos originales del la encuesta se dará una descripción y el tipo de dato

#### How old are you?
##### Descripción:
Se encuentra el rango de edad en el cual se encuentra la persona que diligencia la encuesta. Esta se encuentra en 

Under 18 (debajo de 18 años)\
Entre 18 y 24\
Entre 25 y 34\
Entre 35  y 44\
Entre 45 y 54\
Entre 55 y 64\
65 or over (65 o más) 

Tipo de variable: Númerico

#### Industry
##### Descripción:
Se cuenta con las diferentes industrias a la que puede pertenecer una persona. La cual puede ser de transformación de materia prima, servicios, comercialización entre otros.
En la encuesta se tienen respuestas predeterminadas pero al final se encuentra un espacio de respuesta abierta por si no se perteneces a ninguna de las industrias de la lista 

Tipo de variable: Texto

#### Job title
##### Descripción:
Corresponde al título profesional que tiene la persona que responde la encuesta. Es una pregunta abierta 

Tipo de variable: Texto

#### Additional context on job title
##### Descripción:
Se pregunta al encuestado si el título del trabajo que ejerce necesita un contexto adicional.
Tipo de variable: Texto

#### Annual salary
##### Descripción:

Corresponde al salario anual que tiene la persona encuestada. Si trabaja a tiempo parcial o por horas, se ingresa un equivalente anual lo que ganaría si trabajara en el trabajo 40 horas a la semana, 52 semanas al año). 
Tipo de variable: Numérica

#### Other monetary comp
##### Descripción:
Se indica si la persona cuenta con una compensación monetaria adicional, si recibe por ejemplo, bonos o horas extras en un año promedio
Tipo de variable: Numérica


#### Currency
##### Descripción:
Se indica el tipo de moneda en la cual se dio escribió el salario.
Se puede elegir de dentro un listado de posibles opciones de moneda. En caso de no encontrarse la moneda en la lista se cuenta con una opción de respuesta Other (otro)

Tipo de variable: Texto

#### Currency - other
##### Descripción:
En este espacio la persona de la encuesta en caso de tener otro tipo de moneda puede escribir libremente el tipo de moneda en el cual ingreso el salario.

Tipo de variable: Texto

#### Additional context on income
##### Descripción:

Se pide información de un contexto adicional sobre los ingresos del encuestado 

Tipo de variable: Texto

#### Country
##### Descripción:
El encuestado responde desde que país trabaja.
Una pregunta abierta donde el usuario puede colocar el nombre del pais de cualquier manera

Tipo de variable: Texto

#### Country
##### Descripción:
El encuestado responde desde que país trabaja.
Una pregunta abierta donde el usuario puede colocar el nombre del pais de cualquier manera.

Tipo de variable: Texto

#### State
##### Descripción:

Si la persona vive en los Estados Unidos se pide indicar el estado donde trabajo

Tipo de variable: Texto

#### City
##### Descripción:
El encuestado escribe desde que ciudad trabaja

Tipo de variable: Texto

#### Overall years of professional experience
##### Descripción:
Se encuentra el rango de años de experiencia laboral profesional que tiene el encuestado en total
Tipo de variable: Numérica

#### Years of experience in field
##### Descripción:

Se encuentra el rango de experiencia laboral profesional que tiene en el campo en el que labora

Tipo de variable: Numérica

#### Highest level of education completed
##### Descripción:
Se indica el nivel más alto de nivel educación completado de un listado de opciones. Desde High School hasta PhD (Post doctorado)

Tipo de variable: Texto

#### Gender
##### Descripción:
Se encuentra con el que se encuentra identificado el encuestado (Tiene 4 opciones de respuesta)

Tipo de variable: Texto

#### Race
##### Descripción:

Se pide al encuestado que selecciona la raza a la cual pertenece esta opción cuenta con respuestas cerradas pero se pueden seleccionar varias de ellas 

Tipo de variable: Texto

## Variables Modeladas

* Salario_Anual_2:	Para llegar a esta variable que nos estandariza todos los salarios a pesos colombianos se tuvo que realizar tres pasos intermedios. El primero para todos los valores en EUROS y Dólares que fueran menores a 900 se multiplicaron por 1000. Luego se multiplicaron los salarios por la TRM del día 13 de febrero de 2022 y finalmente se dividió el resultado por 1000 para obtener números más pequeños. Abajo se encuentra el paso a paso.
Tipo de variable: Numérica
* Compensacion_2:	Se realiza el mismo procedimiento que con salario_anual_2 solo que ahora con el campo de compensaciones
Tipo de variable: Numérica 
* Salario+compensaciones:	Las la suma del resultado de los dos campos anteriores
Tipo de variable: Numérica


## paso a paso para actualizar los datos
Desde el Excel que se descarga con el resultado de la encuesta. Que se encuentran en el siguiente vinculo 
https://docs.google.com/spreadsheets/d/1IPS5dBSGtwYVbjsfbaMCYIWnOuRmJcbequohNxCyGVw/edit?resourcekey#gid=1625408792
Se debe realizar el siguiente procedimiento de limpieza 
Procedimientos de limpieza y modelado

1.	Se eliminan las filas que en los campos de “Currency” y “Currency – other” que se encuentren vacios y en cero ya que no sumiestran información para dar respuestas a las preguntas de salarios que se necesita
2.	Se eliminan los salarios que no se puedan estandarizar, es decir, los que no tengan un “Currency” y “Currency Other para realizar la conversión. Es decir que en “Currency” tengan Other y que “Currency Other” no tengan un tipo de moneda.
3.	Se estandarizan las monedas que están en el campo “Currency – other”. 
Ejemplo si la persona coloca “American Dollars” o “ Argentine Pesos” se deben cambias por “USD” y “ARS”
4.	Para los valores en dólares o en euros que se encuentren de bajo de los 900 se asumen que se debe multiplicar por 1000, por eso se encuentra una fórmula intermedia que realiza este calculo.\
![](https://github.com/alejamatu03/Salario/blob/main/punto4.png)\
 
5.	En tableu, para estandarizar las monedas a pesos colombianos se encuentran la siguiente formula, la cual se debe añadir si entra una moneda nueva 
Para realizar la formula se debe buscar en internet la tasa de cambio a Cop de cada moneda como se muestra a continuación \
 
![](https://github.com/alejamatu03/Salario/blob/main/punto5.png)\
6.	Para el campo de país y ciudad, Tableau nos da unas sugerencias de cuál podría ser la ubicación, adicionalmente si no lo encuentra deja realizar el cambio manualmente de la lista de nombres y ubicaciones que tiene la herramienta.\
 ![](https://github.com/alejamatu03/Salario/blob/main/punto6.png)\
7.	Para las industrias se realizaron grupos para agrupar a las industrias que fueran similares o tuvieran una función similar recortando la cantidad de nombre de este campo


## Tablero 
A continuación se encuentra el tablero desarrollado con la base de datos y sus transformaciones

![](https://github.com/alejamatu03/Salario/blob/main/WhatsApp%20Image%202022-02-14%20at%206.36.22%20PM.jpeg)\

https://public.tableau.com/app/profile/miryam.alejandra.maturana/viz/Paises_16448819913330/Dashboard1?publish=yes