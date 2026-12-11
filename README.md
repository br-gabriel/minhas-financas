<p align="center">
  <img src="assets/cover.png" width="100%" alt="Painel principal do Minhas Finanças (valores ocultos)" />
</p>

<h1 align="center">Minhas Finanças</h1>

<p align="center">Controle financeiro pessoal na nuvem, com <b>Open Finance</b>: saldos, extratos e faturas dos bancos importados automaticamente, metas e investimentos em um só painel.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-Postgres_+_Auth-3FCF8E?logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel-deploy-000000?logo=vercel" />
</p>

> 🔒 O código-fonte é privado. Este repositório apresenta o projeto: o que ele faz, como foi construído e as decisões técnicas por trás dele. O print acima usa o modo de privacidade do próprio app, que oculta os valores.

---

## 💡 Sobre o projeto

Nasceu para substituir as planilhas de controle de gastos. O app reúne em um painel mensal tudo o que entra e sai: contas bancárias, cartões de crédito, compras parceladas, metas de economia e investimentos. Com o Open Finance, os dados chegam dos bancos sem digitação.

## ✨ Funcionalidades

- 📊 **Painel mensal**: ganhos, gastos, saldo líquido e taxa de economia, com navegação entre meses
- 🏦 **Open Finance (Pluggy)**: conexão com os bancos para importar saldos, extratos, faturas de cartão e aplicações (Cofrinhos/Caixinhas, CDBs, fundos), com sincronização sob demanda
- 💳 **Cartões de crédito**: faturas por mês e por cartão, etiquetas por compra e status pago/a pagar
- 📥 **Importação de fatura** por planilha (`.csv` / `.xlsx`), que substitui a importação anterior do mesmo mês para não duplicar compras e trata estornos
- 🔁 **Lançamentos recorrentes e parcelados**, com controle da parcela atual (ex.: 3/12)
- 🏷️ **Categorias personalizáveis** com mapeamento automático das transações importadas
- 📈 **Gráficos** de distribuição de gastos e detalhamento por categoria
- 🎯 **Metas pessoais** com imagem de inspiração e tags
- 💹 **Investimentos**: carteiras de renda fixa com rendimento calculado pelo **CDI diário** (só em dias úteis), ligadas às aplicações do Open Finance
- 🙈 **Modo de privacidade** que oculta todos os valores com um clique
- 🌗 **Tema claro e escuro**

## 🛠️ Stack

| Camada | Tecnologias |
| --- | --- |
| Front-end | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Lucide |
| Back-end | Route Handlers do Next.js, proxy de proteção de rotas |
| Banco e autenticação | Supabase (Postgres + Auth) com login social pelo GitHub (OAuth) |
| Integrações | Pluggy (Open Finance), SheetJS (leitura de planilhas) |
| Deploy | Vercel (deploy contínuo a cada push na `main`) |

## 🏛️ Arquitetura e segurança

- **Row Level Security (RLS)** no Postgres: cada usuário só enxerga os próprios dados, garantido pelo banco e não apenas pela aplicação
- **Credenciais sensíveis só no servidor**: as chaves da Pluggy e do Supabase com privilégios nunca chegam ao navegador
- **Acesso ao Open Finance restrito** por lista de usuários, respeitando os termos do plano de uso pessoal da Pluggy
- **Migrações SQL versionadas** para evoluir o schema sem perder dados
- **Custo zero de infraestrutura**: planos gratuitos do Supabase, da Vercel e do OAuth do GitHub

---

<p align="center">Desenvolvido por <a href="https://github.com/br-gabriel">Gabriel</a></p>
