# Qué hacer en cada venta (5 minutos)

## 1. Elige el código del álbum y los usuarios

- **Código del álbum:** solo minúsculas y números, sin espacios ni tildes. Ejemplo: `perezsoto`, `anaypedro`, `amigas2026`.
- **Usuarios:** uno para quien compra y otro para quien recibe el regalo. Solo minúsculas y números. Ejemplo: `ana` y `pedro`.
- **Contraseñas:** mínimo 6 caracteres. Inventa una para cada uno.

## 2. Crea las dos cuentas en Firebase

1. Entra a console.firebase.google.com → proyecto `album-retro-mbdigital`.
2. Menú izquierdo → **Authentication** → pestaña **Users** → **Agregar usuario**.
3. Correo: `usuario@codigo.albumretro.app`. Por ejemplo: `ana@perezsoto.albumretro.app`.
4. Contraseña: la que inventaste → **Agregar usuario**.
5. Repite con el segundo usuario: `pedro@perezsoto.albumretro.app`.

## 3. Envía los datos SOLO a quien compró

Quien compra debe entrar **primero**: así queda como Jugador 1 y tiene el Taller para armar el regalo.
El segundo usuario se lo pasa a la persona que recibe el regalo cuando el álbum esté listo.

Mensaje para copiar y pegar:

> ¡Gracias por tu compra! 🎁 Tu Álbum Retro ya está listo para personalizar.
>
> 📲 Entra aquí desde el celular: https://matiasbozzodigita.github.io/album-retro-app/?a=CODIGO
>
> **Tus datos (entra tú primero):**
> Código del álbum: CODIGO
> Usuario: USUARIO1
> Contraseña: CLAVE1
>
> **Datos para quien recibe el regalo (pásaselos cuando esté listo):**
> Código del álbum: CODIGO
> Usuario: USUARIO2
> Contraseña: CLAVE2
>
> Para instalarla como app: abre el link en Chrome → menú ⋮ → "Agregar a pantalla de inicio".
> En la pestaña **TALLER** cambias las temáticas, los nombres y rarezas de las láminas, subes las fotos, eliges las fechas especiales y escribes la carta de bienvenida.
>
> 📘 Te adjunto una guía con todos los pasos.

## 4. Adjunta la guía

Envía junto al mensaje el PDF `Guia-Album-Retro.pdf`. Responde la mayoría de las dudas del cliente.

## Si alguien olvida su contraseña

Firebase → Authentication → Users → busca el correo → ⋮ → **Restablecer contraseña** no sirve porque el correo no existe de verdad.
En su lugar: ⋮ → **Borrar cuenta** y vuelve a crearla con el **mismo correo** y una contraseña nueva. Su progreso no se pierde.
