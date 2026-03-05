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