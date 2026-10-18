[[Home|Português]] · [[EN-Home|English]] · [[DE-Home|Deutsch]] · **Español**

# Desarrollo local

## Ejecución

No hace falta instalar nada además de un servidor estático. Con Python:

```bash
python -m http.server 8000
```

Después abra `http://localhost:8000`. Quien usa Claude Code tiene el preset `portfolio` en `.claude/launch.json`
(puerto 8080).

## Verificar un cambio

1. Recargue sin caché: el navegador suele guardar CSS y HTML antiguos (también ocurrió con GitHub Pages).
2. Pruebe los **dos temas** y los **4 idiomas**.
3. Pruebe en ancho de celular (unos 375px) y confirme que **no hay desplazamiento horizontal**.
4. Abra la consola y confirme que **no hay errores**.
5. Para cambios de color, verifique el contraste AA (4,5:1 para texto) en los dos temas.
6. Si modifica textos, asegúrese de que la clave exista en los 4 idiomas y de que `node --check assets/js/i18n.js` pase.

## Consejos

- `favicon.png` (128×128) y `og-image.png` (1200×630) se generaron con Python y Pillow, en la paleta del sitio.
- Los specs y planes de cada reforma están en `docs/superpowers/specs` y `docs/superpowers/plans`.
