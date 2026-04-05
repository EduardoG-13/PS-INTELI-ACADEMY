# Bot de Notícias Automatizado (n8n + IA + Telegram)

## Descrição do Projeto

Este projeto consiste em uma automação desenvolvida com n8n que coleta, analisa e envia notícias automaticamente para o Telegram.

A solução integra fontes de notícias via RSS com modelos de Inteligência Artificial (Google Gemini), responsáveis por avaliar a relevância das notícias e gerar resumos objetivos. O sistema seleciona apenas as informações mais importantes e as entrega de forma estruturada ao usuário.

---

## Objetivo

O objetivo do projeto é desenvolver um sistema automatizado capaz de:

- Coletar notícias atualizadas de fontes confiáveis  
- Avaliar a relevância utilizando Inteligência Artificial  
- Gerar resumos claros e concisos  
- Enviar automaticamente as informações para o Telegram  
- Operar em horários programados sem intervenção manual  

---

## Tecnologias Utilizadas

- n8n (self-hosted) — automação de workflows  
- Google Gemini API — análise e geração de texto  
- Telegram Bot API — envio de mensagens  
- RSS Feed (Google News) — fonte de dados  
- JavaScript — tratamento e manipulação de dados  

---

## Funcionamento do Sistema

### 1. Disparo automático

O workflow é executado automaticamente em dois horários:

- 06:00 — notícias sobre São Paulo  
- 20:00 — notícias sobre Inteligência Artificial  

---

### 2. Coleta de notícias

As notícias são obtidas a partir de feeds RSS do Google News:

- São Paulo:  
  https://news.google.com/rss/search?q=sao+paulo+noticias  

- Inteligência Artificial:  
  https://news.google.com/rss/search?q=inteligencia+artificial  

---

### 3. Limitação de dados

Para otimizar o processamento, são selecionadas até 15 notícias por execução.

---

### 4. Análise com Inteligência Artificial

Cada notícia é enviada para um modelo de IA que retorna uma estrutura em JSON contendo:

- relevância (0 a 10)  
- categoria  
- justificativa  
- título reescrito  

A avaliação considera o impacto prático da notícia no contexto definido (cidade ou tecnologia).

---

### 5. Tratamento dos dados

Um node de código realiza:

- Conversão da resposta da IA (string para JSON)  
- Tratamento de possíveis erros  
- Criação do campo numérico de relevância  

---

### 6. Filtro de relevância

São mantidas apenas notícias com relevância maior ou igual a 8.

---

### 7. Redução final

Após o filtro, apenas 3 notícias são selecionadas para envio.

---

### 8. Geração do resumo

A IA gera um resumo com as seguintes regras:

- Texto em português  
- Máximo de 3 linhas  
- Conteúdo objetivo e direto  
- Sem inclusão de links  

---

### 9. Montagem da mensagem

Um node JavaScript combina:

- O resumo gerado  
- O link original da notícia  

---

### 10. Envio para Telegram

As mensagens são enviadas via Telegram Bot API, utilizando formatação HTML para permitir links clicáveis.

---

## Problemas Encontrados e Soluções

### Erro de expressão inválida

Problema:  
Erro causado por referência incorreta entre nodes no workflow.

Causa:  
Uso de um nome de node inexistente no contexto da execução.

Solução:  
Correção do nome do node referenciado no código JavaScript para garantir consistência no fluxo.

---

### Perda de link após processamento

Problema:  
O link original da notícia não era mantido após passar pelos nodes de IA.

Solução:  
Recuperação do link a partir do node anterior no fluxo utilizando referência direta.

---

## Estrutura do Workflow

O fluxo geral do sistema segue a seguinte lógica:

Trigger → RSS → Limit → IA (análise de relevância)  
→ Code (tratamento JSON)  
→ IF (filtro de relevância)  
→ Limit (redução para 3 notícias)  
→ IA (geração de resumo)  
→ Code (montagem da mensagem)  
→ Telegram  

---

## Como Executar

### Pré-requisitos

- Instalação do n8n (self-hosted)  
- Chave de API do Google Gemini  
- Bot do Telegram configurado  

---

### Passos

1. Importar o workflow no n8n  
2. Configurar as credenciais necessárias  
3. Ativar o workflow  
4. Aguardar a execução automática nos horários definidos  

---

## Possíveis Melhorias

- Inclusão de mais categorias de notícias  
- Implementação de personalização por usuário  
- Criação de um painel de monitoramento  
- Envio em tempo real baseado em eventos  
- Aprimoramento da análise de relevância  

---

## Conclusão

O projeto demonstra a aplicação prática da integração entre automação, APIs e Inteligência Artificial para criação de um sistema funcional de curadoria de informações. A solução é escalável e pode ser adaptada para diferentes contextos e necessidades.