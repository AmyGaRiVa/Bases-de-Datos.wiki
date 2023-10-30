# 1. Consultas básicas.

* *Mostrar todos los clientes en la tabla "Cliente"*: 

`SELECT * From clientesplsql;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/bd8c2b17-37a0-4b92-8e70-3b07373cc0a8)

* *Mostrar todos los autos en la tabla "Auto"*:


`SELECT * FROM Autoplsql;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/5e449662-d38d-4393-a080-69e8d781cffe)

* *Mostrar todos los alquileres en la tabla "Alquiler"*:


`SELECT * FROM alquilerplsql;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/bb36071a-5bde-4e0b-8fcb-7fde129371d7)

* *Mostrar todas las sucursales en la tabla "Sucursal"*:


`SELECT * FROM Sucursalplsql;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/e7de5e70-c04a-49b7-9553-a163a8a83eb8)

* *Mostrar todas las sucursales en la tabla "Reserva"*:


`SELECT * FROM Reservaplsql;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/ff53ae3d-b8d9-4cac-8072-3c410200d6b2)

# 2. Filtros y Ordenamiento 

* *Mostrar los clientes que se llaman "Juan"*:


`SELECT * FROM clientesplsql WHERE nombre like 'Juan%';`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/031993fd-8c6e-4c0c-ae78-d077698cb3ec)


* *Mostrar los autos de marca "Toyota"*:

`Select * from autoplsql where marca='Toyota'`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/a7b3cbff-df08-41df-a903-d7f39e806947)


* *Mostrar los alquileres que ocurrieron después de una fecha específica*:

`Select * from alquilerplsql where fecha_inicio > '19/04/23';`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/cbc65b5e-1033-4ae5-9599-20271fb15c3c)

* *Mostrar las sucursales ubicadas en "Madrid"*:

`Select * from sucursalplsql where ciudad='Madrid';`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/fab13f6a-968a-446f-b761-8e43d45053c6)
###No existen sucursales en la ciudad de Madrid

* *Mostrar las reservas realizadas por un cliente específico*:

`SELECT r.* FROM ReservaPLSQL r WHERE r.id_cliente = 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/06c336fa-839f-4b57-b426-6d4939ce84a2)

# 3. Join y Relaciones:

* *Mostrar los alquileres con los nombres de los clientes y las marcas de los autos*:

`SELECT A.id_alquiler, C.nombre AS nombre_cliente, Au.marca AS marca_auto FROM  AlquilerPLSQL A JOIN  ClientePLSQL C ON A.id_cliente = C.id_cliente JOIN  AutoPLSQL Au ON A.id_auto = Au.id_auto;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/28ddbdb3-49b0-4ae6-aceb-85958e9de95e)


* *Mostrar los clientes que han realizado reservas en una sucursal específica*:


* *Mostrar los autos que han sido alquilados junto con los nombres de los clientes*:


* *Mostrar los detalles de las reservas con los nombres de los clientes y las ciudades de las sucursales*:


* *Mostrar los clientes que no han realizado ninguna reserva*:





