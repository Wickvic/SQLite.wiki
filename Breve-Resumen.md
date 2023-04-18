## Creaccion de tablas 
```
create table usuarios (
nombre text,
clave text
);
```
### Insertar registros
```
insert into usuarios(nombre,clave) values ('MarioPerez','Marito');
insert into usuarios(nombre,clave) values ('MariaGarcia','Mary');
insert into usuarios(nombre,clave) values ('DiegoRodriguez','z8080');
```
### Mostrar todos los registros de la tabla:
`select nombre,clave from usuarios;`


### Borrar la tabla
`drop table usuarios;`