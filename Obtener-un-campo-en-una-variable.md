```

	DECLARE p_id_archivo INT;
SET p_id_archivo = (SELECT id_archivo FROM contrato_partida_registral WHERE id_partida_registral = p_id_partida_registral);

```
	