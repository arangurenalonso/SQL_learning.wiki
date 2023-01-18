CREATE DEFINER=`admin`@`%` PROCEDURE `contrato_firmante_listar`(
    p_id_contrato INT,
    p_id_desembolso INT
)
BEGIN
	
	IF p_id_desembolso IS NOT NULL THEN
		SET p_id_contrato = (
		SELECT cont.id_contrato FROM desembolso des
	    INNER JOIN contrato cont
		ON cont.id_linea_credito = des.id_linea_credito
    	WHERE des.id_desembolso = p_id_desembolso AND cont.id_estado>0);
	END IF;