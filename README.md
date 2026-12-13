# Crazy Racers Demo — Android wrapper

Este projecto empacota a demo HTML/Three.js num APK Android usando WebView.

## Características configuradas
- Nome de aplicação: Crazy Racers Demo
- Orientação horizontal fixa
- Ecrã inteiro imersivo, sem barras do navegador
- JavaScript, armazenamento local e aceleração por hardware activos
- Ficheiros do jogo incluídos em `app/src/main/assets/game`
- Compilação automática do APK de depuração através de GitHub Actions

## Limitação importante desta versão
O `index.html` original carrega Three.js 0.128.0, GLTFLoader e SkeletonUtils a partir de `cdn.jsdelivr.net`. Por isso, esta primeira compilação requer Internet para descarregar o motor 3D. Os modelos, músicas e efeitos de áudio da demo estão dentro do APK. Para funcionamento totalmente offline, é necessário incluir as três bibliotecas JavaScript localmente e alterar as referências no HTML.

## Gerar o APK pelo telemóvel
1. Cria um repositório no GitHub e carrega o conteúdo desta pasta (não a pasta exterior).
2. Abre o separador **Actions** do repositório.
3. Executa **Build Crazy Racers Android APK** (ou faz push para `main`).
4. Quando terminar, abre a execução concluída e descarrega o artefacto `Crazy-Racers-Demo-APK`.
5. Extrai o ZIP do artefacto e instala `app-debug.apk` no Android.

O APK é de depuração e não está assinado para publicação na Play Store.
