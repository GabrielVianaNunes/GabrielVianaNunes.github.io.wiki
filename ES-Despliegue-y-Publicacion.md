[[Home|Português]] · [[EN-Home|English]] · [[DE-Home|Deutsch]] · **Español**

# Despliegue y publicación

## Cómo sale el sitio al aire

El sitio es servido por **GitHub Pages** desde la rama `main`, carpeta raíz (`/`), sin etapa de build.
La dirección final es **https://gabrielviananunes.github.io/** (el repositorio se llama `GabrielVianaNunes.github.io`).

Publicar significa hacer el merge en `main`: siga el ciclo de [[ES-Flujo-de-Trabajo]] (release `develop` a `main`).

## Después del merge

- Pages tarda de algunos segundos a pocos minutos en actualizarse.
- Los navegadores y el CDN suelen servir CSS y HTML antiguos; recargue sin caché antes de pensar que algo falló.
- La URL canónica y el `og:url` apuntan a `https://gabrielviananunes.github.io/`.

## Vista previa en redes sociales

La imagen `assets/img/og-image.png` (1200×630) alimenta la vista previa en LinkedIn, WhatsApp y similares. Esas
plataformas guardan la vista previa antigua por un tiempo; herramientas como el Facebook Sharing Debugger fuerzan el recache.

## Checklist de release

- [ ] Dos temas, 4 idiomas, celular y consola verificados.
- [ ] `PROJECT_STATUS.md` y `README.md` actualizados.
- [ ] Grafo actualizado (`graphify . --update`) cuando haya cambios relevantes.
- [ ] PR de release creado y mergeado, y PR de sincronización `main` a `develop` hecho.
