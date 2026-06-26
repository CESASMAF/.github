<div align="center">

<img src="https://raw.githubusercontent.com/CESASMAF/.github/main/profile/assets/logo-horizontal.png" alt="Raros Boa Vista" width="420" />

# CESASMAF

### Centro de Serviço e Assistência Social Maria Fernandes

*Assistência social, educação e defesa de direitos para crianças, adolescentes, jovens e famílias em Roraima.*

![Local](https://img.shields.io/badge/Boa%20Vista-Roraima%20%C2%B7%20Brasil-2e7d32)
![Setor](https://img.shields.io/badge/Terceiro%20Setor-OSC-1565c0)
![Desde](https://img.shields.io/badge/Desde-1985-6a1b9a)
![C%C3%B3digo](https://img.shields.io/badge/C%C3%B3digo-Aberto-f9a825)

</div>

---

## 👋 Quem somos

A **CESASMAF — Centro de Serviço e Assistência Social Maria Fernandes** é uma Organização da Sociedade Civil (OSC) sediada em **Boa Vista, Roraima**, em atividade desde **1985**. Atuamos na **defesa de direitos sociais** e mantemos um braço **educacional, profissional e de pesquisa**, sempre voltados a quem mais precisa.

Esta organização no GitHub reúne o **software livre** que damos suporte para gerir e ampliar nosso impacto social — desenvolvido em parceria e com **transparência pública**.

> 💚 Acreditamos que tecnologia paga com recurso público ou de fomento social deve ser **aberta, auditável e reutilizável** por outras organizações que enfrentam desafios parecidos.

---

## 🎯 Nossa atuação

Por meio do projeto **Raros Boa Vista** e de iniciativas próprias, oferecemos:

- 🧩 **Assistência multiprofissional** a pessoas com **doenças raras** e suas famílias
- 💻 **Inclusão digital** e capacitação profissional de jovens
- 🎨 **Desenvolvimento artístico** e oficinas culturais
- 🤝 **Fortalecimento de vínculos** e redes de apoio comunitário

| Impacto | Número |
|---|---|
| Jovens formados | **150+** |
| Famílias apoiadas | **85+** |
| Oficinas ativas | **3** |

---

## 🤝 Rede e parceiros

- **ACDG Brasil** — desenvolvimento e tecnologia social
- **Secretaria Municipal de Saúde de Boa Vista**
- **Projeto Raros Boa Vista** — [rarosboavista.com.br](https://www.rarosboavista.com.br/) · [@rarosboavista](https://instagram.com/rarosboavista)

---

## 💻 Esta organização no GitHub

Aqui ficam os repositórios que sustentam nossos serviços — incluindo o sistema de **gestão de assistência social** (`svc-social-care`). Como lidamos com **dados sensíveis de pessoas atendidas**, seguimos um conjunto de práticas que qualquer organização pública ou do terceiro setor deveria adotar.

---

## ✅ Boas práticas para organizações públicas

Estes são os princípios que guiam **todos** os repositórios desta organização. Servem também como modelo aberto para outras OSCs e órgãos públicos.

### 1. 🔎 Transparência e dados abertos
- Código de projetos com financiamento público ou social é **aberto por padrão** (*"dinheiro público, código público"*).
- Decisões técnicas relevantes são registradas em **ADRs** (Architecture Decision Records) versionados no repositório.
- O histórico (issues, pull requests, commits) é a **memória pública** do projeto — preservamos, não reescrevemos.

### 2. ⚖️ Software livre e licenciamento
- Todo repositório tem um arquivo **`LICENSE`** explícito. Sem licença, ninguém pode reutilizar legalmente.
- Preferimos licenças livres reconhecidas (ex.: **AGPL-3.0** para serviços, **MIT/Apache-2.0** para bibliotecas).
- Reutilizamos e creditamos: ao derivar de outro projeto, mantemos o vínculo de **fork** e o aviso de autoria original.

### 3. 🔐 Proteção de dados pessoais (LGPD)
- **Dados reais de pessoas atendidas nunca entram no repositório** — nem em código, testes, fixtures, prints ou logs.
- Usamos sempre **dados sintéticos/anonimizados** para exemplos e testes.
- Aplicamos **minimização**: coletamos e versionamos apenas o estritamente necessário.
- Funcionalidades de **consentimento, anonimização e direito ao esquecimento** são tratadas como requisito, não extra.

### 4. 🛡️ Segurança da informação
- **Segredos fora do Git**: senhas, tokens e chaves vivem em cofres (ex.: variáveis de ambiente, gestores de segredos) — nunca em `.env` commitado.
- **Autenticação em dois fatores (2FA)** obrigatória para todos os membros da organização.
- Cada repositório com superfície de risco tem um **`SECURITY.md`** explicando como relatar vulnerabilidades com responsabilidade.
- Dependências são monitoradas (ex.: Dependabot) e atualizadas com regularidade.

### 5. 🧭 Governança e colaboração
- **`CODE_OF_CONDUCT.md`** — ambiente acolhedor e respeitoso.
- **`CONTRIBUTING.md`** — como propor mudanças, padrões de commit e fluxo de revisão.
- Mudanças entram via **pull request com revisão** — nada direto na branch principal.
- A branch `main` é **protegida** e representa o estado estável.

### 6. ♿ Acessibilidade e inclusão
- Interfaces seguem diretrizes de acessibilidade (**WCAG**) — nossos públicos incluem pessoas com deficiência.
- Linguagem **clara, simples e em português**, pensada para a comunidade que atendemos.

### 7. 📚 Documentação e sustentabilidade
- Todo repositório começa por um **`README.md`** que explica o quê, o porquê e como rodar.
- Documentamos para que o projeto **sobreviva à troca de pessoas** — conhecimento não fica só na cabeça de quem programou.

---

## 📂 Estrutura mínima recomendada de um repositório

| Arquivo | Função |
|---|---|
| `README.md` | O que é, por que existe e como usar |
| `LICENSE` | Licença livre que permite reúso |
| `CODE_OF_CONDUCT.md` | Regras de convivência da comunidade |
| `CONTRIBUTING.md` | Como contribuir |
| `SECURITY.md` | Como relatar vulnerabilidades |
| `.gitignore` | Impede o commit de segredos e artefatos |
| `.env.example` | Modelo de configuração **sem** valores reais |

---

## 🚫 O que **nunca** vai para o repositório

- Dados pessoais reais (nomes, CPF, prontuários, endereços de pessoas atendidas)
- Senhas, tokens, chaves de API ou certificados
- Arquivos `.env` com valores reais
- Bancos de dados, backups ou planilhas com informação sensível

> Em caso de vazamento acidental, **troque o segredo imediatamente** (não basta apagar o commit — o histórico guarda tudo).

---

## 🌱 Como apoiar

Você pode contribuir com **código**, **documentação**, **tradução**, **design** ou **divulgação**. Abra uma *issue*, mande um *pull request* ou fale com a gente. Toda ajuda fortalece a rede de apoio a quem mais precisa em Roraima.

---

## 📫 Contato

- ✉️ **E-mail:** adsocial.projetoacdg@gmail.com
- 📞 **Telefone:** (95) 98123-8294
- 📍 **Endereço:** Av. Benjamin Constant, 2042 — Centro, Boa Vista/RR, 69301-072
- 📷 **Instagram:** [@rarosboavista](https://instagram.com/rarosboavista)
- 🌐 **Site:** [rarosboavista.com.br](https://www.rarosboavista.com.br/)

---

<div align="center">

**CESASMAF** · Centro de Serviço e Assistência Social Maria Fernandes
*OSC ativa desde 1985 · Boa Vista, Roraima, Brasil*

Feito com 💚 pela rede **Raros Boa Vista** · **ACDG Brasil**

</div>
