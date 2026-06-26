# Política de Segurança

A **CESASMAF** trata **dados sensíveis de pessoas atendidas**. Levamos segurança e
privacidade a sério e agradecemos quem nos ajuda a proteger essas informações.

## Como relatar uma vulnerabilidade

> ⚠️ **Não** abra uma *issue* pública para relatar falhas de segurança ou vazamento de dados.
> A divulgação pública pode expor pessoas a risco antes da correção.

Envie um relato **privado e responsável** por um destes canais:

- ✉️ **E-mail:** adsocial.projetoacdg@gmail.com (assunto: `[SEGURANÇA]`)
- 🔒 **GitHub:** aba **Security → Report a vulnerability** (*Private Vulnerability Reporting*), quando habilitada no repositório

Inclua, se possível:

- Descrição da falha e do impacto potencial
- Passos para reproduzir
- Versão/branch afetada
- Sugestão de correção (opcional)

## Nosso compromisso

- **Confirmamos o recebimento** em até **3 dias úteis**.
- Mantemos você informado sobre a análise e a correção.
- Damos **crédito** a quem relatar, se assim desejar.
- Pedimos um prazo razoável para corrigir **antes** de qualquer divulgação pública.

## Escopo

Tem prioridade máxima qualquer falha que possa:

- Expor **dados pessoais** de pessoas atendidas (LGPD)
- Permitir **acesso não autorizado** a sistemas ou contas
- Comprometer **segredos** (credenciais, tokens, chaves)

## Vazou um segredo por engano?

Se uma credencial foi commitada por acidente:

1. **Revogue/rotacione o segredo imediatamente** — apagar o commit **não basta**, o histórico do Git guarda tudo.
2. Avise a equipe em **adsocial.projetoacdg@gmail.com**.
3. Remova o segredo do histórico (ex.: `git filter-repo`) e force a atualização com cuidado.

## Boas práticas que adotamos

- Segredos **fora do Git**, em cofres/variáveis de ambiente
- **Autenticação em dois fatores (2FA)** para os membros da organização
- Monitoramento e atualização de **dependências**
- Princípio do **menor privilégio** nos acessos

Obrigado por ajudar a manter seguras as pessoas que atendemos. 💚
