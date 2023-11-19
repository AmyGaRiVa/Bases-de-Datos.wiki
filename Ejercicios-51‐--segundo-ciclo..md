# 51:

`SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/5448bbcb-40ea-42e7-8a59-f1b9a8f10974)

**Código Corregido:**

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/3fe4ff31-d7a7-4b45-9613-2b876b516f0b)

**Sigue sin funcionar la consulta porque la columna 'precio' no se encuentra en la tabla.**

# 52:

`SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%'; `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/9ab2d479-1df3-456d-9dab-17aa6ad176c6)

**Logramos ver la información de los clientes que tienen 'Juan' en su nombre.**


# 53:

`SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/3ec01523-7a12-4a3c-a400-c34d822c0e3e)

**No nos presenta más información por lo que como se ha dicho antes, no existe una columna de 'precio' en la tabla.**


# 54:

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/24ae8604-9bf2-4d97-8801-309c07d8941e)

**En este caso es un error no tan facil de identificar,pero se puede deducir que es por el formato en el que se esta haciendo la consulta. Para corregir la consulta queda asi:**

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN TO_DATE('2023-09-01', 'YYYY-MM-DD') AND TO_DATE('2023-09-30', 'YYYY-MM-DD');`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/a2f8de1e-3f37-465c-97fd-42e05cb00b3b)

**Nos permite ver los alquileres que se hicieron durante el mes de septiembre.**

# 55:

`SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente WHERE c.direccion LIKE '%Bogotá%'; `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/fc7d03c5-9dcd-4a3f-a5cf-854c7aac372b)

**Nos muestra el error porque no se encuentra la columna 'modelo' en la tabla 'alquiler'. Para corregirlo debemos agregar la tabla que si contiene es columna, la consulta quedaría así:**

`SELECT c.nombre, auto.marca, auto.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN AutoPLSQL auto ON a.id_auto = auto.id_auto WHERE c.direccion LIKE '%Bogotá%';`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/5be54710-0b5c-48da-aaa7-7033594750b4)

**No obtenemos resultados debido a que no existen registros que cumplan con las restricciones.**

# 56:

`SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_reserva = 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/783dac07-ee38-434f-a41a-00d66982fff8)

**Logramos observar la marca,modelo y el año de la reserva que tienen id 1.**

# 57:

`SELECT * FROM AlquilerPLSQL WHERE id_cliente IN (1, 2, 3); `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/280654c4-7936-4e5c-a5d8-81121878d202)

**Nos devuelve la información donde los registros de la tabla 'Alquiler' estén contenido en el conjunto del id 1,2 y 3**

# 58:

`SELECT * FROM AlquilerPLSQL WHERE id_auto IN (1, 2, 3);`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/1e181734-51d5-4bf3-8a64-ff396160b917)

**A igual que e anterior busca la información de los registros que en la columna 'id_auto' tengan los números 1,2 y 3**

# 59:

`SELECT * FROM AlquilerPLSQL WHERE id_sucursal IN (1, 2, 3); `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/0a98fda3-810e-40a0-bd9f-e6dafcc65bba)

**Obtenemos un error porque en la tabla no se encuentra la columna 'id_sucursal'.**

# 60:

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_cliente IN (1, 2, 3);`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/72e95f69-0e38-4b86-b84c-9094481e4eb4)


**Se devuelve el error porque el formato de la consulta no coincide con el formato de la columna 'Fecha_inicio'. Tenemos que modificar el formato de la consulta en las fechas. Modificandolo quedaría de la sigiente manera:**


`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN TO_DATE('2023-09-01', 'YYYY-MM-DD') AND TO_DATE('2023-09-30', 'YYYY-MM-DD') AND id_cliente IN (1, 2, 3);`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/caf6d7ba-3b3d-4d99-b802-5a771bd239db)


**No obtenemos registros debido a que no hay ninguno que cimpla con las condiciones de la consulta.**

# 61:

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_sucursal IN (1, 2, 3); `


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/72e8ee87-48be-473a-bc66-cd73314a1928)


**La consulta tiene el error de la columna y el formato, para corregirlo se debe hacer la siguiente consulta:**


`SELECT a.* FROM AlquilerPLSQL a JOIN ReservaPLSQL r ON a.id_reserva = r.id_reserva WHERE a.fecha_inicio BETWEEN TO_DATE('2023-09-01', 'YYYY-MM-DD') AND TO_DATE('2023-09-30', 'YYYY-MM-DD') AND r.id_sucursal IN (1, 2, 3);`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/b3094dcc-9a91-43a2-97f8-115417882077)


**No obtenemos registros debido a que no hay ninguno que cumpla con las condiciones de la consulta.**

# 62: 

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_auto IN (1, 2, 3);`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/28b0fc5e-365c-4676-9b79-b8e94c7a092f)

**Nos devuelve un error por el formato. Para corregirlo la consulta debe ser la siguiente:**

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN TO_DATE('2023-09-01', 'YYYY-MM-DD') AND TO_DATE('2023-09-30', 'YYYY-MM-DD') AND id_auto IN (1, 2, 3);`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/863fa0e5-8f72-456b-b0ef-ffe4b8838117)

**No obtenemos registros debido a que no hay ninguno que cumpla con las condiciones de la consulta.**

# 63:

`SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/f3d3a5fc-d40c-4712-97b0-5649e4c756ed)

**El error que nos aparece, es porque en la consulta hay una función que ya no está disponible en Oracle, asi que para que la consulta funcione debemos modificarla de la siguiente manera:**

`SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/582c4afa-dd04-42b5-ba99-945a12fac0d3)

**Nos permite ver el cliente con más alquileres realizados.**

# 64:

`SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/a407c88d-ad64-476c-8610-8b9144ebc18f)

**Al igual que el anterior punto la clausula 'LIMIT' no está disponible en oracle,por lo que se debe modificar la consulta de la siguiente forma:**

`SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto  GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/a3db7d66-5ed9-4ea3-8f49-e6e9f850ed8b)


**Con la consulta podemos ver la marca y modelo del auto que más ha sido alquilado.**

# 65:


`SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/64802363-af53-428e-a72a-7d95d96bb97a)

**Al igual que lo anterior la función 'Limit' se debe modificar y utilizar otra clausula. Su corrección:**


`SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN ReservaPLSQL r ON s.id_sucursal = r.id_sucursal JOIN AlquilerPLSQL al ON r.id_reserva = al.id_reserva GROUP BY s.nombre ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/fed29d6e-c4d1-4841-9ba6-bbc27d80db2e)


**Nos muestra la sucursal con mayor número de alquileres.**

# 66:


`SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1; `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/97a62ae0-7eaf-4b6c-8f7e-b6814adf2728)

**No logramos obtener Los registros debido a que no existe actualmente la clausula 'limit' en oracle, al cambiarlo queda:**

`SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/b27041c4-6a34-4b09-912b-ac68d7cddb04)


**La consulta nos permite ver el mes en el cual se han hecho mayor número de alquileres.**

# 67:

`SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1; `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/de7954d4-109a-441a-a01d-5cf7f27aaa82)

**La clausua 'Limit' no funciona en oracle. Consulta corregida:**

`SELECT TO_CHAR(fecha_inicio, 'D') AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY TO_CHAR(fecha_inicio, 'D') ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/889036fb-25e4-4a9e-8919-e295c6e3aa78)

**Podemos ver en que día de la semana se suelen hacer mayor números de alquileres.**

# 68:

`SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/f371d1a4-1408-4d1d-9746-a3d829434058)


**Se presenta el mismo error del punto anterior.**

`SELECT * FROM AlquilerPLSQL ORDER BY precio DESC FETCH FIRST 1 ROW ONLY;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/f7a1add4-1a6c-402a-8a71-eefa2a40bf57)


**De igual manera no logramos obtener resultados as se cambie la clausula 'LIMIT', lo anterior es debido a que no existe la columna 'Precio' en ninguna tabla.**

# 69:

`SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/a3891baa-ff02-446d-ba05-d9f505e2484c)


**Se debe cambiar la función 'Limit', queda de la siguiente manera:**


`SELECT * FROM AlquilerPLSQL ORDER BY precio ASC FETCH FIRST 1 ROW ONLY;`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/a60c11f5-1dba-4ca7-a56b-e1afa28b215b)


**Al igual que el punto anterior no hay columna 'precio' en ninguna de las tablas.**


# 70:

`SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%' AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000 AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30';`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/2da2df08-0d60-4bb3-9e9d-6f22405b4d1e)


**Como primer error hay dos consultas en la proporcionadas del taller, pero en cada consulta existe un error, con respecto al formato de la fecha y en la primer consulta el problema esta en la columna de 'fecha_inicio' debido a que no se encuentra en la tabla la cual se buscan los registros. Las consultas corregidas son las siguientes:**


**Consulta 1**
`SELECT c.* FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente WHERE c.nombre LIKE '%Juan%' AND a.fecha_inicio BETWEEN TO_DATE('2023-09-01', 'YYYY-MM-DD') AND TO_DATE('2023-09-30', 'YYYY-MM-DD');`


![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/a26e42ca-59e3-420a-b760-0ab33da52242)


**Buscamos al cliente que se llame Juan y ademas haya hecho un alquiler en el mes de septiembre.**

** Consulta 2**

`SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE a.precio < 10000 AND al.fecha_inicio BETWEEN TO_DATE('2023-09-01', 'YYYY-MM-DD') AND TO_DATE('2023-09-30', 'YYYY-MM-DD');`



![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/aa3be047-6dac-4cff-ab14-1cb8259b9a1c)


**No existe columna precio en la cual se pueda revisar los regitros.**