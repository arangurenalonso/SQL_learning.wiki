# Obtener los utlimos registros de todos los clientes flujos en estado aprobado que la fecha sea menor a la actual ordenado por el id de la persona
```
       SELECT 
                cf.id_cliente_flujo,
		cf.id_cliente_flujo,
		cf.id_persona,
		cf.id_flujo_anterior,
		cf.id_flujo_actual,
		cf.fecha_ejecucion,
		cf.id_documento,
		cf.nota,
		cf.comentario_desaprobacion,
		cf.id_estado,
                cf.monto_soles,
                cf.monto_dolares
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