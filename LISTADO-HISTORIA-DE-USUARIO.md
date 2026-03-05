# Historias de Usuario

---

## Historia de Usuario 1

| Campo | Detalle |
|-------|---------|
| **Número** | 1 |
| **Usuario** | Usuario |
| **Nombre historia** | Crear evento |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 8 |
| **Iteración asignada** | 1 |
| **Programador responsable** | Rafael Pastor |
| **Descripción** | Como usuario, quiero crear un evento ingresando hora, nombre, fecha, lugar, patrocinador, número total de boletas y cantidad de boletas por zona (Zona A: 200, Zona B: 100, Zona C: 50), para organizar y gestionar adecuadamente la disponibilidad de entradas. |
| **Validación** | • El sistema permite ingresar hora, nombre, fecha, lugar y patrocinador.<br>• Permite registrar el número total de boletas.<br>• Permite asignar boletas por zona (A, B y C).<br>• La suma de boletas por zona debe coincidir con el total registrado.<br>• El evento se guarda correctamente en el sistema. |
| **Observaciones** | • Validar que no se permitan valores negativos.<br>• Validar que la fecha no sea anterior a la actual. |
| **Nota** | Elaboración propia. |

---

## Historia de Usuario 2

| Campo | Detalle |
|-------|---------|
| **Número** | 2 |
| **Usuario** | Usuario |
| **Nombre historia** | Comprar boletas |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Alto |
| **Puntos estimados** | 13 |
| **Iteración asignada** | 1 |
| **Programador responsable** | Rafael Pastor |
| **Descripción** | Como usuario, quiero comprar boletas indicando evento, zona y cantidad, seleccionando el método de pago (crédito, débito o PSE), para asegurar mi asistencia al evento. |
| **Validación** | • El usuario puede seleccionar evento, zona y cantidad.<br>• No se permiten más de 10 boletas por compra.<br>• Se debe registrar nombre e identificación del comprador.<br>• Se puede seleccionar método de pago (crédito, débito o PSE).<br>• Las boletas quedan reservadas por 24 horas.<br>• Si no se paga en 24 horas, las boletas se liberan automáticamente. |
| **Observaciones** | • Requiere control automático de tiempo para liberar reservas.<br>• Validar disponibilidad antes de confirmar la compra. |
| **Nota** | Elaboración propia. |

---

## Historia de Usuario 3

| Campo | Detalle |
|-------|---------|
| **Número** | 3 |
| **Usuario** | Usuario |
| **Nombre historia** | Reportar pago |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Medio |
| **Puntos estimados** | 8 |
| **Iteración asignada** | 1 |
| **Programador responsable** | Rafael Pastor |
| **Descripción** | Como usuario, quiero registrar el pago ingresando mi número de identificación y número de comprobante, para confirmar la compra de mis boletas. |
| **Validación** | • El usuario ingresa número de identificación.<br>• El usuario ingresa número de comprobante.<br>• El sistema valida que el valor pagado coincida con la compra.<br>• Si coincide, las boletas cambian a estado "pagadas".<br>• Si no coincide, el sistema muestra mensaje de error. |
| **Observaciones** | • Validar coherencia entre valor pagado y valor registrado. |
| **Nota** | Elaboración propia. |

---

## Historia de Usuario 4

| Campo | Detalle |
|-------|---------|
| **Número** | 4 |
| **Usuario** | Usuario |
| **Nombre historia** | Consultar compras realizadas |
| **Prioridad en negocio** | Media |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 2 |
| **Programador responsable** | Karen Ríos |
| **Descripción** | Como usuario, quiero consultar mis compras realizadas para visualizar información detallada y controlar el estado de mis boletas. |
| **Validación** | • Muestra nombre del evento.<br>• Muestra número de boletas compradas.<br>• Muestra zona o ubicación.<br>• Muestra valor a pagar.<br>• Muestra estado (reservada, pagada o cancelada).<br>• Muestra fecha del evento.<br>• Las compras se ordenan por fecha más reciente. |
| **Observaciones** | • Requiere asociación correcta de compras al usuario. |
| **Nota** | Elaboración propia. |

---

## Historia de Usuario 5

| Campo | Detalle |
|-------|---------|
| **Número** | 5 |
| **Usuario** | Usuario |
| **Nombre historia** | Listar eventos disponibles |
| **Prioridad en negocio** | Alta |
| **Riesgo en desarrollo** | Bajo |
| **Puntos estimados** | 5 |
| **Iteración asignada** | 1 |
| **Programador responsable** | Karen Ríos |
| **Descripción** | Como usuario, quiero visualizar los eventos disponibles con su fecha, nombre y cantidad de boletas por zona, para seleccionar y reservar entradas fácilmente. |
| **Validación** | • Muestra nombre del evento.<br>• Muestra fecha del evento.<br>• Muestra disponibilidad de boletas por zona.<br>• Permite acceder a la reserva de boletas. |
| **Observaciones** | • Debe actualizar disponibilidad en tiempo real. |
| **Nota** | Elaboración propia. |

---