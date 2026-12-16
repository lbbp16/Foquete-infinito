# 🚀 Foguete Infinito

Jogo de foguete para celular: voe, desvie dos asteroides, pegue moedas e compre melhorias de velocidade, resistência e combustível.

Arquivos: `index.html` (o jogo inteiro), `manifest.webmanifest` e `sw.js` (transformam em app instalável) e `icons/`.

## 1. Subir no GitHub

1. Crie uma conta em https://github.com e clique em **New repository** (nome sugerido: `foguete-infinito`, público).
2. Na página do repositório, clique em **uploading an existing file** e arraste **todo o conteúdo** desta pasta (inclusive `icons/`). Clique em **Commit changes**.

## 2. Publicar o jogo (GitHub Pages)

1. No repositório: **Settings → Pages**.
2. Em **Branch**, escolha `main` e a pasta `/ (root)`. Salve.
3. Em 1 ou 2 minutos o jogo fica em `https://SEU-USUARIO.github.io/foguete-infinito/`.

## 3. Transformar em app

**Opção A: instalar direto do navegador (mais fácil, grátis)**
- Android (Chrome): abra o link, toque nos 3 pontinhos → **Instalar app**.
- iPhone (Safari): abra o link, toque em Compartilhar → **Adicionar à Tela de Início**.

O app abre em tela cheia, tem ícone próprio e funciona sem internet.

**Opção B: gerar um APK para Android (sem programar)**
1. Abra https://www.pwabuilder.com e cole o link do GitHub Pages.
2. Clique em **Package for stores → Android** e baixe o pacote.
3. Para publicar na Play Store é preciso uma conta de desenvolvedor Google (taxa única de US$ 25).

**Opção C: Capacitor (app nativo Android/iOS, para quem usa computador)**

```bash
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android
npx cap init "Foguete Infinito" com.seunome.foguete --web-dir=.
npx cap add android
npx cap sync
npx cap open android   # abre no Android Studio para gerar o APK
```

## Atualizar o jogo

Edite o `index.html` no GitHub e, em `sw.js`, aumente a versão (`foguete-v1` → `foguete-v2`) para os celulares receberem a atualização.
