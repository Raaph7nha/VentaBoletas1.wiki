<html>
<body>
<!--StartFragment--><html><head></head><body>
ID | Requerimiento | Rol | Usuario Funcional | Detalles / Reglas
-- | -- | -- | -- | --
RF-01 | Crear evento | Karen | Administrador | Permite crear un evento con: hora, nombre, fecha, lugar, patrocinador, número total de boletas y boletas por zona: Zona A (200), Zona B (100), Zona C (50).
RF-02 | Comprar boletas | Rafael | Usuario | Permite comprar boletas indicando evento, zona y cantidad. Debe permitir elegir método de pago: crédito, débito o PSE. Máximo 10 boletas por compra. Se debe registrar nombre e identificación del comprador. Las boletas se reservan por 24 horas y luego se liberan automáticamente si no se pagan.
RF-03 | Reportar pago | Rafael | Usuario | Permite registrar pago usando número de identificación del comprador y número de comprobante. Si el valor coincide, las boletas quedan registradas como pagadas.
RF-04 | Consultar compras realizadas | Rafael | Usuario | El usuario puede ver sus compras con: nombre del evento, número de boletas, ubicación, valor a pagar, estado (reservada, pagada o cancelada) y fecha del evento. Las compras deben mostrarse ordenadas por fecha más reciente.
RF-05 | Listar eventos disponibles | Rafael | Usuario | Muestra eventos disponibles con fecha, nombre y boletas disponibles por zona, permitiendo acceder a la reserva de boletas.

</body></html><!--EndFragment-->
</body>
</html>