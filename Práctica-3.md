# Manual de Usuario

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

## Elegir nombre (nickname)

Al ingresar, se te pedirá que introduzcas un nombre para identificarte en el chat.

## Aviso de escritura

Verás el mensaje "X está escribiendo..." cuando otro usuario esté redactando un mensaje.

## Notificación sonora

Se escuchará un sonido cuando llegue un nuevo mensaje (excepto los tuyos).

> Asegúrate de tener activado el sonido en tu navegador.


## Requisitos

- Navegador moderno.

# Documentación Técnica

## Descripción

Aplicación web de chat en tiempo real utilizando:
- Node.js (servidor)
- Express (framework HTTP)
- Socket.IO (comunicación en tiempo real)
- HTML/CSS/JS (cliente)

## Mejoras Implementadas

- **Nicknames**: Cada usuario elige un nombre al entrar. Los mensajes y notificaciones usarán ese nombre.
- **"Usuario está escribiendo..."**: Muestra un aviso cuando alguien está escribiendo.
- **Sonidos**: Se reproduce un sonido cada vez que recibimos un nuevo mensaje (excepto los nuestros).

## Instalación

```bash
git clone https://github.com/lplaaza/LTAW-Practicas.git
cd P3
npm install
node server.js

🔗 El servidor se abrirá normalmente en:
http://localhost:3000
```
# Licencia
![](https://camo.githubusercontent.com/69658c678d234ebb4230ea297050cf2a646d06fd33802db08411e48876f677f1/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f322f32662f43435f42592d53415f332e302e706e67)