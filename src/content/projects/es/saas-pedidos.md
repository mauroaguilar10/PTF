---
title: Comanda, pedidos en tiempo real
summary: SaaS de pedidos para rotiserías y pizzerías. El cliente pide desde un link, la cocina lo ve al instante y el dueño sigue todo desde un panel con roles.
status: en-desarrollo
order: 2
featured: true
stack: [TypeScript, Node.js, Fastify, React, PostgreSQL, Drizzle, Socket.IO, Zod]
repo: https://github.com/mauroaguilar10/Comanda
demo: https://comanda-dvk.pages.dev
started: 2026-11-27
---

## Problema

Los locales de comida chicos de Villa Mercedes (San Luis) toman pedidos por WhatsApp y por teléfono. Los mensajes se pierden entre chats, la cocina se entera tarde y el cliente no sabe cuándo sale su pedido. Las apps de delivery grandes resuelven eso, pero cobran una comisión alta por pedido.

Quería un sistema propio, simple de usar desde el celular y que sirviera para muchos locales a la vez.

## Solución

Comanda es un SaaS multi-tenant: un mismo despliegue atiende a muchos locales con sus datos aislados.

- **El cliente** entra a la tienda del local desde un link o un QR, arma el carrito y pide sin crear cuenta. Recibe un link para seguir su pedido.
- **La cocina** ve el pedido nuevo al instante, con aviso sonoro, y lo mueve de estado: recibido, en preparación, listo.
- **El repartidor** ve los pedidos listos para envío y los marca en camino y entregados.
- **El dueño y el encargado** cargan el menú con fotos, pausan productos sin stock, abren y cierran la tienda e invitan al equipo con un link para compartir por WhatsApp.

## Decisiones técnicas

| Decisión | Por qué | Alternativa descartada |
| --- | --- | --- |
| Monolito modular en TypeScript | Un solo despliegue fácil de operar, con módulos que no leen las tablas de otros. Así un CRM con IA se suma después sin tocar el resto. | Microservicios: demasiada infraestructura para un equipo de una persona. |
| Monorepo con esquemas Zod compartidos | La API valida con los mismos esquemas que tipan la web. Si cambia un contrato, el build falla antes de llegar a producción. | Tipos duplicados en el front y el back, que se desincronizan sin aviso. |
| PostgreSQL con `business_id` en cada tabla | Aislamiento de datos por local con una sola base, y transacciones para lo crítico, como numerar pedidos. | Una base por cliente: más cara y más difícil de migrar. |
| Auth propia con cookie httpOnly y Argon2 | La sesión no queda expuesta a JavaScript, y las contraseñas se guardan con el algoritmo recomendado hoy. | Tokens en `localStorage`, que un script inyectado puede leer. |
| Precios calculados en el servidor | La tienda solo manda producto y cantidad. Si se confiara en el precio del navegador, cualquiera podría pedir una pizza a $1. | Total enviado por el cliente. |
| Socket.IO con salas por local y por pedido | Cada evento llega solo a quien tiene permiso de verlo: el panel del local o el cliente con el link de seguimiento. | Consultar la API cada pocos segundos, más lento y más caro. |
| Montos en centavos | Enteros: sin errores de redondeo de punto flotante al sumar el total. | Números decimales. |

## Desafíos

**Números de pedido sin repetidos.** En el mostrador se dice "el pedido 14", así que cada local necesita su propia numeración. Dos pedidos simultáneos podían recibir el mismo número. Lo resolví con una tabla de secuencias y un `INSERT … ON CONFLICT DO UPDATE … RETURNING`, que es atómico en PostgreSQL.

**Pedidos que no cambian con el menú.** Si el local sube un precio o borra un producto, el pedido de ayer tiene que seguir mostrando lo que se cobró. Cada ítem guarda una copia del nombre y del precio al momento de pedir.

**Permisos por rol en el backend.** La cocina no puede cancelar pedidos y el repartidor no toca los de retiro. Las transiciones válidas viven en el paquete compartido: la API las hace cumplir y la web las usa para mostrar solo los botones que corresponden.

**Deploy gratis con sesiones seguras.** La web y la API quedaron en dominios distintos, y la cookie de sesión no viajaba entre ellos. Una función de Cloudflare reenvía `/api` a la API, así el navegador ve un solo origen y la cookie sigue siendo `SameSite`. Los WebSockets también pasan por ahí.

## Resultado

- **Demo online** en Cloudflare Pages, con la API en Render y PostgreSQL en Neon, a US$0 por mes. Como es el plan gratis, la API se duerme sin uso y la primera visita puede tardar un minuto.
- **173 tests automáticos** (API, web y contratos compartidos). La API se prueba sin levantar servidor ni base.
- **CI en GitHub Actions**: cada cambio entra por pull request con typecheck, tests y build en verde.
- Probado de punta a punta en producción: registro, menú, pedido desde la tienda y aviso en tiempo real al panel.

## Próximos pasos

- Fotos del menú en Cloudflare R2.
- Dominio propio y servidor dedicado para usarlo con locales reales.
- Un módulo CRM con un agente de IA que recibe contactos, los cualifica y automatiza el seguimiento.
