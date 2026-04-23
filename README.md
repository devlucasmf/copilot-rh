# Gemini Email Automator 📧🤖

Este projeto consiste em uma automação inteligente de e-mails utilizando **n8n**, **Google Gemini AI** e **Gmail**. O sistema monitora sua caixa de entrada, processa mensagens recebidas através de um agente de IA e responde automaticamente de forma contextual e inteligente.

## 🚀 Como Funciona

A automação segue o fluxo visualizado no n8n:

1.  **Gatilho do Gmail (Gmail Trigger):** O fluxo é iniciado sempre que um novo e-mail chega à sua caixa de entrada (ou conforme critérios específicos definidos no nó).
2.  **Agente de IA (AI Agent):** O coração da automação. Este nó utiliza o **Modelo de Bate-papo do Google (Gemini)** para entender o conteúdo do e-mail.
    *   **Memória Simples:** O agente possui uma memória para manter o contexto de conversas anteriores, permitindo respostas mais coerentes.
3.  **Responder a uma Mensagem (Gmail Reply):** Após o processamento da IA, o sistema envia uma resposta automática diretamente pelo Gmail, mantendo a thread da conversa.

## 🛠️ Tecnologias Utilizadas

*   **[n8n](https://n8n.io/):** Plataforma de automação de fluxo de trabalho low-code.
*   **[Google Gemini AI](https://ai.google.dev/):** Modelo de linguagem de última geração para processamento de texto e geração de respostas.
*   **Gmail API:** Para integração direta com o serviço de e-mail.

## 📋 Pré-requisitos

Para replicar esta automação, você precisará de:

1.  Uma instância do **n8n** (Cloud ou Self-hosted).
2.  Uma **API Key do Google Gemini** (obtida no [Google AI Studio](https://aistudio.google.com/)).
3.  Credenciais de **OAuth2 do Google** configuradas no n8n para acesso ao Gmail.

## 🔧 Configuração no n8n

1.  **Importe o Workflow:** Utilize o arquivo JSON (se disponível no link do driver) para importar a estrutura.
2.  **Configure as Credenciais:**
    *   No nó do Gmail, conecte sua conta Google.
    *   No nó do Gemini, insira sua API Key.
3.  **Personalize o Prompt:** No nó "Agente de IA", você pode definir as instruções do sistema (System Prompt) para ditar o tom e o comportamento das respostas (ex: "Você é um assistente de suporte técnico prestativo").
4.  **Ative o Fluxo:** Clique em 'Publicar' para que a automação comece a rodar em tempo real.

## 📁 Estrutura do Projeto (Driver)

O link do Google Drive contém os arquivos complementares para esta automação, incluindo possivelmente:
*   Exportação do workflow em `.json`.
*   Documentação técnica adicional.
*   Scripts de apoio (se houver).

---
*Desenvolvido para automatizar e otimizar a comunicação via e-mail com o poder da Inteligência Artificial.*
