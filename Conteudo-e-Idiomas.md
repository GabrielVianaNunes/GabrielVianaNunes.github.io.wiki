**Português** · [[EN-Home|English]] · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Conteúdo e idiomas

## Como as traduções funcionam

- O texto traduzível usa atributos `data-i18n` (e `data-i18n-attr` para atributos como `aria-label`)
  apontando para chaves do dicionário em `assets/js/i18n.js`.
- Idiomas: português (`pt`), inglês (`en`), alemão (`de`) e espanhol (`es`).
- No primeiro acesso o idioma é detectado pelo navegador, com fallback em inglês. A escolha manual no
  seletor fica salva em `localStorage` (`site-lang`) e tem prioridade.
- O HTML guarda o texto em inglês como conteúdo padrão; o JavaScript troca pelo idioma ativo.

## Convenção de chaves

`seção.item.campo`, por exemplo `projects.blackbox.title`, `experience.zeiss.period`, `skills.other.desktop`.
Toda chave nova precisa existir **nos 4 idiomas**.

## Como adicionar um projeto

1. Em `index.html`, dentro de `.cards` na seção `#projetos`, copie um `<article class="card">` e ajuste:
   título (`data-i18n="projects.<id>.title"`), descrição (`projects.<id>.desc`), tags (`<ul class="tags">`)
   e, se houver repositório público, um `<a class="case-link" ... data-i18n="projects.repoLink">`.
2. Em `assets/js/i18n.js`, adicione `projects.<id>.title` e `projects.<id>.desc` nos 4 dicionários.
3. Confira os 4 idiomas no navegador e a largura de celular.

O case em destaque do SENAI usa `.case-study--featured` com blocos Problema, Solução e Impacto.

## Como adicionar uma habilidade

- Na seção `#habilidades`, adicione um `<li>` no grupo certo (Backend, Frontend, Database, Tools ou Other):
  `<li><i class="devicon-<nome>-plain colored"></i> Nome</li>`.
- Confira o nome do ícone no catálogo do devicon. Se não houver logo oficial, use um SVG próprio no padrão
  `skill-svg` e uma chave `skills.<grupo>.<item>` traduzida nos 4 idiomas.
- Só entra o que faz sentido no grupo: ferramenta em Tools, linguagem em Backend ou Frontend, banco em Database.

## Regras de texto

- Sem travessões: períodos usam hífen, cargos e localização usam ponto médio, frases corridas usam vírgula ou ponto.
- Tom profissional e direto, sem humor.
- O site não expõe detalhes internos do SENAI ou da ZEISS.

## Contato e currículo

E-mail (`mailto:`), LinkedIn, GitHub e o PDF em `assets/cv/Gabriel-Viana-Nunes-CV.pdf`.
