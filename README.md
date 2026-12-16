# Auto-Clipper Multiplataforma

Monitora uma live da **Twitch**, **YouTube** ou **Kick** só pelo link, grava, encontra os momentos de maior engajamento no chat e gera **clipes verticais (9:16) com legenda**, prontos para Reels, Shorts e TikTok.

É **100% local e gratuito**: não precisa de conta, token nem chave de API.

> ✅ **Status:** versão 1 funcional. Validada em lives reais das três plataformas, com 165 testes automatizados.

## Como funciona

1. **Grava** a live com o Streamlink, verificando a cada 30 s se ela está no ar.
2. **Captura o chat** de forma anônima, em paralelo.
3. **Detecta picos** de mensagens (blocos de 10 s, média móvel e limiar configurável).
4. **Recorta** 15 s antes e 15 s depois de cada pico, com o FFmpeg.
5. **Legenda** com o Whisper (local) e grava a legenda no vídeo final.

## Tecnologias

Python · Streamlink · FFmpeg · faster-whisper · curl_cffi

## Como rodar (Windows)

**1. Instale os programas** (uma vez, no PowerShell):

```powershell
winget install Python.Python.3.13
winget install Git.Git
winget install Gyan.FFmpeg
```

Feche e reabra o terminal depois, para o `ffmpeg` entrar no PATH. Para a **Kick**, também é preciso ter o Google Chrome.

**2. Baixe o projeto e instale as dependências:**

```powershell
git clone https://github.com/P3nido/Auto-Clipper--Multiplatform.git
cd Auto-Clipper--Multiplatform
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

**3. Rode.** Com a interface gráfica, é só colar o link da live:

```powershell
.venv\Scripts\python gui.py
```

Ou pelo terminal:

```powershell
.venv\Scripts\python main.py --url https://kick.com/CANAL
```

Na primeira vez, o modelo do Whisper é baixado sozinho (~460 MB).

Os clipes ficam em `sessions/<data>_<plataforma>_<canal>/final/`. Pressione **Ctrl+C** para parar: o que já foi gravado vira clipes.

> **Teste rápido:** `main.py --once --url <link> --max-duration 180` grava 3 minutos. Num trecho curto pode não sair nenhum clipe, porque o detector precisa de alguns minutos de chat.

## Comandos úteis

| Comando | Efeito |
|---|---|
| `main.py` | Monitora a URL definida em `config.py` e processa cada live |
| `main.py --once` | Encerra depois da primeira live |
| `main.py --process sessions/<pasta>` | Refaz os clipes de uma gravação já feita |
| `main.py --diagnostico` | Mostra a GPU detectada e o que vai rodar onde |

Os ajustes (sensibilidade dos picos, formato do clipe, idioma da legenda) ficam em `config.py`.

## Mais

O [guia avançado](docs/GUIA-AVANCADO.md) cobre GPU NVIDIA, envio ao Google Drive, postagem no YouTube, geração do executável `.exe` e dicas de ajuste.

A arquitetura e as decisões técnicas estão em [ARCHITECTURE.md](ARCHITECTURE.md).

> **Linux/macOS:** instale o `ffmpeg` pelo gerenciador de pacotes e use `.venv/bin/python` no lugar de `.venv\Scripts\python`.
