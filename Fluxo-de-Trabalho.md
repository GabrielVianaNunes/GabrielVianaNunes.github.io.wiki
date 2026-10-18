**Português** · [[EN-Home|English]] · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Fluxo de trabalho (git flow)

## Branches

| Branch | Papel |
|---|---|
| `main` | Produção. É a branch publicada no GitHub Pages. |
| `develop` | Integração. Recebe as features. |
| `feature/*` | Uma mudança por branch, criada a partir da `develop`. |
| `release/*` | Preparação de uma versão, quando necessário. |
| `hotfix/*` | Correção urgente, criada a partir da `main`. |

Branches temporárias são **apagadas depois do merge** (local e remoto). Só `main` e `develop` são permanentes.

## Proteção de branch

`main` e `develop` exigem Pull Request e têm: 0 aprovações exigidas (o repo tem um só mantenedor), conversas
resolvidas antes do merge, **sem force push** e **sem exclusão**. A opção de valer também para administradores
está desligada, para permitir hotfix em emergência.

## Ciclo de uma mudança

1. `git switch -c feature/<tema> origin/develop`
2. Commits em português, pequenos e com mensagem clara.
3. PR de `feature/<tema>` para `develop`; depois do merge, apague a branch.
4. Quando a `develop` estiver pronta, PR de release `develop` para `main`. O merge na `main` publica o site.
5. PR `main` para `develop` com **merge commit** (não squash), para que as duas voltem a ficar idênticas.

## Convenções

- Mensagens de commit e descrições de PR em português.
- Um PR por assunto; o texto do PR traz resumo e como foi testado.
- Specs e planos de mudanças maiores ficam em `docs/superpowers/`.
