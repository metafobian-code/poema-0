# Poema = [0

Un poema net art. Un cuervo toma píxeles de un frasco, uno a uno, y los tira al fondo de la imagen. El fondo los va acumulando. Cuando el frasco se vacía, todo vuelve a empezar.

Arriba, un brazo robótico baja desde el borde de la imagen y su mini mano pinta el `[` del título trazo por trazo. Un glitch lo borra y la mano vuelve a pintarlo.

![Poema = \[0](media/preview.png)

Video en bucle: [`media/poema-net-art.mp4`](media/poema-net-art.mp4)

## Cómo verlo

Abre `index.html` en cualquier navegador. No necesita instalar nada: es un solo archivo HTML con su CSS y su JavaScript.

### Publicarlo con GitHub Pages

1. Sube esta carpeta a un repositorio.
2. En el repositorio, ve a **Settings › Pages**.
3. En **Source** elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`.
4. Guarda. En un minuto la obra queda en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.

## El código también es el poema

La animación vive en bucles `while`. El cuervo no tiene final:

```js
async function cuervo() {
  while (true) {
    await quedarseQuieto();
    llenarFrasco();
    vaciarFondo();
    while (frasco.length) {
      await quedarseQuieto();
      const p = await picotear();
      lanzar(p);
      await espera(270);
    }
    await espera(2500);
    await glitch(800);
  }
}
```

Cada píxel lanzado vuela en su propio `while`, hasta que cae y se queda en el montón.

La mano robótica tiene su propio bucle:

```js
async function manoRobotica() {
  await espera(1500);
  while (true) {
    await quedarseQuieto();
    await borrarCorchete();
    await espera(300);
    await pintarCorchete();
    await espera(7000);
  }
}
```

## Accesibilidad

Si el sistema tiene activado **reducir movimiento**, la obra se muestra quieta, en una noche a medias: el frasco medio vacío, el fondo medio lleno y el corchete ya pintado. Si se desactiva, el cuervo empieza a moverse.

## Archivos

```
index.html               la obra
media/preview.png        captura
media/poema-net-art.mp4  video en bucle, 1080×1350, 40 s
```
