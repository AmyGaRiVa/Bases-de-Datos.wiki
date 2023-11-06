# 31:

`SELECT * FROM ClientePLSQL; `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/bd8c2b17-37a0-4b92-8e70-3b07373cc0a8)

**Muestra todos los datos de la tabla "ClientePLSQL".**

# 32:

`SELECT * FROM AutoPLSQL;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/7c34f1e6-edcd-4804-a17f-2a357735772e)


**Muestra todos los datos de la tabla "AutoPLSQL".**

# 33:

`SELECT * FROM AlquilerPLSQL; `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/d4f67257-1cc9-4ab2-994c-7751779ea55d)


**Muestra todos los datos de la tabla "AlquilerPLSQL".**

# 34:

`SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente; `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/e42aac58-338c-4d15-8000-ec2475be86ad)

**La consulta no se puede realizar debido a que presenta un error. Este error es que en la tabla "ClientePLSQL" no esta la columna modelo. Por lo anterior debemos unir las tablas que si contengan la información que queremos, quedando nuestra consulta así:**

`SELECT c.nombre, au.marca, au.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN AutoPLSQL au ON a.id_auto = au.id_auto;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/e4dbf83b-d1d3-4699-ae8f-2fda9684c2c2)

**---**


# 35:

`SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/68837ae0-ff74-4e17-bf01-a90ba020e2c8)

**--**

# 36:

`SELECT * FROM AlquilerPLSQL WHERE id_cliente = 1; `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/2266cff9-29f8-465d-b67f-41004b1f8bfc)

**--**

# 37:

`SELECT * FROM AlquilerPLSQL WHERE id_auto = 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/973ce00a-a94a-4077-9aab-4bd9a4b8ce87)

**--**

# 38:

`SELECT * FROM AlquilerPLSQL WHERE id_sucursal = 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/ba4770fb-52b9-43f7-b012-5960107fd943)

**---**

`SELECT a.* FROM AlquilerPLSQL a JOIN ReservaPLSQL r ON a.id_reserva = r.id_reserva WHERE r.id_sucursal = 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/f815e0fb-fe99-44d6-abce-e127f3bf2982)

**-**

# 39:

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '2023-09-27'; `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/a55bcc57-911d-4275-bd81-6deabc54acf6)

**_-**

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = TO_DATE('2023-09-27', 'YYYY-MM-DD');`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/8db4b3e5-e09a-4c83-b46a-d0bc619df12b)



# 40:

`SELECT COUNT(*) FROM AlquilerPLSQL;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/137e6c2c-677b-41da-8901-e7c66e665aca)

**___**

# 41:

`SELECT c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/a0692a17-2b6b-42e9-ac66-12ecdec42194)

**__**

`SELECT c.nombre FROM ClientePLSQL c WHERE c.id_cliente IN (SELECT a.id_cliente FROM AlquilerPLSQL a JOIN ReservaPLSQL r ON a.id_reserva = r.id_reserva and a.id_cliente = r.id_cliente JOIN SucursalPLSQL s ON r.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central');`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/11bd340b-b51d-46c2-afef-87f321bfd86e)

**__**

# 42:

`SELECT a.marca, a.modelo FROM AutoPLSQL a`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/ff1cb778-766a-4bc7-b400-3bc2124d12c1)

**___**

# 43:

`JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/af3bee0f-ebce-4e2c-8461-b56c63e6ee36)

**--**

`SELECT * FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_cliente = 1 AND al.fecha_inicio = TO_DATE('2023-09-27', 'YYYY-MM-DD');`
 
![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/b5be0ec4-110b-4191-9529-c3f393076640)

**__**

# 44:

`SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/ae5cb768-cc5b-47c6-9e6b-087fa3fddc45)

**--**

# 45:

`SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/8aa91e30-3f18-4f70-b650-1b7d92e09bd7)

**--**

`SELECT nombre, numero_alquileres FROM (SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c  JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC) WHERE ROWNUM = 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/0d881a30-030c-4e33-b012-c8a51ed8bd71)


# 46:

`SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/56562e61-6c01-4a18-ad3c-8380d3cc6560)

**--**

`SELECT marca, modelo, numero_alquileres FROM (SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC) WHERE ROWNUM = 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/800d7082-bde2-4db3-8ef8-a9f75244f31d)

**--**

# 47:

`SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/a5ca8372-89f7-4d23-af0a-51f90c10c6de)

**--**

`WITH Subconsulta AS ( SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN ReservaPLSQL r ON s.id_sucursal = r.id_sucursal JOIN AlquilerPLSQL al ON r.id_reserva = al.id_reserva GROUP BY s.nombre ORDER BY numero_alquileres DESC) SELECT nombre, numero_alquileres FROM Subconsulta WHERE ROWNUM <= 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/4c58fd57-b340-4665-8df6-f126b6c696f3)

# 48:

`SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/3a982350-8357-4dbc-86d2-109062896f81)

**--**

`SELECT mes, numero_alquileres FROM ( SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY COUNT(*) DESC) WHERE ROWNUM = 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/8174d331-2433-405d-b632-c72f4a031104)

**--**

# 49:

`SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/5b57e674-10a8-41e3-964e-7a080d5ba1c0)

`SELECT TO_NUMBER(TO_CHAR(fecha_inicio, 'D')) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY TO_NUMBER(TO_CHAR(fecha_inicio, 'D')) ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/9deeb4ec-faa7-457f-9100-453a0dda00be)


# 50:

`SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/6c0627bf-a3bc-4acf-b377-932b8b4fc141)

`SELECT * FROM ( SELECT * FROM AlquilerPLSQL ORDER BY precio DESC) WHERE ROWNUM = 1;`

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/bd692a15-f721-41f9-a801-8b57cf3d9c78)



