## Creaccion de tablas 
```
create table usuarios (
nombre text,
clave text
);
```

### Comentar
`/* *\`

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

Podemos usar el comando `if exits` para evitar el error en caso de que dicha tabla no exista


### Eliminar registro
`delete from usuarios;`


Ejemplo:
```
create table libros(
	titulo text,
	autor text,
	editorial text,
	precio real,
	cantidad integer
);

insert into libros (titulo,autor,editorial,precio,cantidad)
  values ('El aleph','Borges','Emece',25.50,100);
insert into libros (titulo,autor,editorial,precio,cantidad)
  values ('Matematica estas ahi','Paenza','Siglo XXI',18.8,200);

select * from libros;
```


### Como ver solamente algunos campos:
`select * from NOMBRETABLA;`

Se usa * para mostrar todos los campos de la tabla

Ej:  
`select titulo, autor from libros; `

### Seleccion de campos con condiciones

```
 select NOMBRECAMPO1, ..., NOMBRECAMPOn
  from NOMBRETABLA
  where CONDICION;
```
 
Ej: 
```
select nombre, clave
  from usuarios
  where nombre='Marcelo';
```

Actualizacion de registros
```
update usuarios set clave='prueba';
```
```
update usuarios set clave='Boca'
  where nombre='FEDEX';
```
```
 update usuarios set nombre='Marceloduarte', clave='Marce'
  where nombre='Marcelo';
```


