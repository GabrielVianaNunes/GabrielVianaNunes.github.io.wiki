**Português** · [[EN-Home|English]] · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Decisões e histórico

## Decisões de conteúdo

- Idioma padrão: o do navegador (pt, de ou es), com fallback em inglês; a escolha manual persiste.
- Case do SENAI: linka o repositório público `TCC`; o texto continua genérico para não expor detalhes internos
  do SENAI ou da ZEISS.
- E-mail de contato usa `mailto:`, decisão consciente do dono do site.
- Identidade visual: western moderno e profissional; nada de pixel art, ilustração ou humor, nada copiado do
  overview do GitHub.
- Tema padrão: escuro. Quem já escolheu um tema mantém a escolha.
- Habilidades: só entra tecnologia que faça sentido no grupo e que o dono realmente usa.
- Logo: GVN "Lasso Dial V", escolhida entre vários conceitos; as marcas dos projetos seguem o jargão de
  marcas de gado (sem tradução).

## Linha do tempo

| Quando | O que aconteceu |
|---|---|
| jul/2026 | Reforma completa do site (redesign em 11 tarefas), conteúdo real e currículo na linha do tempo |
| jul/2026 | Scroll storytelling com GSAP, efeitos interativos e efeitos mobile; tilt 3D e giroscópio testados e removidos |
| jul/2026 | Repositório renomeado para `GabrielVianaNunes.github.io` e GitHub Pages ativo |
| jul/2026 | Favicon e og-image gerados (estavam vazios) |
| out/2026 | Projetos atualizados: SENAI aponta para `TCC` e entra o Developer Black Box |
| out/2026 | Habilidades do Black Box, Docker e remoção dos travessões |
| out/2026 | Redesign "western moderno" (Ranch Noir), tema escuro como padrão, novos favicon e og-image |
| out/2026 | Marcas de ferro com marcação a fogo, luz do dia, divisores com estrela e nome no topo |
| out/2026 | Logo GVN "Lasso Dial V" no topo, rodapé, favicon e imagem de compartilhamento |
| out/2026 | Git flow com `main` e `develop` protegidas; README, `PROJECT_STATUS.md`, grafo e esta wiki atualizados |

## Bugs já corrigidos (para não repetir)

- `.tags li` preso em `prefers-color-scheme` em vez de `data-theme`.
- Itens do seletor de idioma sem suporte a teclado.
- Ícone do Angular invisível no tema claro (a devicon o define como branco).
- Grid de "Outras competências" desalinhando ícones.
- URL canônica e `og:url` apontando para o domínio errado.
- Botão com `[hidden]` não escondia por empate de especificidade.

## Pendências conhecidas

- Busca de anterioridade no INPI e consulta a um agente de propriedade industrial antes de registrar a logo.
- Trocar `assets/img/profile.jpg` por uma foto mais profissional (layout já preparado, sem mexer em código).
- Revisar o card do Ultralino conforme o robô evoluir.
- Confirmar a previsão de formatura (fim de 2026) perto da data.
- Testar a prévia real do link em WhatsApp e LinkedIn depois do próximo deploy.
