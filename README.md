<p align="center">
  <img src="assets/icon.png" width="128" alt="Ícone do LiveNowDC">
</p>

<h1 align="center">LiveNowDC</h1>

<p align="center">Overlay de transmissão de tela ancorado ao Discord Desktop, com salas WebRTC ponto a ponto de até 1080p a 60 fps.</p>

<p align="center">
  <a href="https://github.com/gfmir100/LiveNowDC-Updates/releases/latest"><strong>⬇️ Baixar a versão mais recente</strong></a>
</p>

---

## Sobre este repositório

Este é o **canal público de atualizações e downloads** do LiveNowDC.

- Aqui ficam **somente os pacotes prontos** (Releases) e este README de download.
- O **código-fonte é privado** e não é publicado neste repositório.
- Cada nova versão é publicada como uma Release com o arquivo `LiveNowDC-vX.Y.Z-win32-x64.zip`.

## Baixar e executar

1. Abra a página de [Releases](../../releases/latest) e baixe o ZIP mais recente (`LiveNowDC-vX.Y.Z-win32-x64.zip`).
2. Extraia o ZIP para uma pasta de sua preferência.
3. Execute **`LiveNowDC.exe`**. Não separe o executável da pasta `resources\` que vem junto.
4. **Requisitos:** Windows 10/11 x64 e o **Discord Desktop** (o Discord no navegador não é usado). Não é preciso instalar Node, .NET, Electron nem qualquer outro programa — o pacote é portátil.

> Ao usar uma sala LAN pela primeira vez como host, o Windows Firewall pode pedir permissão para o `LiveNowDC.exe`. Permita apenas em **Redes privadas** (deixe “Redes públicas” desmarcado).

## Versão atual — v1.0.0

| Item | Valor |
| --- | --- |
| Download direto | [LiveNowDC-v1.0.0-win32-x64.zip](https://github.com/gfmir100/LiveNowDC-Updates/releases/download/v1.0.0/LiveNowDC-v1.0.0-win32-x64.zip) |
| Tamanho do ZIP | `157,1 MB (164.761.984 bytes)` |
| SHA-256 do ZIP | `f40e9483e970ca750e60822d5d9b09794f9b9ad8a0882d66c6ca27188f4b7fdf` |
| Requisitos | Windows 10/11 x64 · Discord Desktop |
| Conteúdo | `LiveNowDC.exe`, `resources\` (app, `WindowTracker.exe`, Electron), `server\` (servidor de sinalização standalone), `README.md`, `RELEASE_NOTES.md` |

Para conferir o arquivo baixado no PowerShell:

```powershell
Get-FileHash .\LiveNowDC-v1.0.0-win32-x64.zip -Algorithm SHA256
```

O resultado deve ser o SHA-256 da tabela acima.

## Como usar em 3 passos

1. **Ajuste as âncoras:** abra o Discord Desktop (não minimizado), abra o LiveNowDC e clique em **Ajustar âncoras**. Arraste o botão azul até o símbolo de transmissão do Discord e a área verde até o palco onde o vídeo aparece; clique em **Salvar e concluir**. As posições acompanham o tamanho da janela.
2. **Crie ou entre em uma sala:** no painel, em **Sala**, escolha **Neste computador (LAN)** (mesma rede, sem internet) ou **Servidor personalizado** (internet) e clique em **Criar sala**. Envie o convite copiado para os convidados; eles colam o texto no campo “Servidor ou convite” e clicam em **Entrar na sala**.
3. **Transmita ou assista:** com o Discord em primeiro plano, clique no botão sobreposto ao símbolo de transmissão, escolha a tela ou janela e a qualidade (`1080p • 60 fps` é o padrão) e clique em **Iniciar transmissão**. O vídeo aparece na área ancorada para o host (prévia local) e para os convidados (ao vivo), com estatísticas e controles ao passar o mouse.

## O que o app faz

- **Máscara transparente ancorada ao Discord:** desenha apenas o botão sobre o símbolo de transmissão, a folha de opções ligada a ele e a área de vídeo no palco da transmissão. O resto do Discord continua recebendo os cliques normalmente.
- **Condicionado à janela do Discord:** o overlay some quando outra janela fica em primeiro plano e volta ao retornar para o Discord; se o Discord for minimizado, ele some. A opção “Fixar overlay sempre visível” existe, mas vem desligada.
- **Responsivo:** botão e área de vídeo são salvos em proporção (0 a 1) e recalculados quando a janela do Discord é movida ou redimensionada.
- **Salas LAN sem internet:** o host sobe o servidor de sinalização embutido e transmite para até **6 espectadores**. Nesse modo, nenhum servidor STUN/TURN externo é usado.
- **Salas pela internet:** modo com servidor personalizado (`ws://`/`wss://`) e configuração de STUN/TURN no painel. A pasta `server\` do pacote traz o servidor de sinalização standalone para instalar em um VPS.
- **Transmissão WebRTC ponto a ponto:** presets `1080p60` (padrão, até 12 Mbps por espectador), `1080p30`, `720p60` e `720p30`; preferência por H.264 (aceleração por hardware quando disponível), com VP9, VP8 e AV1 como alternativas; estatísticas reais de resolução, fps, bitrate, codec, latência e quadros.
- **Privacidade:** sem telemetria, sem conta, sem login e sem injeção no Discord. O vídeo vai direto do host para cada convidado (DTLS‑SRTP); o servidor de sinalização só repassa oferta, resposta e candidatos ICE. As configurações ficam em `%APPDATA%\LiveNowDC\settings.json`.

## Atualizações

- **Baixe sempre a versão mais recente em [Releases](../../releases/latest).** O link “latest” aponta automaticamente para a última versão publicada.
- Cada versão tem suas próprias notas na página da Release e o arquivo `RELEASE_NOTES.md` dentro do ZIP.
- O pacote é portátil e não possui instalador nem substituição automática de arquivos: para atualizar, feche o LiveNowDC (ícone da bandeja → **Sair do LiveNowDC**), extraia o novo ZIP e substitua a pasta antiga. Suas configurações em `%APPDATA%\LiveNowDC\settings.json` são preservadas.

## Limitações conhecidas

- **Somente vídeo** (sem áudio do sistema ou microfone): a voz continua pelo próprio Discord.
- **Até 6 espectadores por sala**; o upload do host cresce com o número de espectadores.
- **Internet** exige um servidor de sinalização acessível aos participantes e, em muitos NATs, TURN configurado.
- **Contexto de chamada:** o app não lê a interface do Discord. O botão sobreposto aparece sempre que o Discord está em primeiro plano; fora de uma chamada, oculte o overlay pela bandeja ou em **Aparência**.
- **Calibração:** mudanças grandes de layout, zoom ou tema do Discord podem exigir refazer o ajuste das âncoras.
- **Somente Windows x64** (Windows 10/11) com Discord Desktop.

## Problemas comuns

- **O overlay não aparece:** confirme que o Discord Desktop está aberto e não minimizado, que ele é a janela ativa, que o painel do LiveNowDC não está na frente e que **Mostrar overlay sobre o Discord** está ligado em **Aparência** (ou na bandeja).
- **O overlay não some ao trocar de janela:** desligue **Fixar overlay sempre visível** em **Aparência** ou na bandeja.
- **Convidado não conecta na LAN:** confira endereço e código do convite, se estão na mesma rede, se o Firewall do host permite `LiveNowDC.exe` em **Redes privadas** e se a rede não isola clientes (Wi‑Fi de hotel/visitantes).
- **Conecta no servidor personalizado, mas o vídeo não chega:** verifique STUN/TURN em **Configurações**, se o servidor está acessível em `wss://` e se a rede/VPS não bloqueia UDP.
- **Tela preta em uma janela:** alguns apps com DRM não permitem captura; escolha a tela inteira ou outra janela.

## Aviso de marcas

Discord é uma marca de seus respectivos donos. O LiveNowDC é um projeto independente, sem afiliação, patrocínio ou endosso do Discord. Ele não modifica o aplicativo Discord: apenas mantém uma janela de overlay transparente ancorada à janela do Discord Desktop para oferecer uma forma própria de compartilhar e assistir à tela durante suas chamadas.
