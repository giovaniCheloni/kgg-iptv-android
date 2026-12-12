<div align="center">

<img src="docs/celular-1-abertura.jpg" width="180" alt="Abertura do KGG Iptv">

# KGG Iptv — Android

**Player IPTV para celular e TV Android**, com a mesma aparência do KGG Iptv para Windows:
TV ao vivo, filmes, séries, jogos do dia, favoritos, controle parental e temas.

![Versão](https://img.shields.io/badge/vers%C3%A3o-2.4-00c8ff)
![Android](https://img.shields.io/badge/Android-6.0%2B%20(API%2023)-3ddc84)
![Kotlin](https://img.shields.io/badge/Kotlin-WebView%20%2B%20ExoPlayer-7f52ff)

</div>

> **Aviso:** o KGG Iptv é apenas um **player**. Ele não fornece canais, filmes nem listas.
> Use somente listas/serviços aos quais você tem direito de acesso.

---

## Sumário

1. [O que é](#o-que-é)
2. [Dois aplicativos: celular e TV](#dois-aplicativos-celular-e-tv)
3. [Telas do aplicativo](#telas-do-aplicativo)
4. [Como usar](#como-usar)
5. [Tecnologias](#tecnologias)
6. [Como o app funciona por dentro](#como-o-app-funciona-por-dentro)
7. [Estrutura do projeto](#estrutura-do-projeto)
8. [Como gerar o APK](#como-gerar-o-apk)
9. [Instalação nos aparelhos](#instalação-nos-aparelhos)
10. [Controle remoto e atalhos](#controle-remoto-e-atalhos)
11. [Privacidade e segurança](#privacidade-e-segurança)
12. [Limitações conhecidas](#limitações-conhecidas)

---

## O que é

O KGG Iptv Android é a versão para aparelhos Android do KGG Iptv. Ele lê sua lista IPTV
(**Xtream Codes** ou **link M3U**) e organiza o conteúdo em abas: **Início, Filmes, Séries, TV,
Jogos e Ajustes**. O visual é o mesmo do aplicativo para Windows, adaptado ao toque no celular
e ao controle remoto na TV.

Principais recursos:

- **TV ao vivo, Filmes e Séries**, com categorias, busca, capas, notas e detalhes (sinopse, elenco, trailer, temporadas e episódios).
- **Painel de vídeo** no topo das abas Filmes, Séries, TV e Jogos, com conteúdos em destaque, botão de tela cheia e **Trocar conteúdo** (aceita também link do YouTube).
- **Jogos do Dia**: partidas de futebol, NBA, NFL e UFC com placar ao vivo, horário e **onde assistir** (guia de TV do futebol brasileiro).
- **Início** com "Continuar assistindo", "Filmes adicionados recentemente", "Séries atualizadas recentemente" e "Mais bem avaliados".
- **Favoritos**, **histórico**, marcação de **já assistido** e **retomada** de onde você parou.
- **Controle parental** com senha (oculta categorias adultas e protege o desbloqueio).
- **Temas** de cores (Wave Dark, Escuro, Claro, Flix, Oceano, Aurora, Cinemático…).
- **Player nativo (ExoPlayer)** com botão de proporção da tela (Ajustar / Preencher / Esticar).
- **Abertura animada** com o logotipo e **tela de login moderna**.
- **Tela cheia imersiva**: as barras do Android ficam escondidas e aparecem ao deslizar da borda.

## Dois aplicativos: celular e TV

O mesmo código gera **dois APKs** (Gradle *product flavors*), cada um com layout e comandos próprios:

| | **Celular / tablet** | **TV / TV Box / Android TV** |
|---|---|---|
| Arquivo | `app-celular-debug.apk` | `app-tv-debug.apk` |
| Pacote (`applicationId`) | `br.kgg.iptv` | `br.kgg.iptv.tv` |
| Nome no aparelho | KGG Iptv | KGG Iptv TV |
| Menu | Barra **embaixo** (retrato) ou lateral (paisagem) | Barra **lateral colada na borda esquerda**, tela inteira aproveitada |
| Painel de vídeo | **Rola** junto com a página | **Compacto** e fixo no topo de Filmes/Séries/Jogos; **removido** na aba TV |
| Zoom | Padrão do aparelho | Tela desenhada em 1440 px de largura (um pouco menor, cabe mais conteúdo) |
| Comandos | Toque | Controle remoto: setas + OK + Voltar |
| Ícone de lançamento | Launcher | Leanback (aparece na tela inicial da TV) |

Os dois podem ficar instalados ao mesmo tempo.

### Layout da TV (v2.14+)

- **Barra lateral encostada na esquerda** e conteúdo ocupando o resto da tela, como no app para Windows.
- **Zoom reduzido**: a tela é desenhada em 1440 px de largura, então cabem mais cards e a leitura fica melhor à distância.
- **Foco visível sem cortar margens**: o card selecionado ganha uma moldura branca *por dentro* da capa (não aumenta de tamanho), o título fica em negrito e a rolagem mantém sempre uma folga para as bordas.
- **Painéis menores** em Filmes, Séries e Jogos e **sem painel na aba TV**, para sobrar espaço de escolha.
- **Painéis iniciais**: Filmes e Séries abrem com um link do YouTube definido no código (`kgg-late.js`, no final do arquivo) — troque as duas URLs para mudar o conteúdo padrão.

## Telas do aplicativo

> As capturas abaixo foram geradas com **dados de exemplo** (lista de teste), por isso
> os pôsteres são genéricos e os painéis de vídeo aparecem sem imagem.

### 1. Abertura

Animação curta (cerca de 2 s) com o logotipo e o nome do app. Toque (ou qualquer tecla) para pular.

<p align="center">
  <img src="docs/celular-1-abertura.jpg" width="230" alt="Abertura no celular">
  &nbsp;&nbsp;
  <img src="docs/tv-1-abertura.jpg" width="520" alt="Abertura na TV">
</p>

### 2. Login

Aparece na primeira vez (ou quando não há lista salva). Escolha **Xtream Codes** (servidor, usuário e senha)
ou **Link M3U**. Se você colar um link `get.php?username=…&password=…`, o app reconhece as credenciais
e usa a API Xtream automaticamente, o que libera Filmes e Séries. Na TV, **OK** em um campo abre o
teclado e **Enter** passa para o campo seguinte.

<p align="center">
  <img src="docs/celular-2-login.jpg" width="230" alt="Login no celular">
  &nbsp;&nbsp;
  <img src="docs/tv-2-login.jpg" width="520" alt="Login na TV">
</p>

### 3. Início

Destaque rotativo e faixas de conteúdo. Todos os cards têm o **mesmo tamanho**, mesmo com títulos longos.

<p align="center">
  <img src="docs/celular-3-inicio.jpg" width="230" alt="Início no celular">
  &nbsp;&nbsp;
  <img src="docs/tv-3-inicio.jpg" width="520" alt="Início na TV">
</p>

### 4. Filmes

Painel de vídeo com "Filmes em destaque", categorias em chips e grade de capas. Toque em um filme para ver
sinopse, elenco, trailer e assistir.

<p align="center">
  <img src="docs/celular-4-filmes.jpg" width="230" alt="Filmes no celular">
  &nbsp;&nbsp;
  <img src="docs/tv-4-filmes.jpg" width="520" alt="Filmes na TV">
</p>

### 5. Séries

Mesma estrutura de Filmes; ao abrir uma série você escolhe temporada e episódio, e os episódios já vistos ficam marcados.

<p align="center">
  <img src="docs/celular-5-series.jpg" width="230" alt="Séries no celular">
  &nbsp;&nbsp;
  <img src="docs/tv-5-series.jpg" width="520" alt="Séries na TV">
</p>

### 6. TV ao vivo

Categorias e lista de canais com **programação atual (EPG)** e barra de progresso quando o provedor informa.
Na TV a aba não tem painel de vídeo: a lista ocupa a tela inteira e o app **lembra a última categoria** e mostra o
botão **⏮ último canal** no topo. Ao deixar o foco num canal por ~0,4 s, o app já **pré-carrega** o endereço dele para abrir mais rápido.

<p align="center">
  <img src="docs/celular-6-tv.jpg" width="230" alt="TV no celular">
  &nbsp;&nbsp;
  <img src="docs/tv-6-tv.jpg" width="520" alt="TV na TV">
</p>

#### Botão "Voltar ao topo" (TV)

<p align="center">
  <img src="docs/tv-9-topo.jpg" width="520" alt="Botão Voltar ao topo na TV">
</p>

O botão translúcido usa as cores do tema escolhido e fica "vivo" (cor cheia) quando selecionado.

### 7. Jogos do Dia

Jogo em destaque (responsivo em retrato e paisagem), navegação por data, filtros por esporte e a indicação de
**onde assistir**, com atalhos para procurar o canal na sua lista.
Na TV, ao apertar **OK** em um jogo o foco já vai para o primeiro canal de "Procurar nos seus canais" e, na tela do jogo, só esses botões são selecionáveis; ↓ percorre todos os esportes até o fim da página.

<p align="center">
  <img src="docs/celular-7-jogos.jpg" width="230" alt="Jogos no celular">
  &nbsp;&nbsp;
  <img src="docs/tv-7-jogos.jpg" width="520" alt="Jogos na TV">
</p>

### 8. Ajustes

Gerenciar playlists (atualizar, ver conta, renomear, editar, excluir), adicionar nova lista, escolher o tema,
configurar o controle parental e sair do app.

<p align="center">
  <img src="docs/celular-8-ajustes.jpg" width="230" alt="Ajustes no celular">
  &nbsp;&nbsp;
  <img src="docs/tv-8-ajustes.jpg" width="520" alt="Ajustes na TV">
</p>

### 9. Player de vídeo

O vídeo abre no **player nativo do Android (ExoPlayer)**, em tela cheia. Toque na tela para mostrar os controles e o botão
**⤢ Tela**, que alterna entre:

- **Ajustar** — mostra o vídeo inteiro (pode ter bordas pretas);
- **Preencher** (padrão) — corta um pouco as bordas para ocupar a tela toda;
- **Esticar** — deforma a imagem para ocupar tudo.

A escolha fica salva. Em canais ao vivo, **↑ / ↓** (ou **CH+ / CH−**) trocam de canal; filmes e episódios retomam de onde você parou.

**Controles do player (TV):** somem sozinhos 10 s depois da última tecla, e o canal ao vivo começa sem exibi-los.

**Trocar de canal assistindo (TV):** com os controles ocultos, aperte **←** para abrir, por cima do vídeo (translúcido), a tela de
**categorias + canais** — o canal atual continua passando por baixo. **OK** em uma categoria mostra os canais dela; **OK** em um canal
troca e fecha a lista. **→** (na coluna de canais) ou **Voltar** fecham sem trocar; a lista também fecha sozinha após 10 s.

**Abertura mais rápida:** o player aceita quadros sem marca IDR (comuns em TS de IPTV), usa buffer inicial pequeno, tempos de espera
menores e, se o canal não começar em 15 s, tenta sozinho outro *User-Agent* e depois http↔https.

## Como usar

1. Instale o APK do seu aparelho (veja [Instalação](#instalação-nos-aparelhos)).
2. Abra o app, aguarde a abertura e faça login com sua lista (Xtream ou M3U).
3. Navegue pelas abas. Toque (ou **OK**) em um item para assistir.
4. Use ⭐ para favoritar, **Adulto** para o controle parental e **Atualizar** para recarregar a lista.

## Tecnologias

| Camada | Tecnologia | Para que serve |
|---|---|---|
| Linguagem nativa | **Kotlin** (JVM 17) | Atividades, ponte com a página, rede e player |
| Interface | **HTML + CSS + JavaScript puro** dentro de uma **WebView** | Mesma interface do app Windows (arquivo único `index.html`) |
| Player | **AndroidX Media3 / ExoPlayer 1.3.1** (`exoplayer`, `hls`, `dash`, `ui`) | Reprodução nativa de HLS (.m3u8), MPEG-TS, MP4, MKV |
| Vídeo nos painéis | **hls.js 1.5.17** (baixado na 1ª vez e guardado no aparelho) | HLS dentro da WebView |
| Rede | `HttpURLConnection` + proxy interno | Requisições sem CORS, redirecionamentos, rotação de *User-Agent*, fallback http↔https |
| API do provedor | **Xtream Codes** (`player_api.php`, `get.php`) e **M3U/M3U8** | Canais, filmes, séries, EPG, dados da conta |
| Jogos | **API pública da ESPN** + guia **Mantos do Futebol** | Placares, horários e canais de transmissão |
| Armazenamento | `localStorage` da WebView, `SharedPreferences` | Playlists, favoritos, histórico, tema, proporção do vídeo |
| Segurança | **WebCrypto PBKDF2-SHA256** | Senha do controle parental |
| Build | **Gradle 8.9**, **Android Gradle Plugin**, *product flavors* | Gera os APKs `celular` e `tv` |
| CI | **GitHub Actions** | Compila o APK na nuvem (sem precisar do Android Studio) |
| Compatibilidade | `minSdk 23` (Android 6.0), `targetSdk / compileSdk 34` | Maioria dos celulares e TVs |

Bibliotecas: `androidx.appcompat 1.7.0`, `androidx.activity-ktx 1.9.0`, `androidx.media3 1.3.1`.

## Como o app funciona por dentro

```
┌──────────────────────────── App Android (Kotlin) ────────────────────────────┐
│                                                                              │
│  MainActivity ── WebView (https://appassets.androidplatform.net/)            │
│     │   carrega assets/index.html  (a interface completa)                    │
│     │                                                                        │
│     ├─ shouldInterceptRequest  ┬─ /__http?u=…     → Net.http()   (listas, API)│
│     │                          ├─ /api/stream?u=… → Net.stream() (proxy vídeo)│
│     │                          ├─ /hls.js         → Net.hls()    (cache)     │
│     │                          └─ demais arquivos → assets/                  │
│     │                                                                        │
│     └─ Ponte JavaScript "KGG": play(json) · isTv() · keyboard() · quit()     │
│                          │                                                   │
│  PlayerActivity (ExoPlayer) ◄── play(json): fila, posição inicial            │
│     └─ devolve à página: __kggItem(i) · __kggProg(chave,t,d) · __kggClosed() │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Por que WebView?** A mesma interface do aplicativo para Windows é reaproveitada, então os dois ficam
idênticos e qualquer melhoria de layout vale para ambos.

**Camada que substitui o servidor do Windows.** No Windows a interface conversa com um pequeno servidor Python
(`/api/*`). No Android essas rotas foram reescritas em JavaScript dentro do próprio `index.html`
(`/api/load`, `/api/series`, `/api/vodinfo`, `/api/epg`, `/api/account`, `/api/games`, `/api/par/*`…). A chamada
`fetch('/api/…')` é interceptada e atendida localmente; só o acesso à internet passa pelo Kotlin (`/__http`).

**Origem segura.** A página roda em `https://appassets.androidplatform.net/` (atendida pelo próprio app), o que habilita a
criptografia do navegador (WebCrypto) usada no controle parental.

**Reprodução.** Ao tocar em um item, a página chama `KGG.play(json)`. O Kotlin abre a `PlayerActivity` com a fila de itens. Se a
conexão falhar, o player tenta **4 identificadores (User-Agent) diferentes** e depois alterna **http ↔ https**,
exibindo o motivo real do erro se nada funcionar. O progresso é enviado de volta à página a cada 5 s para a
função "Continuar assistindo".

**Jogos do Dia.** O app consulta a ESPN (futebol — Brasileirão A/B, Copa do Brasil, Libertadores, Sul-Americana, Champions,
Europa League, Premier League, LaLiga, Serie A, Bundesliga, Ligue 1, Primeira Liga, MLS, Liga Argentina, Copa do Mundo —,
NBA, NFL e UFC) e cruza os jogos com o guia de TV do Mantos do Futebol para indicar os canais. Jogos que só existem no
guia também aparecem.

**Layout responsivo.** O CSS adapta a tela por largura/altura: menu inferior no retrato, lateral no paisagem e na TV;
cards de tamanho fixo; destaque de Jogos reorganizado em colunas no retrato; foco visível para o controle remoto.

**Navegação por controle remoto.** Um pequeno motor de navegação espacial escolhe o elemento mais próximo na direção
da seta; **OK** equivale ao toque e **Voltar** fecha diálogos/painéis ou volta para o Início.

## Estrutura do projeto

```
KGG-Iptv-Android/
├── .github/workflows/build.yml        # GitHub Actions: compila os APKs
├── build.gradle.kts · settings.gradle.kts · gradle.properties
└── app/
    ├── build.gradle.kts               # flavors: celular (br.kgg.iptv) e tv (br.kgg.iptv.tv)
    └── src/
        ├── main/
        │   ├── AndroidManifest.xml    # permissões e atividades
        │   ├── assets/
        │   │   ├── index.html         # interface completa (HTML/CSS/JS + camada /api)
        │   │   ├── icon.png · banner.jpg
        │   ├── java/br/kgg/iptv/
        │   │   ├── MainActivity.kt    # WebView, ponte JS, tela cheia, voltar
        │   │   ├── Net.kt             # rede, proxy de vídeo e cache do hls.js
        │   │   └── PlayerActivity.kt  # ExoPlayer, retomada, proporção da tela
        │   └── res/                   # layout do player, tema, ícones
        ├── celular/AndroidManifest.xml  # ícone de lançamento (celular)
        └── tv/AndroidManifest.xml       # ícone de lançamento Leanback (TV)
```

## Como gerar o APK

### Opção A — GitHub Actions (sem instalar nada)

1. Crie um repositório e envie o conteúdo deste projeto (ou o `.zip` do projeto).
2. Em **Actions**, rode o fluxo **Gerar APK do KGG Iptv** (ele roda também a cada envio).
3. Ao terminar, baixe o artefato **KGG-Iptv-apk**: ele contém `app-celular-debug.apk` e `app-tv-debug.apk`.

### Opção B — Android Studio

1. Abra a pasta do projeto (JDK 17).
2. Em **Build Variants**, escolha `celularDebug` ou `tvDebug`.
3. **Build → Build APK(s)**. Os arquivos ficam em `app/build/outputs/apk/`.

### Opção C — linha de comando

```bash
gradle assembleDebug          # gera os dois APKs
gradle assembleCelularDebug   # só o do celular
gradle assembleTvDebug        # só o da TV
```

> A chave de assinatura *debug* muda a cada compilação na nuvem. **Desinstale a versão anterior**
> antes de instalar uma nova, senão o Android recusa a atualização.

## Instalação nos aparelhos

**Celular:** copie `app-celular-debug.apk`, abra o arquivo e permita *instalar apps desconhecidos* quando o Android pedir.

**TV / TV Box (Sony Bravia, Android TV):** use um destes caminhos com o `app-tv-debug.apk`:

- um app de arquivos + pendrive (ative *Fontes desconhecidas* para esse app nas configurações da TV);
- *Send Files to TV* / *Downloader* a partir de um link;
- ADB pela rede: `adb connect IP_DA_TV` e depois `adb install app-tv-debug.apk`.

## Controle remoto e atalhos

| Tecla | Ação |
|---|---|
| ← ↑ → ↓ | Move o foco entre botões, cards e campos |
| **OK / Enter** | Abre o item; em campo de texto, abre o teclado |
| **Enter** (digitando) | Fecha o teclado e vai ao próximo campo |
| **Voltar** | Fecha painel/diálogo → (página rolada) volta ao topo → foco na barra lateral → pergunta *"Deseja realmente sair?"* |
| ↑ (card selecionado) | Vai direto à **estrela** de favoritar; **OK** favorita, nova ↑ sobe para o card de cima |
| ← (no vídeo ao vivo) | Abre a tela de canais por cima do vídeo |
| Botão **⬆ Voltar ao topo** | Aparece no canto inferior direito quando a página está rolada; alcance-o com ↓/→ no fim da lista ou use **Voltar** |
| ↑ / ↓ ou CH+ / CH− (no vídeo) | Troca de canal ao vivo |
| Menu / Info / Vermelho / Legendas (no vídeo) | Alterna a proporção da tela |

## Privacidade e segurança

- Playlists, favoritos, histórico e senha parental ficam **somente no aparelho** (armazenamento local do app). Nada é enviado a servidores do KGG.
- A senha do controle parental nunca é guardada em texto: usa **PBKDF2-SHA256** com sal; após 5 erros há bloqueio de 60 s.
- As únicas conexões externas são para **o seu provedor IPTV**, a **API da ESPN**, o **guia do Mantos do Futebol** e, uma vez, a CDN do **hls.js**.
- O app mantém `usesCleartextTraffic` ativo porque muitos provedores IPTV usam `http://`. Certificados HTTPS **são validados**; se o certificado de um provedor for inválido, o app tenta o endereço `http://` como alternativa.

## Limitações conhecidas

- É uma versão **em evolução**: o código Kotlin é compilado pelo GitHub Actions e o app ainda está em fase de testes em aparelhos reais, principalmente na **TV**. Relate falhas (com a mensagem de erro exibida) para ajustes.
- Muitos provedores permitem **apenas 1 conexão por conta**; feche o app em outros aparelhos antes de assistir.
- Os painéis de vídeo (TV, Jogos) dependem do `hls.js`, baixado na primeira vez — é necessária internet nesse momento.
- A indicação de canais em **Jogos** depende do layout da página do Mantos do Futebol e pode mudar sem aviso.
- O APK é de depuração (*debug*), não publicado na Google Play.

---

<div align="center">

**KGG Iptv** · feito para assistir TV, filmes, séries e esportes em qualquer tela.

</div>
