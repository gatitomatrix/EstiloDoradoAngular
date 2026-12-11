# Estilo Dorado

Sistema de ventas de la tienda **Estilo Dorado** (Cerro de Pasco). El cliente compra por la página web o por la aplicación del celular. La tienda administra productos, stock, pedidos, proveedores y reportes desde un panel web. Un asistente, **Dori**, recomienda productos y responde con información real de la tienda.

El proyecto está dividido en tres repositorios. Los tres forman un solo sistema.

| Parte | Repositorio | Qué hace |
| --- | --- | --- |
| Tienda y administración | [EstiloDoradoAngular](https://github.com/gatitomatrix/EstiloDoradoAngular) | Página de la tienda y panel del administrador |
| Servidor | [EstiloDoradoLaravel](https://github.com/gatitomatrix/EstiloDoradoLaravel) | Datos, pedidos, inventario, pagos, comprobantes, correos y Dori |
| Aplicación móvil | [EstiloDoradoMovil](https://github.com/gatitomatrix/EstiloDoradoMovil) | La misma tienda en Android |

En línea:

- Tienda: [https://estilodorado.net.pe](https://estilodorado.net.pe)
- Servidor: [https://estilo-dorado-api.onrender.com/api](https://estilo-dorado-api.onrender.com/api)

## Qué hace el cliente

- Ver el catálogo, buscar productos y armar el carrito.
- Crear una cuenta o entrar con Google.
- Elegir recojo en tienda o envío (Pasco, Huancayo, Lima y Callao).
- Pagar con tarjeta o Yape, o en efectivo al recoger en tienda.
- Pedir boleta o factura cuando el pago es electrónico.
- Ver sus compras, el estado del pedido y el comprobante.
- Hablar con Dori para elegir un producto, revisar sus últimos pedidos o pedir el contacto de la tienda.

## Qué hace la tienda

El panel de administración está solo en la web. Ahí se puede:

- Ver y actualizar productos. El stock no se cambia desde la ficha del producto.
- Registrar entradas y ajustes de inventario. La salida se confirma cuando el pedido pasa a entregado. Si se cancela, el stock regresa.
- Administrar proveedores y pedidos.
- Activar o apagar una promoción.
- Ver reportes por rango de fechas.
- Revisar **Consultas Dori** (lo que preguntó cada cliente) e **Interés Dori** (qué productos se buscaron o se agregaron desde el chat).

## Cómo se conectan

La web y la aplicación no guardan la base de datos. Las dos llaman al servidor. El servidor guarda clientes, productos, pedidos, stock y las conversaciones de Dori.

Los correos salen desde el servidor: bienvenida al crear la cuenta, código para recuperar la contraseña, aviso cuando la contraseña cambia y aviso en cada cambio de estado del pedido. Si el pago ya se hizo, el correo puede incluir el comprobante.

## Dori

Dori está en la tienda web y en la aplicación. Responde con productos del catálogo (foto, precio y stock) y el cliente puede agregarlos al carrito desde el chat. Si la persona inició sesión, le muestra sus últimos pedidos y el WhatsApp de la tienda. Si no ha entrado, no entrega datos de otros clientes ni el número de contacto.

## Este repositorio

Este repositorio es la **página web**: la tienda que ve el cliente y el panel que usa la tienda. Se publicó en [estilodorado.net.pe](https://estilodorado.net.pe). No tiene base de datos propia: consume el servidor de [EstiloDoradoLaravel](https://github.com/gatitomatrix/EstiloDoradoLaravel).

Para verla en local, dentro de esta carpeta:

```bash
npm install
npm start
```

La tienda queda en `http://localhost:4200/`.
