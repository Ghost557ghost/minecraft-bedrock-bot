# Chess Hack AI — protótipo Android

Este projeto é a primeira base nativa do aplicativo solicitado.

## O que já está implementado
- Tela inicial Android.
- Pedido de autorização de captura de tela do Android (MediaProjection).
- Janela flutuante sobre outros aplicativos (permissão SYSTEM_ALERT_WINDOW).
- Espelhamento da tela capturada em uma janela arrastável.
- Serviço em primeiro plano para manter a captura ativa enquanto o usuário troca de aplicativo.

## O que ainda NÃO está implementado
Esta versão **não reconhece automaticamente as peças, não calcula a melhor jogada e não desenha setas de recomendação**. A janela informa isso claramente. Para chegar ao comportamento final ainda é necessário implementar:
1. Seleção/identificação da área do tabuleiro na imagem.
2. Visão computacional para classificar as 12 peças e casas vazias.
3. Conversão da posição reconhecida para FEN e validação da posição.
4. Integração de um binário Stockfish Android (ABI arm64-v8a/armeabi-v7a) e comunicação UCI.
5. Desenho das setas sobre a cópia do tabuleiro, com atualização após cada captura.

## Como abrir
1. Instale Android Studio em um computador.
2. Abra a pasta `ChessHackAI_Android`.
3. Aguarde o Gradle sincronizar.
4. Execute em um celular Android físico (a captura e sobreposição não funcionam corretamente no emulador).
5. No app, permita a janela flutuante, toque em iniciar e aceite a captura de tela.

## Observações
- O Android sempre mostra uma confirmação do sistema para captura de tela.
- Alguns apps bloqueiam captura por segurança; nesses casos a imagem pode ficar preta.
- Use apenas em partidas contra bots, conforme o objetivo do projeto.
- O projeto é código-fonte Android Studio, não um APK já compilado.
