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



----

| Concepto             | Descripción                                                                        | Observaciones                                                                                                                                             |
| -------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Evento**           | Entidad que representa una actividad programada dentro del sistema de boletería.   | Cada evento contiene información general como nombre, fecha, hora, lugar y patrocinador. Se asocia con zonas y puede generar múltiples compras.           |
| **Zona**             | Subdivisión de un evento que organiza la distribución de boletas.                  | Las zonas (A, B y C) tienen una capacidad limitada de boletas y pertenecen exclusivamente a un evento.                                                    |
| **Usuario**          | Persona que interactúa con el sistema para realizar compras o administrar eventos. | Se identifica mediante nombre e identificación. Puede tener rol de Administrador o Cliente.                                                               |
| **Compra**           | Registro de la reserva o adquisición de boletas realizada por un usuario.          | Incluye número de boletas, zona seleccionada, valor total y estado (Reservada, Pagada o Cancelada). Está asociada a un único usuario y a un único evento. |
| **Estado de Compra** | Condición actual de una compra dentro del sistema.                                 | Puede tomar valores como Reservada, Pagada o Cancelada, dependiendo del proceso de pago.                                                                  |
| **Método de Pago**   | Medio utilizado por el usuario para realizar el pago de una compra.                | Puede ser crédito, débito o PSE. Se utiliza para validar y confirmar la transacción.                                                                      |
