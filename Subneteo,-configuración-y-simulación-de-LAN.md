### Juan Esteban Villalobos, Juan Sebastián Viracachá, Mariana Chacón

aquí va el archivo PT
aquí va el link del video


# Procedimiento

Para la elaboración de este laboratorio se utilizó la topología de red empleada en el workshop #4 de este curso. Una vez montada la estructura se continuo el proceso realizando el cableado estructurado en la sala de redes y en la topología física. El segundo paso fue plantear la propuesta de división de la red por lo que se realizo el debido procedimiento teniendo en cuenta que cada VLAN requería 254 clientes.

![image](https://user-images.githubusercontent.com/78554835/195761343-62e21e60-ff24-49c6-9583-edd6352c77e1.png)

Seguido de esto se le asignó una IP a cada dispositivo correspondiente a su VLAN.

![image](https://user-images.githubusercontent.com/78554835/195761969-b15ac1a1-bc06-481b-b31e-be2c49161e95.png)

Se realizó la configuración básica de los switches y router CISCo siguiendo la lista de comandos proporcionada en clase y se le asignaron las IP establecidas en la tabla anterior a cada interfaz de red. 

# Resultados

## Verificación direcciones IP 

**Comando IP CONFIG**

![image](https://user-images.githubusercontent.com/78554835/195930158-62c0bbef-d430-455f-a7c3-7dbe076eaed9.png)

## Verificación de VLANS

**Comando SHOW VLAN**

![image](https://user-images.githubusercontent.com/78554835/195930883-6bf1150f-69ea-42a3-86e6-e3cbd4efa9b7.png)

## Configuración interVLANS

## Conectividad entre PCs

##  Verificación Telnet

## Tráfico generado


# Análisis
# Conclusiones
# Desafíos
A la hora de realizar las pruebas observamos que había dificultades a la hora de realizar conexión entre computadores de la misma Vlan y diferente Vlan, por ende tampoco funcionaba el TELNET, para solucionarlo, miramos las conexiones y no encontrábamos ningún error, entonces decidimos realizar el cableado haciendo el seguimiento y verificando que los cables si estuvieran correctamente conectados por medio de la descripción que nos brinda Packet tracer.
Por otro lado, tuvimos un problema con la conexión de entre los switches y computadores debido a que consideramos innecesario hacer uso de los "Copper wall mount" debido a que íbamos a hacer una conexión directa, sin embargo, al hacerlo de esta forma no funcionaba. Después de hacer la misma conexión pero esta vez sí haciendo uso de este, nos funcionó correctamente.
# Referencias
[1] Subnetting Examples There are three types of subnetting examples I will show in this document: 1) Subnetting when given a. (s. f.). Recuperado 13 de octubre de 2022, de https://docplayer.net/6714465-Subnetting-examples-there-are-three-types-of-subnetting-examples-i-will-show-in-this-document.html?classId=f93af03a-a8e8-434d-8f2f-44d977213e9b

[2] Juan M. Aranda. Cisco Switch - Basic configuration. Slides
