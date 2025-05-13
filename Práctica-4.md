# Manual de Usuario

## Acceso

Abre la aplicación de escritorio o accede a la URL: `http://<IP_DEL_SERVIDOR>:3000`.

## Uso del Chat

- Escribe un mensaje y pulsa **Enviar**.
- Todos los usuarios conectados verán tu mensaje.

## Comandos disponibles

| Comando   | Descripción                              |
|-----------|------------------------------------------|
| `/help`   | Muestra todos los comandos disponibles  |
| `/list`   | Muestra el número de usuarios conectados|
| `/hello`  | Recibes un saludo del servidor          |
| `/date`   | Muestra la fecha y hora actuales        |

### Elegir nombre (nickname)

Al ingresar, se te pedirá que introduzcas un nombre para identificarte en el chat.

### Notificaciones

- Verás un mensaje de bienvenida al conectarte.
- Los demás usuarios recibirán notificaciones de tu llegada y desconexión.

### Aviso de escritura

"X está escribiendo..." se mostrará cuando otro usuario esté redactando un mensaje.

### Notificación sonora

Sonará un aviso cuando llegue un nuevo mensaje (excepto los tuyos).


---

# Documentación Técnica

## Descripción

Aplicación de chat en tiempo real utilizando:
- **Node.js** (servidor)
- **Express** (framework HTTP)
- **Socket.IO** (comunicación en tiempo real)
- **Electron** (interfaz gráfica)
- **QRCode** (generación de código QR)

## Mejoras Implementadas

- **QR**: Aparece un qr que devuelve la url para conectarse como cliente al chat.

## Instalación

1. Clona el repositorio:

```bash
git clone https://github.com/lplaaza/LTAW-Practicas.git
cd P4
npm install
npm start

🔗 El servidor se abrirá en: http://localhost:3000