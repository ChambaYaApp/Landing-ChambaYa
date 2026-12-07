# ChambaYa - Landing page

Página web de presentación de **ChambaYa** (ChambeaYA), la plataforma para encontrar turnos cerca de ti o conseguir personal al instante. Es un sitio estático, sin build ni dependencias.

## Páginas

- `index.html`: página principal (servicios para trabajadores y negocios, cómo funciona, planes, contacto). Tiene selector de idioma ES / EN.
- `download.html`: página de descarga de la app.
- `public/`: imágenes, estilos y scripts.

## Descarga de la app

Los botones de `download.html` apuntan a los APK publicados en **Releases** de estos repos:

- [chambaya-app-distribution](https://github.com/ChambaYaApp/chambaya-app-distribution): app Android nativa
- [chambaya-multiplatform-app-distribution](https://github.com/ChambaYaApp/chambaya-multiplatform-app-distribution): app Flutter

Si publicas una versión nueva, actualiza los enlaces en `download.html`.

## Ejecutarlo en local

Abre `index.html` en el navegador, o levanta un servidor simple:

```bash
python3 -m http.server 8000
```

y entra a `http://localhost:8000`.

## Despliegue

El workflow `.github/workflows/deploy.yml` publica el sitio en **GitHub Pages** en cada push a `main`. Para que funcione hay que activar Pages en el repo: Settings → Pages → Source: **GitHub Actions**.

## Repos relacionados

- [Backend-ChambaYa](https://github.com/ChambaYaApp/Backend-ChambaYa)
- [App-Native-Android-ChambaYa](https://github.com/ChambaYaApp/App-Native-Android-ChambaYa)
- [MultiPlatform-App-Chambaya](https://github.com/ChambaYaApp/MultiPlatform-App-Chambaya)
