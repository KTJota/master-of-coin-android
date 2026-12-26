# Política de privacidad

**Master of Coin**, app para Android. Última actualización: 26 de
diciembre de 2026.

## La app y la web

La app enseña la web de Master of Coin con el navegador de tu móvil. Lo que
apuntas ahí se guarda en tu cuenta, igual que si entras desde el navegador.

Lo que sigue es sobre los avisos de pagos, que es lo que la app añade. Es
opcional: con «Ahora no» puedes usarla sin que lea ninguno.

## Qué lee y para qué

Lee el título y el texto de las notificaciones de las apps que tengas marcadas
en su pantalla. De entrada son Google Wallet y los bancos que reconoce por el
nombre, y puedes quitarlas o añadir otras.

Los usa para una sola cosa: saber si es un pago o un cobro, sacar el importe, la
moneda, el nombre y la fecha, y preguntarte si quieres apuntarlo. Si enciendes
«Apuntar los pagos solos», lo apunta sin preguntarte.

No lee nada hasta que lo aceptas en la propia app.

El permiso de Android para leer notificaciones vale para todas las apps. De las
que no están marcadas, la app mira de cuál vienen y las descarta sin leer el
texto. Desde Android 12, además, le pide al sistema que no le entregue los chats.

## Qué guarda

En el móvil, qué has contestado, qué apps has marcado, con qué navegador se
abre la web, el tema que tienes puesto en ella, una clave al azar que se inventa
la app y en qué cuaderno apunta los pagos.

Con «Apuntar los pagos solos» encendido, también los pagos que aún no ha podido
mandar: el importe, la moneda, el nombre, la fecha y si es un gasto o un ingreso.
Cada uno se borra del móvil en cuanto Master of Coin contesta. Si en tres días no
lo consigue, lo borra la próxima vez que lo intenta y te pregunta si quieres
apuntarlo.

Los avisos que no entiende se quedan en la memoria, con todos los números
cambiados por ceros, para enseñártelos. Desaparecen al cerrarse la app. Los que
parecen llevar un código o una clave no se quedan.

## Qué envía

El texto de tus avisos, a ningún sitio. No lleva publicidad ni estadísticas.

### Si apuntas tú los pagos

Cuando tocas «Apuntar», abre Master of Coin con el importe, el
nombre y la fecha en la parte de la dirección que va detrás de `#`, que el
navegador no manda al servidor. Solo se guardan en tu cuenta si allí pulsas
«Guardar».

### Si enciendes «Apuntar los pagos solos»

Viene apagado y se enciende en Master of Coin, en «Automatización». Mientras esté
encendido, en cuanto llega el aviso de un pago o un cobro, la app manda a Master
of Coin el importe, la moneda, el nombre, la fecha y si es un gasto o un ingreso.
No manda el texto del aviso ni de qué app viene. Se guarda en el cuaderno que
elegiste, y lo puedes deshacer desde el propio aviso o borrar en la web.

Va cifrado (HTTPS) y con la clave de la app, que solo sirve para apuntar pagos en
ese cuaderno y deshacerlos: con ella no se entra en tu cuenta. En tu cuenta se
guarda una huella de esa clave, no la clave.

Sin conexión, el pago espera en el móvil y la app lo manda cuando vuelve, o al
abrirla. Para saber cuándo hay conexión usa el permiso de ver el estado de la red.

Para mandarlos usa el permiso de Internet. Si has aceptado los avisos, la app también lo
usa al abrir su pantalla y cuando llega el aviso de un pago, para preguntar si la
opción está encendida. Ahí solo manda su clave, nada del pago.

Se apaga en el mismo sitio, también desde otro móvil u ordenador.

### Si pulsas «Actualizar»

Desde la versión 0.6.0, la app pregunta a GitHub cuál es la última versión, la
descarga de ahí y se la pasa a Android para que la instale. No manda nada tuyo,
aunque GitHub ve tu dirección IP, como cualquier página que visitas. Solo lo hace
cuando lo pulsas.

Para eso es el permiso de instalar aplicaciones, que Android te pide la primera
vez. La app solo lo usa para sus propias versiones.

## Qué no hace

No oculta, borra ni contesta notificaciones. No hace pagos, no entra en tu banco
y no te pide claves.

## Cómo dejar de usarla

Con «Dejar de leer mis avisos» deja de leer al momento y borra los pagos que
estuvieran esperando. También puedes quitarle
el permiso en los ajustes de Android o desinstalarla, y con eso se borra lo que guarda
en el móvil. Tu cuenta de Master of Coin sigue como estaba. Si tenías encendido
«Apuntar los pagos solos», apágalo en «Automatización» para borrar también la
huella de la clave.

## Contacto

En las [incidencias del repositorio](https://github.com/KTJota/master-of-coin-android/issues).
Son públicas: no pongas datos personales.
