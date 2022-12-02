# Obtener el ultimo registro ingresado luego de hacer el guardado

```
    DECLARE id_base INTEGER;

    INSERT INTO base(id_usuario, id_tipo_base, nombre, nombre_original, path, fecha_registro, porcentaje, id_estado,user_first)
    VALUES (p_id_usuario, p_id_tipo_base, p_nombre, p_nombre_original, p_path, NOW(), 0, 1,p_user_audit);

    SET id_base = LAST_INSERT_ID();
    SELECT id_base AS id_base;
```