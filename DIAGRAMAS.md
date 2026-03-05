
##  Diagrama de Clases
--- 
```mermaid
classDiagram

%% =====================
%% PAQUETE MODELOS
%% =====================
namespace modelos {

class Evento {
  - idEvento : int
  - nombre : String
  - fecha : Date
  - hora : String
  - lugar : String
  - patrocinador : String
  + crearEvento()
  + obtenerDisponibilidad()
}

class Asiento {
  - idAsiento : int
  - zona : String
  - estado : EstadoAsiento
  + cambiarEstado()
}

class Compra {
  - idCompra : int
  - fechaCompra : Date
  - cantidadBoletas : int
  - valorTotal : double
  - metodoPago : MetodoPago
  - estadoPago : EstadoPago
  + calcularTotal()
  + confirmarPago()
  + cancelarCompra()
}

class MetodoPago {
  <<enumeration>>
  CREDITO
  DEBITO
  PSE
}

class EstadoAsiento {
  <<enumeration>>
  DISPONIBLE
  RESERVADO
  PAGADO
}

class EstadoPago {
  <<enumeration>>
  RESERVADO
  PAGADO
  CANCELADO
}

}

%% =====================
%% PAQUETE DATOS
%% =====================
namespace datos {

class GestorDatos {
  + guardarEvento()
  + guardarCompra()
  + actualizarEstado()
  + listarEventos()
  + buscarEvento()
}

}

%% =====================
%% PAQUETE VENTANAS
%% =====================
namespace ventanas {

class VentanaPrincipal
class PanelCrearEvento
class PanelListaEventos
class PanelMapaAsientos
class PanelHistorial

}

%% =====================
%% RELACIONES ENTRE PAQUETES
%% =====================

modelos.Evento "1" --> "0..*" modelos.Asiento
modelos.Evento "1" --> "0..*" modelos.Compra
modelos.Compra --> modelos.MetodoPago
modelos.Compra --> modelos.EstadoPago
modelos.Asiento --> modelos.EstadoAsiento

ventanas.PanelCrearEvento --> modelos.Evento
ventanas.PanelListaEventos --> modelos.Evento
ventanas.PanelMapaAsientos --> modelos.Asiento
ventanas.PanelHistorial --> modelos.Compra

datos.GestorDatos --> modelos.Evento
datos.GestorDatos --> modelos.Compra
```
----
# Diagrama
--

<img width="1234" height="1129" alt="DiagramaClasesBoletoss" src="https://github.com/user-attachments/assets/f0ca1f42-6c5a-482a-9a17-7e829366f962" />
---

