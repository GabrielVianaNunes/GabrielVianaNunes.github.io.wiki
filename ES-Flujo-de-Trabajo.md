[[Home|Português]] · [[EN-Home|English]] · [[DE-Home|Deutsch]] · **Español**

# Flujo de trabajo (git flow)

## Ramas

| Rama | Función |
|---|---|
| `main` | Producción. Es la rama publicada en GitHub Pages. |
| `develop` | Integración. Recibe las features. |
| `feature/*` | Un cambio por rama, creada a partir de `develop`. |
| `release/*` | Preparación de una versión, cuando sea necesario. |
| `hotfix/*` | Corrección urgente, creada a partir de `main`. |

Las ramas temporales se **eliminan después del merge** (local y remoto). Solo `main` y `develop` son permanentes.

## Protección de ramas

`main` y `develop` exigen Pull Request y tienen: 0 aprobaciones requeridas (el repo tiene un solo mantenedor), conversaciones
resueltas antes del merge, **sin force push** y **sin eliminación**. La opción de que también valga para administradores
está desactivada, para permitir un hotfix en una emergencia.

## Ciclo de un cambio

1. `git switch -c feature/<tema> origin/develop`
2. Commits en portugués, pequeños y con mensaje claro.
3. PR de `feature/<tema>` a `develop`; después del merge, elimine la rama.
4. Cuando `develop` esté lista, PR de release `develop` a `main`. El merge en `main` publica el sitio.
5. PR `main` a `develop` con **merge commit** (no squash), para que las dos vuelvan a quedar idénticas.

## Convenciones

- Mensajes de commit y descripciones de PR en portugués.
- Un PR por asunto; el texto del PR trae un resumen y cómo se probó.
- Los specs y planes de cambios mayores están en `docs/superpowers/`.
