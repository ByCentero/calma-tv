# Cómo funciona

- Las apps se detectan con la API local de la tele (`127.0.0.1:8001/api/v2/applications/<id>`)
  y se abren con el **servicio de Calma** (`service/service.js`), que TizenBrew arranca al abrir Calma:
  escucha en `127.0.0.1:8093` y abre las apps por el puente sdb interno de la tele (`0 was_execute`),
  porque la página de un módulo no tiene la API de Tizen y la API REST rechaza (401) las órdenes
  que salen de la propia tele. Planes B y C: la API REST y `tizen.application.launch`.
- **Ajustes → Diagnóstico** muestra qué vía funciona y por qué falló el último intento.
- No hay «abrir Calma al encender la tele»: se quitó en 1.3.2. Al abrirse, TizenBrew se cierra
  y se relanza en modo depuración, y relanzarlo desde fuera en ese momento lo dejaba en bucle.
  El servicio de Calma nunca abre TizenBrew.
- **Lo más parecido a arrancar al encender, sin tocar la tele**: en la tele, General y
  privacidad → Opciones de pantalla de inicio → **Ejecución automática de la última app = Sí**
  y **Empezar con Smart Hub = No**. Deja TizenBrew (con Calma) como lo último abierto antes de
  apagar; al encender, la tele vuelve a esa app. Es un ajuste de Samsung, reversible, y
  depende del modelo. Reemplazar el botón Home de verdad exige reescribir claves del sistema
  de la tele (vía un fallo de `appinstall` + un binario nativo por firmware, estilo CleanFrame):
  no se intenta aquí, porque en esta tele el modo desarrollador apunta a `127.0.0.1` (sin sdb
  desde el portátil) y dejaría el Home de toda la casa dependiendo de TizenBrew, que ya falla a veces.
- Arranque instantáneo: se pinta con las apps de la última vez y se actualiza por detrás.
  Sin desenfoques de fondo (`backdrop-filter`), que son muy caros en el procesador de la tele.
- Los módulos de TizenBrew (como TizenTube) se abren con el websocket del servicio de TizenBrew
  (`ws://127.0.0.1:8081`), igual que hace el propio menú de TizenBrew.
