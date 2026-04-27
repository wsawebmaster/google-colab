# Projeto de Assistente de Voz com OpenAI e Google Colab

Este projeto demonstra a criação de um assistente de voz interativo utilizando Python no Google Colab. Ele integra gravação de áudio, reconhecimento de fala (Whisper), processamento de linguagem natural (ChatGPT) e síntese de fala (gTTS) para criar uma experiência completa de interação por voz.

## Funcionalidades

1.  **Gravação de Áudio com Python e JavaScript**: Captura a entrada de voz do usuário diretamente no ambiente do Google Colab.
2.  **Reconhecimento de Fala com Whisper (OpenAI)**: Transcreve o áudio gravado em texto, convertendo a fala em comandos ou perguntas compreensíveis.
3.  **Integração com a API do ChatGPT**: Processa o texto transcrito usando o modelo GPT-3.5 Turbo da OpenAI para gerar respostas inteligentes e contextuais.
4.  **Síntese de Resposta com gTTS**: Converte a resposta textual do ChatGPT de volta em áudio, permitindo que o assistente responda ao usuário por voz.

## Como Usar

Para executar este projeto, siga os passos abaixo:

### 1. Gravação de Áudio

O projeto começa gravando sua voz por alguns segundos. Certifique-se de que seu navegador tenha permissão para acessar o microfone. O áudio será salvo como `request_audio.wav`.

### 2. Configuração do Whisper

O modelo Whisper da OpenAI é usado para transcrever o áudio. Ele será instalado automaticamente no notebook.

### 3. Configuração da API do OpenAI (ChatGPT)

Para utilizar a API do ChatGPT, você precisará de uma chave de API da OpenAI. Siga as instruções abaixo:

1.  **Obtenha sua API Key**: Acesse [platform.openai.com/account/api-keys](https://platform.openai.com/account/api-keys) e crie uma nova chave de API.
2.  **Defina a Variável de Ambiente**: Substitua `'TODO'` no código `os.environ['OPENAI_API_KEY'] = 'TODO'` pela sua chave de API real. **É crucial fazer isso para que a integração com o ChatGPT funcione.**

### 4. Geração de Resposta e Síntese de Voz (gTTS)

Após configurar sua API Key, o projeto enviará sua transcrição para o ChatGPT e, em seguida, sintetizará a resposta em um arquivo de áudio `response_audio.wav`, que será reproduzido automaticamente.

## Dependências

As principais bibliotecas utilizadas neste projeto são:

*   `IPython.display` e `google.colab` para funcionalidades específicas do Colab.
*   `whisper` (OpenAI) para reconhecimento de fala.
*   `openai` para interação com a API do ChatGPT.
*   `gTTS` para síntese de texto em fala.

Todas as dependências Python são instaladas via `!pip install` nas células do notebook.
