# Template História de Usuário

# 📋 \[Código da HU\] - \[Título da História de Usuário\]

## 📊 Controle de Versão e Status

> 💡 *Dica Confluence: Use o elemento *`/status`* para colorir as tags de status abaixo de acordo com o andamento real.*

|  |  |  |  |
| --- | --- | --- | --- |
| **Controle de Alterações do documento preenchido** |  |  |  |
| **Data** | **Autor** | **Descrição da Alteração** | **Versão** |
| `[DD/MM/AAAA]` | `[Seu Nome]` | Criação inicial do documento de especificação | v1.0 |
| `[DD/MM/AAAA]` | `[Nome]` | `[Descrever alterações feitas, se houver]` | v1.1 |

### 🏷️Metadados e Situação Atual

|  |  |
| --- | --- |
| **Atributo** | **Status / Valor** |
| **Situação do Documento** | `(🟢 CONCLUÍDO / 🟡 EM REVISÃO / 🔴 EM RASCUNHO)` |
| **Aprovação do Product Owner** | `(🟡 AGUARDANDO / 🟢 APROVADO)` |
| **Situação do Desenvolvimento** | `(🔴 NÃO INICIADO / 🟡 EM ANDAMENTO / 🟢 CONCLUÍDO)` |
| **Release Target** | `[Versão da Release ou Sprint]` |
| **Squad Responsável** | `[Nome da Squad]` |

## 🎯 Contexto e Direcionamento

### Objetivos

- **O que estamos tentando resolver?** `[Descreva de forma clara o objetivo principal desta funcionalidade/urgência].`
- **Qual é o valor gerado?** `[Ex: Ganhar tempo precioso].`

### Premissas

- `[Premissa 1: Ex: Exigir o preenchimento de todos os campos].`
- `[Premissa 2: O sistema deve ser extremamente leve e rápido de operar em situações de alta demanda].`

### Pré-condições

1. `[Pré-condição 1: O usuário precisa estar autenticado no sistema com perfil de Atendente].`
2. `[Pré-condição 2: A tela de novo pedido precisa estar aberta].`

## 📖 Estória de Usuário (User Story)

|  |  |
| --- | --- |
| **COMO** | `[perfil do usuário/persona]` |
| **EU QUERO** | `[ação/funcionalidade desejada]` |
| **PARA QUE** | `[benefício/valor de negócio]` |

## ⚙️ Critérios de Aceitação e Cenários de Teste

> 💡 *Abaixo estão estruturados os blocos para cada Critério de Aceitação no formato BDD (Behavior-Driven Development / Gherkin).*

| ### CRITÉRIO #01 - \[Nome do Critério - Ex: Envio Rápido\] |  |
| --- | --- |
| **DADO QUE** | `[contexto inicial]` |
| **QUANDO** | `[ação disparada pelo usuário]` |
| **ENTÃO** | `[resultado esperado do sistema]` |
| #### 📋 Requisito Associado  #### 🔧 Especificação Técnica / Comportamental 1. `[Passo de Especificação 1: ].` 2. `[Passo de Especificação 2: ].` 3. `[Passo de Especificação 3: ].`  #### 🧪 Roteiro de Testes Automatizados / Manuais - \[ \] **Caso de Teste 1:** . - \[ \] **Caso de Teste 2:** . - \[ \] **Caso de Teste 3:** . |  |

## 🔌 Informações Técnicas e Arquivos

### 🛠️ Arquitetura e Integrações Envolvidas

> 💡 *Descreva quais microsserviços, endpoints de API, tabelas ou sistemas de terceiros serão acionados nesta HU.*

- **APIs Envolvidas:**
    - `POST /v1/entregas/parcial` (Criação rápida com dados mínimos)
    - `PATCH /v1/entregas/{id}/complementos` (Atualização de dados)
- **Serviços de Push:** WebSocket ou Firebase Cloud Messaging para ...

### 🎨 Protótipos (Figma / Mockups)

> 💡 *Adicione os links ou incorpore o widget do Figma diretamente nesta seção utilizando o comando *`/figma`* no Confluence.*

- 🖼️ [Link para o Protótipo de Alta Fidelidade no Figma - Fluxo](https://figma.com/...)
- 📄 [Link para o Fluxograma do Processo de Atendimento](https://lucid.app/...)
