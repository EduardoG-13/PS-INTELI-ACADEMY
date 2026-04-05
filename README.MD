# Resumo Semanal de Notícias e Projetos de IA (n8n + IA + Telegram)

## Descrição do Projeto

Este projeto consiste em um sistema automatizado de curadoria de notícias e projetos de Inteligência Artificial utilizando n8n.

A solução integra múltiplas fontes de dados, aplica modelos de IA para avaliação de relevância e geração de resumos, e entrega um relatório semanal estruturado via Telegram, incluindo análise de tendências.

---

## Objetivo

Desenvolver um sistema capaz de:

- Coletar notícias e projetos recentes sobre Inteligência Artificial  
- Avaliar automaticamente a relevância das informações  
- Classificar conteúdos por categoria  
- Gerar resumos curtos e objetivos  
- Produzir uma análise semanal de tendências  
- Enviar tudo automaticamente para o Telegram  
- Operar sem intervenção manual  

---

## Tecnologias Utilizadas

- n8n (self-hosted) — automação de workflows  
- Google Gemini API — análise e geração de texto  
- Telegram Bot API — envio de mensagens  
- RSS Feeds — coleta de dados  
- JavaScript — tratamento e manipulação de dados  

---

## Fontes de Dados

O sistema utiliza múltiplas fontes confiáveis de tecnologia e IA:

- https://www.artificialintelligence-news.com/feed/  
- https://techcrunch.com/feed/  
- https://venturebeat.com/feed/  
- https://www.thenextweb.com/feed/  
- https://huggingface.co/blog/feed.xml  
- https://openai.com/blog/rss.xml  
- https://deepmind.google/blog/rss.xml  

---

## Funcionamento do Sistema

### 1. Disparo automático

O workflow é executado automaticamente:

- Segunda-feira às 07:00 (execução semanal)

---

### 2. Coleta de notícias

As notícias são obtidas via RSS de múltiplas fontes especializadas em IA e tecnologia.

---

### 3. Limitação de dados

O sistema aplica limites por fonte para controlar o volume de dados e otimizar o processamento, garantindo desempenho e qualidade na curadoria.

---

### 4. Análise com Inteligência Artificial

Cada notícia é enviada para um modelo de IA que retorna:

- tipo (notícia ou projeto)
- relevância (0 a 10)  
- categoria  
- justificativa  
- título reescrito  

---

### 5. Tratamento dos dados

Um node de código realiza:

- Conversão da resposta da IA (string → JSON)  
- Tratamento de erros  
- Padronização dos campos  

---

### 6. Filtro de relevância

Apenas notícias com relevância maior ou igual a 8 são mantidas.

---

### 7. Seleção final

O sistema seleciona as 3 notícias mais relevantes para envio.

---

### 8. Geração do resumo

A IA gera um resumo com as seguintes regras:

- Texto em português  
- Máximo de 3 linhas  
- Objetivo e direto  
- Sem inclusão de links  

---

### 9. Montagem da mensagem

Um node JavaScript adiciona:

- Link da notícia  
- Fonte identificada automaticamente  

---

### 10. Envio para Telegram

As notícias são enviadas via Telegram com formatação HTML, permitindo links clicáveis.

---

### 11. Análise semanal de tendências

O sistema também gera automaticamente uma análise com base nas notícias coletadas.

Essa análise inclui:

- Principal tendência observada  
- Explicação objetiva do cenário  
- Insight ou oportunidade para estudantes e profissionais  

---

## Estrutura do Workflow

![alt text](./assets/image.png)
---

## Diferenciais do Projeto

- Curadoria automatizada com IA  
- Classificação por relevância e categoria  
- Integração com múltiplas fontes globais  
- Resumo otimizado para Telegram  
- Geração automática de análise de tendências  
- Execução totalmente automatizada  
- Arquitetura escalável  

---

## Como Executar

### Pré-requisitos

- n8n instalado (self-hosted)  
- Chave de API do Google Gemini  
- Bot do Telegram configurado  

---

### Passos

1. Importar o workflow no n8n  
2. Configurar as credenciais (Gemini + Telegram)  
3. Ativar o workflow  
4. Aguardar a execução automática semanal  

---

## Problemas Encontrados e Soluções

### Perda de link após IA

Problema:  
O link original da notícia não era mantido após o processamento.

Solução:  
Recuperação do link diretamente do node anterior ao processamento.

---

### Erro de parsing JSON

Problema:  
A IA retornava texto com formatação inválida.

Solução:  
Limpeza da string e uso de try/catch para evitar falhas.

---

### Conexão incorreta no fluxo

Problema:  
A análise estava recebendo dados do Telegram em vez das notícias.

Solução:  
Correção da origem dos dados para o node correto.

---

## Possíveis Melhorias

- Dashboard visual com métricas e categorias  
- Envio por e-mail ou Slack  
- Personalização por usuário  
- Análise de tendências mais avançada  
- Geração de gráficos automáticos  

---

## Conclusão

O projeto demonstra a aplicação prática de automação com n8n integrada a Inteligência Artificial, criando um sistema eficiente de curadoria de conteúdo.

A solução resolve o problema da sobrecarga informacional ao transformar diversas fontes dispersas em um resumo semanal estruturado, enriquecido com análise estratégica e insights relevantes.