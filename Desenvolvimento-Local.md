**Português** · [[EN-Home|English]] · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Desenvolvimento local

## Rodando

Não precisa instalar nada além de um servidor estático. Com Python:

```bash
python -m http.server 8000
```

Depois abra `http://localhost:8000`. Quem usa Claude Code tem o preset `portfolio` em `.claude/launch.json`
(porta 8080).

## Verificando uma mudança

1. Recarregue sem cache: o navegador costuma guardar CSS e HTML antigos (aconteceu com o GitHub Pages também).
2. Teste os **dois temas** e os **4 idiomas**.
3. Teste em largura de celular (cerca de 375px) e confira que **não há rolagem horizontal**.
4. Abra o console e confirme que **não há erros**.
5. Para mudanças de cor, confira contraste AA (4,5:1 para texto) nos dois temas.
6. Se mexer em textos, garanta que a chave exista nos 4 idiomas e que `node --check assets/js/i18n.js` passe.

## Dicas

- `favicon.png` (128×128) e `og-image.png` (1200×630) foram gerados com Python e Pillow, na paleta do site.
- Specs e planos de cada reforma ficam em `docs/superpowers/specs` e `docs/superpowers/plans`.
