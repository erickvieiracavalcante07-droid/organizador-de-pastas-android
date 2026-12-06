# Organizador de Pastas para Android (versão 0.1 beta)

Versão para celular do Organizador de Pastas. Funciona com as mesmas ideias do programa de Windows: por tipo, por tipo e data, só por data, regras próprias, simular antes e desfazer.

## Como gerar o APK (sem instalar nada no PC)

O GitHub monta o APK na nuvem.

1. No GitHub, crie um repositório novo, por exemplo `organizador-de-pastas-android`.
2. Em **Add file > Upload files**, arraste **o conteúdo desta pasta** (as pastas `.github` e `app` e os arquivos `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties` e `.gitignore`) e clique em **Commit changes**.
3. Abra a aba **Actions**. O fluxo **Gerar APK** começa sozinho. Se não começar, clique nele e em **Run workflow**.
4. Espere uns 3 a 6 minutos até aparecer um ícone verde.
5. Clique na execução e, em **Artifacts**, baixe `organizador-de-pastas-apk`. É um .zip com o `app-debug.apk` dentro.
6. Se aparecer um X vermelho, abra a execução, clique no passo que falhou e copie a mensagem de erro.

## Como instalar no celular

1. Passe o `app-debug.apk` para o celular (cabo, Google Drive, WhatsApp, e-mail).
2. Abra o arquivo. O Android pede para permitir a instalação de apps desta origem. Autorize.
3. Toque em Instalar.

## Como usar

1. Toque em **Escolher pasta** e selecione a pasta que quer organizar. Toque em **Usar esta pasta** e permita o acesso.
2. Escolha o modo, crie suas regras se quiser, toque em **Simular** e depois em **Organizar**.
3. **Desfazer** devolve os arquivos da última organização, enquanto o app continuar aberto.

## Limites do Android

- A partir do Android 11, o sistema **não deixa um app escolher a pasta Downloads inteira, nem a raiz do armazenamento**. Escolha uma subpasta (por exemplo, crie `Download/Para organizar` e mova arquivos para lá) ou outra pasta, como Documentos ou uma pasta do WhatsApp.
- O app só mexe na pasta que você escolher e nunca apaga arquivos.
