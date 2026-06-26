# Como contribuir

Obrigado por querer ajudar a **CESASMAF**! Toda contribuição — código, documentação,
tradução, design ou divulgação — fortalece nossa rede de apoio em Roraima.

Este guia vale para **todos os repositórios** da organização.

## Antes de começar

- Leia o nosso [Código de Conduta](CODE_OF_CONDUCT.md).
- Procure nas *issues* existentes se o assunto já está sendo tratado.
- Para mudanças grandes, **abra uma issue antes** para alinharmos a ideia.

## Fluxo de contribuição

1. **Fork** do repositório (ou crie uma branch, se você for membro).
2. Crie uma branch a partir da `main` com nome descritivo:
   - `feat/...` para novas funcionalidades
   - `fix/...` para correções
   - `docs/...` para documentação
   - `chore/...` para manutenção
3. Faça suas alterações em **commits pequenos e claros**.
4. Garanta que testes e *linters* do projeto passam localmente.
5. Abra um **Pull Request** para a `main`, descrevendo **o quê** e **por quê**.
6. Aguarde a revisão. PRs entram apenas **após revisão e aprovação**.

## Padrão de commits

Usamos [Conventional Commits](https://www.conventionalcommits.org/pt-br/):

```
tipo(escopo): resumo no imperativo

Corpo opcional explicando o porquê da mudança.
```

Exemplos: `feat(pacientes): adiciona busca por nome`, `fix(auth): corrige expiração de token`.

## Regras inegociáveis

> ⚠️ Tratamos dados de pessoas em situação de vulnerabilidade. Estas regras protegem essas pessoas.

- ❌ **Nunca** faça commit de dados pessoais reais (nomes, CPF, prontuários, endereços).
- ❌ **Nunca** faça commit de senhas, tokens, chaves ou arquivos `.env` com valores reais.
- ✅ Use sempre **dados sintéticos/anonimizados** em exemplos e testes.
- ✅ Mantenha o **`.gitignore`** atualizado para evitar vazamentos acidentais.
- ✅ Encontrou uma vulnerabilidade? Siga o [SECURITY.md](SECURITY.md) — **não** abra issue pública.

## Revisão

- Seja respeitoso e objetivo ao revisar e ao receber revisão.
- Prefira sugestões a exigências; explique o **porquê**.
- Um PR aprovado é mérito de quem propôs **e** de quem revisou.

## Dúvidas

Fale com a gente em **adsocial.projetoacdg@gmail.com** ou abra uma *issue* com o rótulo `dúvida`.
