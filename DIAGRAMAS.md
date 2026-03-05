
##  Diagrama de Clases
Muestra la estructura del sistema, las clases y sus relaciones.
--- 
```mermaid
classDiagram

%% =====================
%% PAQUETE MODELOS
%% =====================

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

%% =====================
%% PAQUETE DATOS
%% =====================

class GestorDatos {
  + guardarEvento()
  + guardarCompra()
  + actualizarEstado()
  + listarEventos()
  + buscarEvento()
}

%% =====================
%% PAQUETE VENTANAS
%% =====================

class VentanaPrincipal
class PanelCrearEvento
class PanelListaEventos
class PanelMapaAsientos
class PanelHistorial

%% =====================
%% RELACIONES
%% =====================

Evento "1" --> "0..*" Asiento : contiene
Evento "1" --> "0..*" Compra : genera
Compra --> MetodoPago
Compra --> EstadoPago
Asiento --> EstadoAsiento

VentanaPrincipal --> PanelCrearEvento
VentanaPrincipal --> PanelListaEventos
VentanaPrincipal --> PanelMapaAsientos
VentanaPrincipal --> PanelHistorial

PanelCrearEvento --> Evento
PanelListaEventos --> Evento
PanelMapaAsientos --> Asiento
PanelHistorial --> Compra

GestorDatos --> Evento
GestorDatos --> Compra
```
----
<img width="1234" height="1129" alt="DiagramaClasesBoletoss" src="https://github.com/user-attachments/assets/f0ca1f42-6c5a-482a-9a17-7e829366f962" />
---

