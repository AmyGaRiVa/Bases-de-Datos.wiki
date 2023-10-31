# 1. Consultas básicas.

* **Mostrar todos los clientes en la tabla "Cliente"**: 

`SELECT * From clientesplsql;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/bd8c2b17-37a0-4b92-8e70-3b07373cc0a8)

* **Mostrar todos los autos en la tabla "Auto"**:


`SELECT * FROM Autoplsql;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/5e449662-d38d-4393-a080-69e8d781cffe)

* **Mostrar todos los alquileres en la tabla "Alquiler"**:


`SELECT * FROM alquilerplsql;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/bb36071a-5bde-4e0b-8fcb-7fde129371d7)

* **Mostrar todas las sucursales en la tabla "Sucursal"**:


`SELECT * FROM Sucursalplsql;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/e7de5e70-c04a-49b7-9553-a163a8a83eb8)

* **Mostrar todas las sucursales en la tabla "Reserva"**:


`SELECT * FROM Reservaplsql;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/ff53ae3d-b8d9-4cac-8072-3c410200d6b2)

# 2. Filtros y Ordenamiento 

* **Mostrar los clientes que se llaman "Juan"**:


`SELECT * FROM clientesplsql WHERE nombre like 'Juan%';`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/031993fd-8c6e-4c0c-ae78-d077698cb3ec)


* **Mostrar los autos de marca "Toyota"**:

`Select * from autoplsql where marca='Toyota'`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/a7b3cbff-df08-41df-a903-d7f39e806947)


* **Mostrar los alquileres que ocurrieron después de una fecha específica**:

`Select * from alquilerplsql where fecha_inicio > '19/04/23';`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/cbc65b5e-1033-4ae5-9599-20271fb15c3c)

* **Mostrar las sucursales ubicadas en "Madrid"**:

`Select * from sucursalplsql where ciudad='Madrid';`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/fab13f6a-968a-446f-b761-8e43d45053c6)

*No existen sucursales en la ciudad de Madrid*

* **Mostrar las reservas realizadas por un cliente específico**:

`SELECT r.* FROM ReservaPLSQL r WHERE r.id_cliente = 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/06c336fa-839f-4b57-b426-6d4939ce84a2)

# 3. Join y Relaciones:

* **Mostrar los alquileres con los nombres de los clientes y las marcas de los autos**:

`SELECT A.id_alquiler, C.nombre AS nombre_cliente, Au.marca AS marca_auto FROM  AlquilerPLSQL A 
JOIN  ClientePLSQL C ON A.id_cliente = C.id_cliente JOIN  AutoPLSQL Au ON A.id_auto = Au.id_auto;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/28ddbdb3-49b0-4ae6-aceb-85958e9de95e)


* **Mostrar los clientes que han realizado reservas en una sucursal específica**:

`SELECT DISTINCT c.id_cliente, c.nombre FROM ClientePLSQL c JOIN ReservaPLSQL r ON c.id_cliente = r.id_cliente WHERE r.id_sucursal = 11;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/97669703-aa8f-4d47-af6b-989f89da8fc0)


*El código muestra todos los clientes que han estado el sucursal a la cual le pertenece el id 11 en la tabla.*


* **Mostrar los autos que han sido alquilados junto con los nombres de los clientes**:


`SELECT A.marca, A.modelo, A.ano, C.nombre FROM AutoPLSQL A 
INNER JOIN AlquilerPLSQL AL ON A.id_auto = AL.id_auto INNER JOIN ClientePLSQL C ON AL.id_cliente = C.id_cliente;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/e98f403d-0b5b-4102-9e85-bb53add0a387)


* **Mostrar los detalles de las reservas con los nombres de los clientes y las ciudades de las sucursales**:


`SELECT R.id_reserva, C.nombre AS nombre_cliente, S.ciudad AS ciudad_sucursal FROM ReservaPLSQL R 
INNER JOIN ClientePLSQL C ON R.id_cliente =C.id_cliente INNER JOIN SucursalPLSQL S ON R.id_sucursal = S.id_sucursal;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/7f7bc81a-4f21-4a94-850a-4a1fc176567f)


* **Mostrar los clientes que no han realizado ninguna reserva**:

`SELECT id_cliente,Nombre,dirreccio,telefono FROM clientplsql WHERE id_cliente NOT IN (SELECT id_cliente FROM reservaplsql); `


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/946fd48d-927e-4068-9547-9d890407030a)

# 4.Agregación y Agrupamiento:

* **Contar cuántos autos hay de cada marca en la tabla "Auto":**


`SELECT marca, COUNT(*) AS cantidad FROM AutoPLSQL GROUP BY marca;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/97e4206b-3deb-462d-a8fe-e2fe1f0f6535)


* **Calcular la duración promedio de los alquileres:**


`SELECT AVG(fecha_fin - fecha_inicio) AS duracion_promedio FROM AlquilerPLSQL;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/099cbe32-63ca-40c9-8e79-a1b5e668ef26)


* **Mostrar el número total de reservas realizadas en cada sucursal:**

`SELECT S.id_sucursal, S.nombre AS nombre_sucursal, COUNT(R.id_reserva) AS total_reservas FROM SucursalPLSQL S 
LEFT JOIN ReservaPLSQL R ON S.id_sucursal = R.id_sucursal GROUP BY S.id_sucursal, S.nombre ORDER BY total_reservas DESC`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/69dd76e7-03ea-428e-ab5a-745665033de9)

* **Encontrar el cliente que ha realizado la mayor cantidad de alquileres:**


`SELECT C.id_cliente, C.nombre AS nombre_cliente, COUNT(A.id_alquiler) AS total_alquileres FROM ClientePLSQL C 
LEFT JOIN AlquilerPLSQL A ON C.id_cliente = A.id_cliente GROUP BY C.id_cliente, C.nombre ORDER BY total_alquileres DESC FETCH FIRST 1 ROW ONLY;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/11514e73-a3e0-42d8-ad02-ed6b84eb8b6e)

* **Calcular el promedio de años de los autos en la tabla "Auto":**


`SELECT round(AVG(ano)) AS promedio_anos FROM AutoPLSQL;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/22a22fae-afbd-476a-b845-046f7cbb1883)

# 5.Subconsultas:

* **Mostrar los clientes que han realizado al menos una reserva:**

`SELECT DISTINCT C.id_cliente, C.nombre FROM ClientePLSQL C INNER JOIN ReservaPLSQL R ON C.id_cliente = R.id_cliente;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/52b7b855-278d-4dbd-bb54-31ebefbac50e)


* **Mostrar los autos que no han sido alquilados aún:**

`SELECT A.id_auto, A.marca, A.modelo, A.ano FROM AutoPLSQL A LEFT JOIN AlquilerPLSQL AL ON A.id_auto = AL.id_auto WHERE AL.id_auto IS NULL;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/d94a4c11-27ff-4bba-a103-20a0c4a89873)

* **Encontrar los clientes que han alquilado el mismo auto más de una vez:**

`SELECT c.id_cliente, c.nombre, al.id_auto, c.telefono FROM ClientePLSQL c INNER JOIN AlquilerPLSQL al ON c.id_cliente = al.id_cliente WHERE al.id_auto = 18;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/c0ff5c48-adad-4be5-88f7-796e251fd9f5)

* ** Mostrar los clientes que han realizado alquileres en la misma ciudad en la que viven:**

* **Encontrar los autos que han sido alquilados en la misma sucursal donde se realizó una reserva:**

`SELECT auto.id_auto, auto.marca, auto.modelo, auto.ano, sucursal.id_sucursal
FROM AutoPLSQL auto, AlquilerPLSQL alquiler, ReservaPLSQL reserva, SucursalPLSQL sucursal
WHERE auto.id_auto = alquiler.id_auto
  AND reserva.id_reserva = alquiler.id_reserva
  AND reserva.id_cliente = alquiler.id_cliente
  AND reserva.id_sucursal = sucursal.id_sucursal
  AND sucursal.id_sucursal = 611;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/642988e0-5480-4300-ba1c-2dfa83a55408)

*Se pueden obsrevar los carros que se alquilaron en la sucursal 611, donde tambien se realizó la reserva*

# 6.Actualizaciones y Eliminaciones:

* **Actualizar la dirección de un cliente específico:**

*Antes de la actualización*

`select * from clienteplsql where id_cliente=22;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/8198cc71-db1d-43b0-8e7d-e0d3ec2debb6)

* Actualización* 

`UPDATE ClientePLSQL SET direccion = '12 43 Main Street' WHERE id_cliente = 22; `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/a56d2ad4-db10-4a62-8bc8-30f52385318a)

*Se cambio la información del cliente el cual tiene su id con el número 22


* **Eliminar un auto de la tabla "Auto":**

`DELETE FROM AutoPLSQL WHERE id_auto = 8;`

*Antes de actualizar*

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/8702ea1b-1178-456a-833a-7befcf01831a)

*Luego de actualizado*

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/668fb32c-c991-47de-b076-85c7c62c991e)

*Se eliminó la información del auto con el id 8 *

* **Marcar una reserva como completada actualizando la fecha de fin:**

* Antes de la actualización*

`select * from alquilerplsql where id_reserva=18;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/8b2ad0e4-0432-420e-bc40-e9527a847b7a)

*En la imagen se observa que ya se completo la reserva, por lo tanto lo que se hará es actualizar la fecha de fin como si se hubiese extendido el tiempo de reserva*

*Actualizado:*

`UPDATE AlquilerPLSQL SET fecha_fin = TO_DATE('2023-08-11', 'YYYY-MM-DD') WHERE id_reserva = 18;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/77dfb479-294b-48a9-995b-2b6cc6e1af76)


* **Eliminar todas las reservas realizadas por un cliente específico:**

*Antes de eliminar las reservas del cliente con id 21:*

`select * from reservaplsql where id_cliente=21;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/3026e987-a5f5-467c-b249-39ecf518aae8)

*Al eliminar las resrevas:*

`DELETE FROM ReservaPLSQL WHERE id_cliente = 21; `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/460bc66c-f596-4054-8fc0-ea07df3393de)

*No aparece más información*

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/9ed1437e-dbf5-4479-ba4b-2da8b4b8b4e3)



* **Actualizar el año de un auto en la tabla "Auto":**

`UPDATE AutoPLSQL SET ano = 2020 WHERE id_auto = 11;  `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/fd76e9ff-c72a-4214-83f1-442a07b78cdb)










