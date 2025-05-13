# Manual de Usuario - Chat Web

## Acceso

Abre el navegador y accede a: `http://localhost:3000`

## Uso del Chat

- Escribe un mensaje y pulsa **Enviar**.
- Todos los usuarios verán tu mensaje, excepto los comandos.

## Comandos disponibles

| Comando   | Descripción                              |
|----------|------------------------------------------|
| `/help`  | Muestra todos los comandos disponibles   |
| `/list`  | Muestra el número de usuarios conectados |
| `/hello` | Recibes un saludo del servidor           |
| `/date`  | Muestra la fecha y hora actuales         |

> Los comandos no serán visibles para otros usuarios.

## Notificaciones

- Al conectarte: verás un mensaje de bienvenida.
- Otros usuarios serán notificados de tu llegada.
- Al salir, los demás verán un aviso de desconexión.

## Requisitos

- Navegador moderno.

# Documentación Técnica - Chat Web con Socket.IO y Express

## Descripción

Aplicación web de chat en tiempo real utilizando:
- Node.js (servidor)
- Express (framework HTTP)
- Socket.IO (comunicación en tiempo real)
- HTML/CSS/JS (cliente)

## Instalación

```bash
git clone https://github.com/lplaaza/LTAW-Practicas.git
cd P3
npm install
node server.js

🔗 El servidor se abrirá normalmente en:
http://localhost:3000
