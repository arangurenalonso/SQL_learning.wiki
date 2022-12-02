# Obtener el último registro de cada cliente flujo en estado aprobado que la fecha sea menor a la actual ordenado por el id de la persona
```
       SELECT 
                cf.*
	FROM cliente_flujo AS cf
        INNER JOIN
	  (
		SELECT max(fecha_ejecucion) as fecha_max, id_persona
		FROM cliente_flujo 
		WHERE id_estado=2 AND fecha_ejecucion<now()
		group by id_persona
	   ) AS cf2 ON cf2.id_persona=cf.id_persona AND cf2.fecha_max=cf.fecha_ejecucion
    
        ORDER BY cf.id_persona;
```