
##  Diagrama de Clases
Muestra la estructura del sistema, las clases y sus relaciones.
--- 
```mermaid
classDiagram

class Evento {
  - idEvento : int
  - nombre : String
  - fecha : Date
  - hora : String
  - lugar : String
  - patrocinador : String
  + crearEvento()
  + consultarDisponibilidad()
}

class Zona {
  - idZona : int
  - nombreZona : String
  - capacidad : int
  - precio : double
  + actualizarDisponibilidad()
}

class Usuario {
  - idUsuario : int
  - nombre : String
  - identificacion : String
  - rol : String
  + realizarCompra()
  + consultarCompras()
}

class Compra {
  - idCompra : int
  - fechaCompra : Date
  - cantidadBoletas : int
  - estado : String
  - valorTotal : double
  + calcularTotal()
  + cambiarEstado()
}

class Pago {
  - idPago : int
  - metodoPago : String
  - numeroComprobante : String
  - fechaPago : Date
  + validarPago()
}

Evento "1" --> "1..*" Zona : contiene
Evento "1" --> "0..*" Compra : genera
Usuario "1" --> "0..*" Compra : realiza
Compra "1" --> "1" Pago : registra
Compra "1" --> "1" Zona : corresponde
```
----
<img width="1234" height="1129" alt="DiagramaClasesBoletoss" src="https://github.com/user-attachments/assets/f0ca1f42-6c5a-482a-9a17-7e829366f962" />
---

