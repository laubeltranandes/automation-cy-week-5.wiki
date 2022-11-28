Como estructura del proyecto se definen 3 carpetas importantes para la creación de escenarios de pruebas aleatorias, como se visualiza en la imagen podemos encontrar dentro del feature todos los escenarios correspondientes a cada prueba aleatoria (apriori-data , apriori-pseudo-aleatorio , datos-aleatorios) con sus respectivos steps
![image](https://user-images.githubusercontent.com/111259182/204167665-3ce29912-2582-4ecd-872c-6aa79c0b2fc6.png)

## Pruebas Apriori-data

Dentro del aplicativo de mockarro se genera un archivo .json con los campos a usar dentro de los steps de los escenarios cicho archivo se encuentra en el repositorio dentro de la carpeta config > a-priori-data.json. Un ejemplo de esta estructura es el siguiente:

![image](https://user-images.githubusercontent.com/111259182/204167902-04ad23c1-07d0-480f-bd54-4526e68b911a.png)

## Apriori-pseudo-aleatorio

Para la prueba de generación de datos vía Api se siguen los pasos del tutorial presentado en la semana 7 y se genera la siguiente información.
![image](https://user-images.githubusercontent.com/111259182/204168209-a9c18124-eb58-40f5-b325-c8297c9c5b34.png)

Para visualizar la información se puede ingresar al siguiente link https://mockaroo.com/ y las siguientes credenciales 

![image](https://user-images.githubusercontent.com/111259182/204168288-7e2d63de-7f59-44cb-be82-ae14be213225.png)

## Pruebas con Faker

Para las pruebas aleatorias se hace uso de la librería de Faker instalada como paquete para ello es necesario realiza una instalación local utilizando las librerias npm.

![image](https://user-images.githubusercontent.com/111259182/204168641-3b065593-bd69-4e62-9c33-5955e010cc17.png)




