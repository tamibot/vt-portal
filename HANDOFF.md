# HANDOFF · vt-portal

_Actualizado: 14-dic-2026 (cierre de repos). Repositorio PÚBLICO: aquí no van claves ni datos de pacientes._

## Objetivo
Portal web (HTML estático) de la nutricionista Vanessa Tello: seguimiento del paciente, panel del equipo (calendario, cobros,
tareas, seguimiento, Excel/reportes), novedades, informes, asistente de WhatsApp (encender/apagar y horario) y, desde el 14-dic,
chats de Kommo dentro del portal. Dominio: `portal.vanessatello.com.pe`.

## Estado real
- En producción. Último cambio: `48194fb` (14-dic) pestaña **Chats** (leer y responder sin abrir Kommo).
- Antes: pestaña Asistente (26-nov), precios de paquetes (25-nov), hojas de la Clínica Avendaño y cortes de reportes (23–24-nov).
- Los datos no viven aquí: el front llama a un webhook de n8n (`/webhook/portal-vt`) que lee/escribe Kommo y las hojas.
  `datos/demo.json` son datos de demostración.

## Archivos clave
`index.html` (paciente), `cliente.html`, `equipo.html`, `admin.html`, `informes.html`, `novedades.html`, `bot-noche.html`,
`probar-asistente.html`, `guia.html` + `guia/` (capturas), `manual.html`, `brand/`.

## Repo, rama y despliegue
- GitHub `tamibot/vt-portal` (**público**), rama `main`.
- **Cada push a `main` despliega solo**: Railway (servicio de producción del dominio) y GitHub Pages. Las direcciones viejas
  (`*.up.railway.app`, `github.io`) redirigen al dominio. Por eso los cambios de documentación van a una rama
  (`respaldo/cierre-2026-12-14`) y solo se integran junto con un cambio real.

## Credenciales
Ninguna en el repo. La lógica y las claves (Kommo, Google) están en el flujo de n8n del webhook; ver el proyecto de n8n en Railway.

## Decisiones
- Front estático sin build: se edita el HTML directo.
- Sin datos reales de pacientes en el repo (es público).

## Pendientes
- Confirmar con Sheilla/Vanessa el uso de la pestaña Chats (14-dic).

## Prompt para retomar
> Retoma `~/Developer/vt-portal` (repo público, push a main = producción). Lee HANDOFF.md. Prueba los cambios abriendo el HTML en local,
> no subas datos de pacientes, y publica a `main` solo con OK de Martín.
