# Pro Gestión Almacén

Punto de venta (POS) para almacenes, minimarkets y negocios de barrio en Chile. Escanea, cobra, controla el fiado, avisa qué reponer y qué está por vencer. Funciona con y sin internet.

[![Pro Gestión Almacén en funcionamiento](capturas/demo.gif)](https://mmendozamu.github.io/proyectos/pro-gestion-almacen/)

[**Ver el video y la ficha completa**](https://mmendozamu.github.io/proyectos/pro-gestion-almacen/) | [Pedir una demostración por WhatsApp](https://wa.me/56910213406) | [Reservar 30 minutos](https://calendar.app.google/bbJz2wiqFJggZBwE7)

> **Estado: piloto, versión 2.1.** Funciona completo y busca sus primeros negocios de prueba. Las imágenes usan un negocio, clientes y ventas inventados.

## Qué hace

| Área | Detalle |
|---|---|
| **Venta** | Lector USB, Bluetooth o la cámara del celular. Productos por peso, promociones automáticas y aviso para revisar la cédula al vender alcohol |
| **Cobro** | Efectivo con vuelto y redondeo legal, tarjeta, transferencia, pago dividido y fiado con límite por cliente |
| **Inventario** | Qué pedir a cada proveedor según lo vendido, vencimientos por lote, conteo con lector y etiquetas de precio con código |
| **Compras** | Registro de facturas, costo promedio, impuesto adicional y aviso cuando un precio queda corto |
| **Caja** | Turnos, retiros, conteo sin ver el monto esperado y diferencia al cierre |
| **Reportes** | Venta, ganancia, horas fuertes, productos que no pueden faltar y plata detenida |

## Capturas

![Venta](capturas/vender.webp)

| Reposición por proveedor | Vencimientos |
|---|---|
| ![Reposición por proveedor](capturas/reponer.webp) | ![Vencimientos](capturas/vencimientos.webp) |
| **Etiquetas de precio** | **Reportes** |
| ![Etiquetas de precio](capturas/etiquetas.webp) | ![Reportes](capturas/reportes.webp) |

En el celular:

<img src="capturas/celular-vender.webp" width="240" alt="Pro Gestión Almacén en el celular, pantalla de vender"> <img src="capturas/celular-reponer.webp" width="240" alt="Pro Gestión Almacén en el celular, pantalla de reponer"> <img src="capturas/celular-reportes.webp" width="240" alt="Pro Gestión Almacén en el celular, pantalla de reportes">

## Instalación, datos y respaldo

- **Instalación:** se abre en Chrome o Edge y se instala desde el navegador, en computador, tablet o celular.
- **Datos:** quedan en una base de datos dentro del equipo del negocio. No pasan por un servidor.
- **Respaldo:** archivo cifrado con una clave del dueño, con copia automática a una carpeta en computadores con Chrome o Edge.
- **Excel y Google Sheets:** libro con ventas por día, detalle, productos y clientes.

## Seguridad

Respaldo cifrado (AES-256), PIN por persona con bloqueo tras varios errores, funciones por rol, autorización del administrador para operaciones delicadas, registro de actividad y bloqueo de código ajeno. Para informar una falla, mira [SECURITY.md](SECURITY.md).

## Lo que todavía no hace

- No emite boleta electrónica del SII. Entrega un comprobante interno y tiene preparada la conexión con un proveedor autorizado.
- Trabaja con un equipo por negocio.
- El pago con tarjeta se hace en la máquina del banco y se confirma en el sistema.

## Hecho con

JavaScript, IndexedDB y Service Worker, sin bibliotecas para la interfaz. Es una aplicación web instalable (PWA).

Este repositorio muestra el producto. El código fuente es privado.

También existe [Pro Gestión Café](https://mmendozamu.github.io/proyectos/pro-gestion-cafe/), para cafeterías.

[Ver todos mis proyectos en video](https://mmendozamu.github.io/proyectos/).

## Contacto

Marcelo Mendoza, Región del Biobío, Chile. [WhatsApp](https://wa.me/56910213406) | [Página](https://mmendozamu.github.io/) | [LinkedIn](https://www.linkedin.com/in/mendozamarcelo)

© 2026 Marcelo Mendoza. Todos los derechos reservados.
