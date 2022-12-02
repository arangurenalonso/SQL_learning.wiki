# Validar y mandar error
```

    IF EXISTS(SELECT 1 FROM base WHERE id_estado in (1,2)) THEN
    BEGIN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Existen procesos en ejecución';
    END;
    END IF;

```