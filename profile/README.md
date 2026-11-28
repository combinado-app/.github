<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/combinado-app/.github/main/assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/combinado-app/.github/main/assets/hero-light.svg" />
  <img alt="Combinado — Dinheiro a dois, do jeito que vocês combinaram." src="https://raw.githubusercontent.com/combinado-app/.github/main/assets/hero-dark.svg" width="100%" />
</picture>

<br />

[![O Produto](https://img.shields.io/badge/💬_O_Produto-E2725B?style=flat-square)](#como-funciona)
[![Tech for Tech](https://img.shields.io/badge/⚡_Tech_for_Tech-1F4D45?style=flat-square)](#tech-for-tech)
[![Engenharia + IA](https://img.shields.io/badge/🤖_Spec--Driven_+_IA-2C6A5F?style=flat-square)](#spec-driven)
[![Privacidade](https://img.shields.io/badge/🔒_Privacidade_&_LGPD-B8862D?style=flat-square)](#privacidade)
[![Contato](https://img.shields.io/badge/👤_Criador-1C2422?style=flat-square)](#contato)
[![English](https://img.shields.io/badge/🇬🇧_English_Version-5E6B67?style=flat-square)](#english)

</div>

---

<a id="como-funciona"></a>

## 💬 Dinheiro a dois, sem planilha e sem atrito

Casais que dividem a vida — mas não querem (ou ainda não podem) juntar contas bancárias — acabam controlando tudo em planilha ou de cabeça. A divisão "meio a meio" raramente é justa quando as rendas são diferentes, e a conversa sobre quem deve quanto costuma gerar desgaste.

O **Combinado** nasceu para fazer a conta justa em segundo plano e devolver leveza à conversa:

<p align="center">
  <a href="#exemplo-real"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/combinado-app/.github/main/assets/card-product-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/combinado-app/.github/main/assets/card-product-light.svg" /><img alt="Conta Justa e Sem Atrito — Combinado" src="https://raw.githubusercontent.com/combinado-app/.github/main/assets/card-product-dark.svg" width="424" /></picture></a>&nbsp;&nbsp;<a href="#tech-for-tech"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/combinado-app/.github/main/assets/card-arch-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/combinado-app/.github/main/assets/card-arch-light.svg" /><img alt="Engenharia Spec-Driven e Serverless — Combinado" src="https://raw.githubusercontent.com/combinado-app/.github/main/assets/card-arch-dark.svg" width="424" /></picture></a>
</p>

<a id="exemplo-real"></a>

<details open>
<summary><b>💡 Como funciona na prática (com exemplo real de divisão proporcional)</b></summary>

<br />

1. **Combinam a regra:** proporcional à renda (padrão), meio a meio, porcentagem personalizada ou 100% de uma pessoa — com exceções por categoria ou despesa avulsa.
2. **Lançam em 3 toques:** quem pagou registra valor e categoria (com foto de comprovante opcional); o outro celular recebe a atualização ao vivo.
3. **Acompanham saldo & dinheiro livre:** o app mostra *"Para ficarem quites: R\$ X"* (ou *"Vocês estão quites"*), enquanto cada um vê apenas o próprio **dinheiro livre** (renda − sua parte nas despesas − aportes em metas).
4. **Fecham o mês sem ruído:** resumo neutro (*Nosso mês em 1 minuto*, sem ranking de quem gastou mais), acerto claro com pagamento feito por fora e histórico fechado imutável.

> **Exemplo ilustrativo — Proporção 60% / 40%:**  
> Em uma despesa de **R\$ 320,00** no mercado, o app divide automaticamente em **R\$ 192,00 (60%)** e **R\$ 128,00 (40%)** — com arredondamento justo em centavos e atualização instantânea do saldo e das metas do casal.

</details>

---

<a id="tech-for-tech"></a>

## ⚡ Tech for Tech — Arquitetura enxuta, limpa e serverless

O **Combinado** foi arquitetado para rodar com **custo praticamente zero em baixa escala e crescimento linear**, mantendo o núcleo de regras de negócio 100% desacoplado de nuvem e frameworks:

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/combinado-app/.github/main/assets/flow-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/combinado-app/.github/main/assets/flow-light.svg" />
    <img alt="Arquitetura Tech for Tech — Combinado" src="https://raw.githubusercontent.com/combinado-app/.github/main/assets/flow-dark.svg" width="100%" />
  </picture>
</div>

<details open>
<summary><b>🏛️ Pilares de Engenharia &amp; Nuvem AWS</b></summary>

<br />

- **Arquitetura Hexagonal (Ports & Adapters):** todas as regras de dinheiro — divisão proporcional, arredondamento exato em centavos, acerto, fechamento imutável e metas — vivem em **Java puro**, testáveis sem depender da AWS.
- **Backend Java + Spring Boot Serverless:** aplicação Spring portável executando sob demanda na **AWS** (*scale-to-zero*), pronta para evoluir para containers no futuro sem reescrever o domínio.
- **Infraestrutura como Código & Eventos:** peças compartilhadas, banco gerenciado, autenticação sem senha, lembretes agendados, tempo real entre celulares e observabilidade provisionados via IaC com repositórios separados por domínio (`infra`, `api`, `web` e `documentation-context`).
- **PWA Offline-First:** aplicativo web instalável (**React + TypeScript**) com suporte a fila offline, sincronização ao vivo, Web Push configurável e sistema de design próprio exportado via tokens do Figma.

</details>

<a id="spec-driven"></a>

<details>
<summary><b>🤖 Spec-Driven Development &amp; Engenharia Assistida por IA</b></summary>

<br />

Além de produto, o **Combinado** é um laboratório real de **engenharia orientada a especificações e assistida por IA**:

- **Contexto como fonte da verdade:** decisões arquiteturais registradas em **ADRs**, contratos explícitos de API (**OpenAPI**), vetores de teste de divisão monetária e tokens de design versionados antes do código.
- **Direção e revisão humana rigorosa:** arquitetura, contratos, segurança, experiência no celular e critérios de aceite permanecem sob decisão e revisão humana em cada etapa.
- **Qualidade travada por testes:** testes unitários e de propriedade no domínio financeiro, testes de jornada ponta a ponta simulando **dois usuários no mesmo espaço** e CI/CD automatizado.

</details>

<a id="privacidade"></a>

<details>
<summary><b>🔒 Privacidade, LGPD &amp; Decisões de Produto</b></summary>

<br />

- **Sem anúncios e sem venda de dados:** o modelo de negócio é direto, transparente e focado em confiança.
- **Privacidade dentro do casal:** o **dinheiro livre** é visível apenas para a própria pessoa, e existe a opção de exibir somente a proporção acordada sem expor a renda individual na tela principal.
- **Zero custódia bancária na V1:** o app organiza, calcula e confirma o acerto; a transferência financeira continua sendo feita por fora, no banco de preferência de cada pessoa.
- **Controle total (LGPD):** exportação completa em planilha (CSV) e exclusão definitiva de conta e dados a qualquer momento.

</details>

<details>
<summary><b>🗺️ Status do Projeto (Rumo ao Beta Fechado)</b></summary>

<br />

| Frente | Estado |
| :--- | :--- |
| **Fundação Cloud, CI/CD & Contratos** | ✅ Concluída |
| **API Núcleo (Espaço, Rendas, Regras, Despesas & Saldo)** | ✅ Concluída com testes de jornada |
| **Fechamento Imutável, Acerto, Metas & Contas Fixas** | 🚧 Em andamento |
| **Design System & Telas (Tokens + Protótipo)** | 🚧 Em andamento |
| **Tempo Real, Push & PWA Offline-First (Beta Fechado)** | 🔜 Próximas fases |

</details>

---

<a id="contato"></a>

## 👤 Criador & Contato

Projeto idealizado e arquitetado por **Gabriel Pinto**. Quer trocar ideia sobre arquitetura hexagonal, Java/Spring serverless na AWS ou engenharia assistida por IA?

<p align="center">
  <a href="https://www.linkedin.com/in/gabrielpintoo/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/combinado-app/.github/main/assets/contact-linkedin-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/combinado-app/.github/main/assets/contact-linkedin-light.svg" /><img alt="Gabriel Pinto — LinkedIn" src="https://raw.githubusercontent.com/combinado-app/.github/main/assets/contact-linkedin-dark.svg" width="424" /></picture></a>&nbsp;&nbsp;<a href="https://github.com/Gaalfp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/combinado-app/.github/main/assets/contact-github-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/combinado-app/.github/main/assets/contact-github-light.svg" /><img alt="Gabriel Pinto — GitHub" src="https://raw.githubusercontent.com/combinado-app/.github/main/assets/contact-github-dark.svg" width="424" /></picture></a>
</p>

---

<a id="english"></a>

## 🌐 English Version

<details>
<summary><b>🇬🇧 Click here to read about Combinado in English</b></summary>

<br />

### Combinado — Shared Finances for Couples, Your Way

**Combinado** helps couples who share expenses without merging bank accounts replace spreadsheets and friction with fair, transparent math:

- **Fair splitting:** income-proportional rules by default (plus 50/50, custom percentages, or 100% overrides per category or expense).
- **3-tap logging & live balance:** instant sync across both phones, private *free-to-spend* budget per person, shared goals, and neutral immutable monthly closing.
- **Tech for Tech:** built with **Hexagonal Architecture** (pure Java domain + Spring Boot running serverless on **AWS**), event-driven real-time sync, **Offline-First React/TypeScript PWA**, and **Spec-Driven AI-assisted engineering** (OpenAPI contracts, ADRs, design tokens, and strict human review).
- **Privacy first:** no ads, no data brokering, full CSV export and account deletion (LGPD).
- **Created by:** [Gabriel Pinto](https://www.linkedin.com/in/gabrielpintoo/) ([github.com/Gaalfp](https://github.com/Gaalfp))

</details>
