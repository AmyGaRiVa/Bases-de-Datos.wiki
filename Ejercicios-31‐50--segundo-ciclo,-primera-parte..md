# 31:

`SELECT * FROM ClientePLSQL; `

![image](https://github.com/AmyGaRiVa/Bases-de-Datos/assets/98552946/bd8c2b17-37a0-4b92-8e70-3b07373cc0a8)

**Muestra todos los datos de la tabla "ClientePLSQL".**

# 32:

`SELECT * FROM AutoPLSQL;`


**Muestra todos los datos de la tabla "AutoPLSQL".**

# 33:

`SELECT * FROM AlquilerPLSQL; `



**Muestra todos los datos de la tabla "AlquilerPLSQL".**

# 34:

`SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente; `

# 35:

`SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto;`

# 36:

`SELECT * FROM AlquilerPLSQL WHERE id_cliente = 1; `

# 37:

`SELECT * FROM AlquilerPLSQL WHERE id_auto = 1;`

# 38:

`SELECT * FROM AlquilerPLSQL WHERE id_sucursal = 1;`

# 39:

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '2023-09-27'; `

# 40:

`SELECT COUNT(*) FROM AlquilerPLSQL;`

# 41:

`SELECT c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';
`

# 42:

`SELECT a.marca, a.modelo FROM AutoPLSQL a`


# 43:

`JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHER al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';`

 
# 44:

`SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7;`


# 45:

`SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;`


# 46:

`SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;`


# 47:

`SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;`

# 48:

`SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;`

# 49:

`SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;`


# 50:


`SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;`