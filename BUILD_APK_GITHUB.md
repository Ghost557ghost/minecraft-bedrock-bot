# Gerar o APK sem instalar Android Studio no celular

Este projeto inclui o workflow `.github/workflows/build-apk.yml` para gerar o APK na nuvem pelo GitHub Actions.

1. No navegador, entre em https://github.com e crie uma conta ou entre na sua.
2. Crie um repositório novo (por exemplo, `ChessHackAI`).
3. Envie todos os arquivos desta pasta para o repositório, mantendo as pastas.
4. Abra a aba **Actions** do repositório.
5. Se aparecer um aviso para habilitar Actions, habilite.
6. Selecione **Build Chess Hack AI APK** e toque em **Run workflow** (ou envie um commit na branch `main`).
7. Aguarde a execução terminar com sucesso.
8. Na página da execução, baixe o artefato **ChessHackAI-debug-apk**. Dentro dele estará `app-debug.apk`.
9. Passe o APK para o Android e instale. O Android pode pedir autorização para instalar arquivos dessa origem.

O APK gerado é de depuração e não é publicado na Play Store.

**Limitação funcional:** esta versão ainda espelha a tela numa janela flutuante. Não implementa reconhecimento das peças, cálculo Stockfish nem setas de melhor jogada. Esses recursos precisam ser desenvolvidos e testados antes de chamar o app de assistente de xadrez completo.
