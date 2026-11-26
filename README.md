# Visor 3D · Cámaras de disipación C1–C3 (río Lameira, Marín)

Visor web del proyecto «Mellora na rede de saneamento de Marín · contorno do río Lameira».
Brétema · versión entregable v4 (26/11/2026).

## Contenido

| Archivo | Qué es |
|---|---|
| `index.html` | El visor (página única, three.js r128 desde CDN) |
| `visor_cifrado.txt` | Modelo de las cámaras C1–C3, mediciones y presupuesto (cifrado) |
| `bombeo_cifrado.txt` | Modelo del bombeo (cifrado; oculto en la página de entrada) |
| `acceso_cifrado.txt` | Comprobación del acceso |
| `audio/visita_01…24.txt` | Locuciones de la visita guiada (cifradas) |
| `.nojekyll` | Indica a GitHub Pages que sirva los archivos tal cual |

Los datos y los audios están cifrados con AES-256-GCM. La clave se deriva del usuario y la contraseña
(PBKDF2-SHA256, 310 000 iteraciones), así que sin ellos no se puede leer el modelo aunque el repositorio sea público.
Las credenciales no se incluyen en este repositorio: se facilitan aparte.

## Publicar en GitHub Pages

1. Copia todos estos archivos (incluida la carpeta `audio` y el archivo oculto `.nojekyll`) en la raíz del repositorio.
2. En GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. En uno o dos minutos la web queda en `https://<usuario>.github.io/<repositorio>/`.

Para actualizar, sustituye **todos** los archivos a la vez: el `index.html` y los `*_cifrado.txt` de una misma
entrega van juntos.
