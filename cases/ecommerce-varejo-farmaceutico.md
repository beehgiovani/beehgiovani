# Case técnico — E-commerce e gestão multicanal para varejo farmacêutico

**Backend e integrações | React · TypeScript · PostgreSQL · Supabase · REST**

Projeto de desenvolvimento web e integração de sistemas, com vitrine digital, painel administrativo e apoio aos fluxos de comércio. Esta versão do case descreve a arquitetura em nível conceitual, as decisões técnicas e os resultados de engenharia. Identidade comercial, código-fonte, dados reais e detalhes de produção permanecem privados.

## 1. Problema

Uma operação de varejo com loja física e e-commerce precisa manter o cadastro de produtos consistente sem misturar as regras comerciais de cada canal. Preço, promoções, disponibilidade e publicação podem variar, enquanto a identidade do item (SKU, EAN e apresentação) deve permanecer coerente. O painel também precisa limitar o que cada operador pode consultar ou alterar.

Meu trabalho envolveu organizar esse domínio, desenvolver a interface e os serviços que sustentam as operações, além de evoluir as integrações e a validação dos fluxos.

## 2. Arquitetura conceitual

```mermaid
flowchart LR
    C[Cliente] --> V[Vitrine web · React]
    E[Equipe] --> A[Painel administrativo · React]
    V --> S[Serviços e regras de negócio]
    A --> S
    S --> D[(PostgreSQL · Supabase)]
    S --> I[Adaptadores de integração]
    I --> ERP[ERP / catálogo]
    I --> PAG[Serviço de pagamentos]
    I --> F[Serviço de logística]
    T[Testes automatizados e QA] -.-> V
    T -.-> A
    T -.-> S
```

*Diagrama simplificado, sem representar endereços, configurações, permissões específicas ou detalhes internos da operação original.*

| Camada | Tecnologia | Responsabilidade |
| --- | --- | --- |
| Vitrine e administração | React, TypeScript | Catálogo, navegação, painel e formulários |
| Persistência | PostgreSQL / Supabase | Modelagem relacional, integridade e políticas de acesso |
| Serviços | APIs REST e funções de backend | Regras de negócio e integrações isoladas da interface |
| Integrações | Adaptadores de serviços externos | Sincronização, preparação de pagamentos e logística |
| Qualidade | Testes automatizados e verificações no navegador | Regressões, isolamento por canal e fluxos críticos |

## 3. Desafios e decisões de engenharia

### Catálogo compartilhado, ofertas independentes

Separei os atributos de identificação e apresentação do produto das informações comerciais de cada canal. Isso permite manter uma única referência de cadastro enquanto cada canal controla suas próprias ofertas, preços e regras de exibição.

Tratei embalagens, kits e produtos unitários como apresentações que exigem validação própria. Evitei presumir equivalência apenas pelo código de barras: duplicidades, ausência de identificador e diferenças de composição precisam ser tratadas explicitamente.

### Permissões e separação de responsabilidades

Além de organizar o painel por área de trabalho, a arquitetura utiliza políticas de acesso na camada de dados e validações nos serviços. A interface não é a única barreira de autorização. O objetivo é separar as responsabilidades administrativas e evitar alterações cruzadas entre canais.

### Integrações e checkout

Os serviços externos foram organizados por responsabilidade (catálogo, pagamento e logística), em vez de incorporar toda a lógica aos componentes visuais. O fluxo de compra considera a região de atendimento, as informações de entrega e a disponibilidade dos serviços integrados.

A implementação e a configuração de uma integração são etapas distintas da homologação. Fluxos que dependiam de serviços externos foram mantidos em preparação ou validação quando necessário; não trato um checkout preparado como comprovação de uma transação real.

### Manutenibilidade

Reorganizei responsabilidades de componentes e formulários, isolando regras de domínio e reduzindo a dependência de telas extensas. Consultas e projeções de catálogo também foram refinadas para evitar carregar dados desnecessários. As mudanças foram acompanhadas por versionamento e testes.

## 4. Resultados de engenharia

| Entrega | Resultado |
| --- | --- |
| Gestão multicanal | Cadastro compartilhado e regras comerciais independentes para dois canais. |
| Administração | Fluxos organizados por área, com separação de responsabilidades e validações de acesso. |
| Catálogo | Modelagem de produtos, kits e apresentações com validação de identificadores e regras de publicação. |
| Integrações | Adaptação de serviços externos em fronteiras próprias, com distinção entre configuração, teste e homologação. |
| Qualidade | Testes de regras de catálogo, isolamento de canais, promoções, permissões e cenários de checkout; verificações de navegação e responsividade. |
| Evolução do código | Extração de regras de formulários e componentes, índices e refinamento de consultas. |

Esses resultados dizem respeito às entregas e verificações de desenvolvimento registradas no projeto. Não são métricas de receita, desempenho comercial ou garantia de disponibilidade atual do sistema. Não divulgo dados de clientes, volumes de venda ou indicadores internos.

## 5. O que aprendi

- Modelar o domínio antes de implementar a interface evita duplicações e ambiguidades.
- Integrações precisam ter estados e responsabilidades claras, independentemente da tela que as utiliza.
- Restringir ações no frontend não substitui a autorização no backend e na persistência.
- Testes de regressão, revisão de código e documentação são essenciais para evoluir uma aplicação sem quebrar fluxos existentes. Ferramentas de desenvolvimento assistido por IA integram meu fluxo de trabalho como apoio, com análise crítica e validação técnica das entregas.

---

**Bruno Giovani Pereira** · [Portfólio](https://brunodevs.com/) · [GitHub](https://github.com/beehgiovani) · [LinkedIn](https://www.linkedin.com/in/beehgiovani/)

*Case de portfólio anonimizado. O código do projeto original não é disponibilizado publicamente.*
