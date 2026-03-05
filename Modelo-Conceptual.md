```mermaid
classDiagram

class Evento {
  Nombre
  Fecha
  Hora
  Lugar
  Patrocinador
}

class Zona {
  NombreZona
  CantidadBoletas
}

class Usuario {
  Nombre
  Identificacion
}

class Compra {
  NumeroBoletas
  MetodoPago
  Estado
  ValorTotal
  Comprobante
}

Evento "1" --> "3" Zona : tiene
Evento "1" --> "0..*" Compra : genera
Usuario "1" --> "0..*" Compra : realiza
```




| Requerimiento                          | Entidades Involucradas        | Descripción Conceptual                                                                                | Reglas del Modelo                                                                                        |
| -------------------------------------- | ----------------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **RF-01 Crear evento**                 | Evento, Zona                  | Permite registrar un nuevo evento con sus datos generales y la configuración de zonas disponibles.    | Un evento debe tener al menos una zona asociada. Cada zona pertenece a un único evento.                  |
| **RF-02 Comprar boletas**              | Usuario, Compra, Evento, Zona | Permite que un usuario realice una reserva o compra de boletas para un evento en una zona específica. | Un usuario puede realizar múltiples compras. Cada compra pertenece a un solo usuario y a un solo evento. |
| **RF-03 Reportar pago**                | Compra                        | Permite validar el pago asociado a una compra realizada previamente.                                  | Cada compra tiene un único estado (Reservada, Pagada o Cancelada). El pago confirma la compra.           |
| **RF-04 Consultar compras realizadas** | Usuario, Compra, Evento       | Permite visualizar el historial de compras asociadas a un usuario.                                    | Las compras deben mostrarse ordenadas por fecha más reciente.                                            |
| **RF-05 Listar eventos disponibles**   | Evento, Zona                  | Permite visualizar los eventos activos y la disponibilidad de boletas por zona.                       | Solo se muestran eventos activos con disponibilidad de boletas.                                          |
