**Português** · [[EN-Home|English]] · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Deploy e publicação

## Como o site vai ao ar

O site é servido pelo **GitHub Pages** a partir da branch `main`, pasta raiz (`/`), sem etapa de build.
O endereço final é **https://gabrielviananunes.github.io/** (o repositório se chama `GabrielVianaNunes.github.io`).

Publicar significa fazer o merge na `main`: siga o ciclo em [[Fluxo-de-Trabalho]] (release `develop` para `main`).

## Depois do merge

- O Pages leva de alguns segundos a poucos minutos para atualizar.
- Navegadores e CDN costumam servir CSS e HTML antigos; recarregue sem cache antes de achar que algo falhou.
- A URL canônica e o `og:url` apontam para `https://gabrielviananunes.github.io/`.

## Prévia em redes sociais

A imagem `assets/img/og-image.png` (1200×630) alimenta a prévia no LinkedIn, WhatsApp e afins. Essas
plataformas guardam a prévia antiga por um tempo; ferramentas como o Facebook Sharing Debugger forçam o recache.

## Checklist de release

- [ ] Dois temas, 4 idiomas, celular e console conferidos.
- [ ] `PROJECT_STATUS.md` e `README.md` atualizados.
- [ ] Grafo atualizado (`graphify . --update`) quando houver mudanças relevantes.
- [ ] PR de release criado e mergeado, e PR de sincronização `main` para `develop` feito.
