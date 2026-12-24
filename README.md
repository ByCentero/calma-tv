<div align="center">

# Calma

**Un inicio limpio para teles Samsung: tus apps, sin anuncios ni recomendaciones.**

[Instalar](#instalar) · [Uso con el mando](#uso-con-el-mando) · [Cómo funciona](docs/como-funciona.md) · [Avisar de un fallo](https://github.com/ByCentero/calma-tv/issues)

![Pantalla de inicio de Calma, con las apps sobre un paisaje](docs/inicio.jpg)

</div>

Inspirado en la idea de CleanYourTV (que es para Android TV), hecho desde cero para Tizen
como módulo de [TizenBrew](https://github.com/reisxd/TizenBrew).

- Rejilla con **las apps que tiene instaladas tu tele** (se detectan solas al abrir).
- **YouTube sin anuncios**: si tienes TizenTube en TizenBrew, el icono de YouTube lo abre
  directamente y el YouTube normal (con anuncios) queda oculto.
- **Ordenar y ocultar apps** con el mando. El orden se guarda.
- **Carpetas** como en Apple TV (mantén OK en una app → Añadir a carpeta…).
- **Recientes** arriba a la derecha y, en cada app, cuándo la usaste por última vez.
- **Centro de control**: apagar la tele, volumen, apps abiertas (mantén OK para cerrarlas)
  y **liberar memoria** cerrando las apps que se quedan en segundo plano.
- **Logos reales** de las apps: Calma usa el icono que la propia tele tiene de cada app;
  si no lo puede leer, dibuja el logo de la marca (Netflix, HBO Max, Spotify…); y si no,
  el nombre en grande.
- **Fondos**: 4 colores (Noche, Grafito, Aurora, Atardecer) y 8 **paisajes** (montañas, lagos,
  costa…), con «Paisaje del día» que cambia solo. Las fotos son de Wikimedia Commons
  (créditos en [`app/bg/CREDITOS.md`](app/bg/CREDITOS.md)). Reloj y fecha.
- **Animaciones**: el paisaje de fondo respira (paneo lento tipo Ken Burns) y al abrir una app
  la baldosa crece mientras la pantalla se funde a oscuro. Se pueden apagar en Ajustes →
  Animaciones si la tele va justa.
- Punto verde en las apps abiertas en segundo plano.
- Opción para que **TizenBrew abra Calma directamente**.
- Guía de **privacidad** de la tele (cómo apagar el ACR y los anuncios por intereses).
- Un solo archivo, sin librerías, compatible con el navegador de Tizen 6 (2021).

![Centro de control de Calma](docs/control.jpg)

## Instalar

Necesitas TizenBrew funcionando en la tele.

1. Abre TizenBrew y pulsa el **botón verde** para abrir el gestor de módulos.
2. Elige **Añadir módulo GitHub**.
3. Escribe `ByCentero/calma-tv` y acepta.
4. Calma aparece en la lista de TizenBrew. Ábrela.

## Uso con el mando

| Mando | Qué hace |
|---|---|
| Flechas | moverse |
| OK | abrir la app |
| Mantener OK | menú de la app: abrir, cerrar, mover, ocultar, carpetas |
| Arriba | **Recientes**, y más arriba **Ordenar · Fondo · Ajustes · Control** |
| Ordenar → OK en una app | **Mover** (flechas + OK para soltar) u **Ocultar / Mostrar** |
| Atrás | salir de una carpeta, de Ordenar o cerrar paneles |
| Colores (si tu mando los tiene) | rojo = control · amarillo = ordenar · verde = ajustes · azul = fondo |

## Quitarlo / volver atrás

- **Que TizenBrew deje de abrir Calma al arrancar**: Calma → Ajustes →
  "Abrir Calma al abrir TizenBrew" → **No**.
- **Quitar Calma**: TizenBrew → botón verde → selecciona Calma → eliminar.
- Calma no cambia nada de la tele: no desinstala apps ni toca ajustes de Samsung.

## Límites (de Tizen, no de Calma)

- No sustituye el inicio de Samsung: el botón Home de la tele sigue abriendo el de Samsung.
  Calma se abre desde TizenBrew (o automáticamente al abrir TizenBrew).
- No puede desinstalar apps de sistema (Tizen no lo permite sin root).

## Cómo funciona

Calma detecta las apps con la API local de la tele y las abre con un servicio propio que arranca TizenBrew.
Los detalles, y por qué no puede abrirse al encender la tele, en [docs/como-funciona.md](docs/como-funciona.md).

## Desarrollo

```
cd dev
npm install
node mock-tv.js        # tele simulada: API de Samsung + servicio de TizenBrew
node test.js           # 107 comprobaciones con Chromium + capturas en dev/shots/
```
Abre `http://127.0.0.1:8081/module/gh%2FByCentero%2Fcalma-tv/app/index.html` en el navegador
para verlo (teclas 1-4 = botones de colores, Esc = Atrás).

## Créditos

Paisajes de Wikimedia Commons, CC BY-SA ([autores](app/bg/CREDITOS.md)). Logos de [Simple Icons](https://simpleicons.org).
Las marcas son de sus dueños y solo identifican cada app. Calma no tiene relación con Samsung.
