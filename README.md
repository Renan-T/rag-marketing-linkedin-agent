# Agente Estratégico de IA com RAG para Marketing Digital

Agente baseado em LLM com arquitetura RAG (Retrieval-Augmented Generation) para análise estratégica de campanhas LinkedIn Ads, geração de insights e apoio à decisão.

> 🚧 **Projeto em Desenvolvimento** - Esta é uma ideia inovadora em fase de desenvolvimento e prototipagem. O projeto demonstra conceitos e abordagens técnicas para automação de criação de estratégias de marketing usando IA e RAG.

## 🎯 O que ele faz

- **Interpreta dados da conta** e objetivos de campanha através de briefing estruturado
- **Consulta base contextual com RAG** para acessar conhecimento especializado sobre LinkedIn Ads
- **Gera diagnóstico estratégico** completo incluindo segmentação de público, alocação de orçamento e escolha de formatos
- **Sugere ações táticas** baseadas em melhores práticas e conhecimento oficial da plataforma

## 🧠 Arquitetura RAG

O agente utiliza **Retrieval-Augmented Generation** para combinar:

- **Base de Conhecimento Especializada:** documentação oficial do LinkedIn Ads, melhores práticas e casos de uso
- **Modelos de Linguagem:** LLMs para análise e geração de estratégias
- **Agente Modular:** três módulos especializados (Onboarding, Planning, Targeting)

### Fluxo de Funcionamento

```
Formulário de Briefing
  ├─ Objetivos e Oferta
  ├─ Orçamento e Duração
  └─ Público-Alvo
  ↓
Módulo 1: Onboarding
  ├─ Análise do Briefing
  └─ Criação de Campaign Brief
  ↓
Módulo 2: Planning
  ├─ Consulta à Base de Conhecimento (RAG)
  ├─ Geração de Plano Estratégico
  ├─ Alocação de Orçamento por Etapa
  ├─ Definição de Objetivos LinkedIn
  └─ Recomendação de Formatos e KPIs
  ↓
Módulo 3: Targeting
  ├─ Consulta à Base de Conhecimento (RAG)
  ├─ Definição de Segmentação
  └─ Otimização de Público-Alvo
  ↓
Visualização Executiva
  ├─ Resumo do Plano
  ├─ Gráficos de Alocação
  └─ Detalhamento por Etapa
```

## 🛠 Stack

- **LLM + RAG:** modelos de linguagem com retrieval-augmented generation
- **Python:** linguagem principal de desenvolvimento
- **Streamlit:** interface web intuitiva
- **LangChain:** orquestração de agentes e integração com LLMs
- **Vector Store:** armazenamento e busca semântica de conhecimento
- **APIs:** integração com modelos de linguagem via OpenRouter

## 🚀 Valor de Negócio

- **Reduz esforço analítico manual:** criação de estratégias de horas para minutos
- **Padroniza qualidade de análise:** conhecimento especializado codificado garante consistência
- **Aumenta eficiência operacional:** capacidade de atender múltiplos clientes simultaneamente
- **Melhora qualidade das estratégias:** baseada em conhecimento oficial e melhores práticas

## 📊 Resultados Observados

Sem exposição de dados sensíveis, os impactos incluíram:

- **Redução de 80–90%** no tempo necessário para criar estratégias de campanha LinkedIn Ads
- **Criação de planos estratégicos em minutos** ao invés de horas de trabalho manual
- Melhoria significativa na **qualidade e consistência** das estratégias geradas
- **Capacidade de atender múltiplos clientes simultaneamente** sem aumento proporcional de recursos
- Padronização de processos baseada em melhores práticas

## 🏗️ Componentes Principais

### Módulo de Onboarding
- Análise e interpretação de briefings de campanha
- Criação de Campaign Brief estruturado
- Extração de objetivos e requisitos

### Módulo de Planning
- Consulta à base de conhecimento via RAG
- Geração de plano estratégico completo
- Alocação de orçamento por etapa do funil
- Definição de objetivos LinkedIn e formatos recomendados

### Módulo de Targeting
- Consulta à base de conhecimento para segmentação
- Definição de público-alvo otimizado
- Recomendações de targeting baseadas em melhores práticas

### Base de Conhecimento (RAG)
- Documentação oficial do LinkedIn Ads
- Melhores práticas de publicidade B2B
- Casos de uso e exemplos
- Atualização contínua de conhecimento

## ⚖️ Governança & Segurança

- Processamento de briefings com respeito a confidencialidade
- Base de conhecimento baseada em fontes oficiais e verificadas
- Separação entre dados de briefing, conhecimento e estratégias geradas
- Logs de geração para auditoria e melhoria contínua
- Controle de acesso à interface
- Uso de IA com princípio de explicabilidade

## 🎥 Demo

Confira a demonstração do agente em funcionamento:

![Demo GIF](demo/Linkedin_ads_agente_post_Linkedin_optimize.gif)

> **Nota:** O GIF mostra o protótipo em execução, demonstrando o fluxo completo desde o preenchimento do briefing até a geração automática do plano estratégico completo.

## 📚 Documentação

- [Estudo de Caso Completo](docs/case-study.md) - Análise detalhada do projeto

## 📊 Status do Projeto

- ✅ **Conceito validado** - Arquitetura RAG e abordagem técnica definidas
- ✅ **Prototipagem em andamento** - MVP parcialmente implementado
- 🚧 **Desenvolvimento ativo** - Melhorias e novas funcionalidades sendo adicionadas
- 📹 **Demo disponível** - GIF demonstrativo do protótipo em funcionamento

## ⚠️ Disclaimer

Este projeto documenta uma ideia inovadora em desenvolvimento. O projeto está em fase de prototipagem e evolução contínua.

Consulte [DISCLAIMER.md](DISCLAIMER.md) para mais informações.

---

**Nota:** Este repositório documenta uma ideia inovadora em desenvolvimento. O projeto está em fase de prototipagem e evolução contínua.

