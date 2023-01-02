# Validar y mandar error
```

    IF EXISTS(SELECT 1 FROM base WHERE id_estado in (1,2)) THEN
    BEGIN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Existen procesos en ejecución';
    END;
    END IF;

```

```
    IF EXISTS(SELECT 1 FROM tesor_utilidad_reparto WHERE id_fondo= p_id_fondo AND id_periodo=p_id_periodo) THEN
    BEGIN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'No se puede registrar; debido a que ya existe un registro para el fondo y el periodo registrado';
    END;
    END IF;
```