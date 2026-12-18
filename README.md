<p align="center">
  <img src="assets/icon.png" width="128" alt="Ícone do LiveNowDC">
</p>

<h1 align="center">LiveNowDC</h1>

<p align="center">Overlay de transmissão de tela ancorado ao Discord Desktop, com salas online simples e transmissão WebRTC ponto a ponto de até 1080p a 60 fps.</p>

<p align="center">
  <a href="https://github.com/gfmir100/LiveNowDC-Updates/releases/latest"><strong>⬇️ Baixar a versão mais recente (v1.1.0)</strong></a>
</p>

---

## Sobre este repositório

Este é o **canal público de atualizações e downloads** do LiveNowDC.

- Aqui ficam **somente os pacotes prontos** (Releases), este README e o ícone.
- O **código-fonte é privado** e não é publicado neste repositório.
- Cada nova versão é publicada como uma Release com o arquivo `LiveNowDC-vX.Y.Z-win32-x64.zip`. O próprio app consulta a última Release daqui para se atualizar (veja **Atualização automática**).

## Versão atual — v1.1.0

| Item | Valor |
| --- | --- |
| Download direto | [LiveNowDC-v1.1.0-win32-x64.zip](https://github.com/gfmir100/LiveNowDC-Updates/releases/download/v1.1.0/LiveNowDC-v1.1.0-win32-x64.zip) |
| Tamanho do ZIP | 158,0 MB (165.632.304 bytes) |
| SHA-256 do ZIP | `8332c25d7f2a6ae61c80844290b30079e57e13bc3b604296cd39563dbb0ec50d` |
| Requisitos | Windows 10/11 x64 · Discord Desktop |
| Conteúdo | `LiveNowDC.exe`, `resources\` (app, `WindowTracker.exe`, Electron com suporte a PeerJS/WebRTC), `server\`, `version.json`, `README.md`, `RELEASE_NOTES.md` |

Para conferir o arquivo baixado no PowerShell:

```powershell
Get-FileHash .\LiveNowDC-v1.1.0-win32-x64.zip -Algorithm SHA256
```

O resultado deve ser o SHA-256 da tabela acima (o mesmo *digest* `sha256:8332c25d...` informado na Release e conferido pelo atualizador automático).

## Novidades da v1.1.0

- **Salas online simples — criar sala, mandar convite, entrar:** acabou a configuração de LAN, porta ou servidor no fluxo normal. O host clica em **Criar sala**, copia o convite (só o código de 6 caracteres) e manda para a outra pessoa; ela cola o convite ou o código no campo único **Entrar na sala** e clica em Entrar. Funciona entre redes diferentes.
  - A sinalização usa o serviço público PeerJS (`0.peerjs.com`) apenas para host e convidado se encontrarem; **o vídeo vai direto do host para cada convidado por WebRTC**.
  - O botão sobreposto também cria a sala online direto pelo Discord (**Criar sala e transmitir**).
- **Botão sobreposto no formato do botão do Discord:** o overlay agora desenha um **botão retangular** (padrão **84×30 px**, cinza-escuro, cantos arredondados, ícone branco) em vez de um círculo, para encaixar no botão de transmissão do Discord e o clique cair no lugar certo. No modo **Ajustar âncoras** ele pode ser movido e **redimensionado pela alça do canto** para ficar exatamente do tamanho do botão real.
- **Atualização automática pelo GitHub:** o app verifica a última Release deste repositório no máximo 1× a cada 24 h, mostra o aviso no painel/bandeja, baixa o ZIP com progresso, confere tamanho e SHA-256 contra o *digest* da Release, instala e reabre já atualizado. Também há verificação manual em **Configurações → Atualizações (GitHub)** e o botão **Página da release**.

## Baixar e executar

1. Abra a página de [Releases](../../releases/latest) e baixe o ZIP mais recente (`LiveNowDC-vX.Y.Z-win32-x64.zip`).
2. Extraia o ZIP para uma pasta de sua preferência.
3. Execute **`LiveNowDC.exe`**. Não separe o executável da pasta `resources\` que vem junto.
4. **Requisitos:** Windows 10/11 x64 e o **Discord Desktop** (o Discord no navegador não é usado). Não é preciso instalar Node, .NET, Electron nem qualquer outro programa — o pacote é portátil.
5. O executável não tem assinatura digital paga; se o Windows SmartScreen mostrar um aviso, clique em **Mais informações → Executar assim mesmo**.

> As salas online só fazem conexões de saída (PeerJS/STUN/TURN), então normalmente não precisam de liberação no Firewall. Se você usar um convite/servidor próprio com relay WebSocket, permita o `LiveNowDC.exe` apenas em **Redes privadas**.

## Como usar em 3 passos

1. **Encaixe o botão e a área do vídeo:** abra o Discord Desktop (não minimizado), abra o LiveNowDC e clique em **Ajustar âncoras**. Arraste o botão azul até o botão de transmissão do Discord e use a alça do canto para deixá-lo do mesmo tamanho (o rótulo mostra a medida, ex.: `Botão de compartilhar · 84 × 30 px`). Leve a área verde até o palco onde o vídeo aparece e clique em **Salvar e concluir**. As posições acompanham o tamanho da janela.
2. **Crie a sala e mande o convite:** no painel, em **Sala**, clique em **Criar sala** e depois em **Copiar convite**. O convite é só o código:
   ```text
   LiveNowDC — convite para a sala
   Código: ABC234
   ```
   Envie para a outra pessoa (WhatsApp, Discord, etc.). Se o código já estiver em uso, clique em **Gerar outro**.
3. **Convidado entra / host transmite:** o convidado abre **Sala → Entrar na sala**, cola o convite (ou só o código) e clica em **Entrar na sala**. Com o Discord em primeiro plano, o host clica no botão sobreposto, escolhe a tela ou janela, a qualidade (`1080p • 60 fps` é o padrão) e **Iniciar transmissão**. O vídeo aparece na área ancorada para o host (prévia local) e para os convidados (ao vivo), com estatísticas e controles ao passar o mouse.

## Atualização automática

- **Ao iniciar:** no máximo 1× a cada 24 h, o app consulta a última Release pública deste repositório pela API pública do GitHub (sem token e sem telemetria). Se houver versão nova, aparece um balão na bandeja e uma faixa no painel com **Atualizar agora**.
- **Manual:** painel → **Configurações → Atualizações (GitHub)** → **Verificar atualizações**, ou menu da bandeja → **Verificar atualizações…**. O cartão mostra versão atual, última versão, data, notas da Release e os botões **Baixar e instalar agora** / **Página da release**.
- **Download e instalação:** o ZIP é baixado com barra de progresso para `%APPDATA%\LiveNowDC\updates\` e conferido (tamanho + SHA-256 contra o digest da Release). Depois o app fecha, um script oculto extrai o ZIP, valida `version.json`/`LiveNowDC.exe`/`resources\app.asar`, copia os arquivos para a pasta do app e reabre `LiveNowDC.exe --updated-to vX.Y.Z`. Ao voltar, o painel avisa que o app foi atualizado.
- **Se algo falhar:** o ZIP é descartado, o erro aparece no painel e o log fica em `%APPDATA%\LiveNowDC\updates\last-update.log`. Se a pasta do app não permitir gravação, use o botão **Página da release**, feche o app e substitua a pasta manualmente (o `settings.json` fica em `%APPDATA%\LiveNowDC`, não na pasta do app).
- Dá para desligar a verificação ao iniciar e trocar o repositório de atualizações (`dono/repo`) no próprio cartão de atualizações.

## O que o app faz

- **Máscara transparente ancorada ao Discord:** desenha apenas o botão sobre o botão de transmissão, a folha de opções ligada a ele e a área de vídeo no palco da transmissão. O resto do Discord continua recebendo os cliques normalmente.
- **Condicionado à janela do Discord:** o overlay some quando outra janela fica em primeiro plano e volta ao retornar para o Discord; se o Discord for minimizado, ele some. A opção “Fixar overlay sempre visível” existe, mas vem desligada.
- **Responsivo:** o botão mantém o tamanho em pixels (84×30 por padrão, ajustável) e o centro acompanha a proporção da janela; a área de vídeo também acompanha o tamanho da janela. O vídeo mantém a proporção original (16:9, 16:10 etc.) com barras pretas quando necessário.
- **Salas online para até 6 espectadores:** o host transmite para cada convidado por WebRTC (topologia em estrela). Presets `1080p60` (padrão, até 12 Mbps por espectador), `1080p30`, `720p60` e `720p30`; preferência por H.264 (aceleração por hardware quando disponível), com VP9, VP8 e AV1 como alternativas; estatísticas reais de resolução, fps, bitrate, codec, latência e quadros.
- **Conexões entre redes diferentes:** STUN ligado por padrão (`stun:stun.l.google.com:19302`) e TURN opcional configurável em **Configurações → Conexões online** para redes com NAT restritivo.

## Privacidade

- **Sem telemetria, sem conta, sem login e sem injeção no Discord.** O app não lê mensagens, não se conecta à sua conta e não modifica os arquivos do Discord.
- **Salas online:** o código da sala e a sinalização (oferta/resposta SDP e candidatos ICE) passam pelo serviço público PeerJS (`0.peerjs.com`). O vídeo **não** passa por lá nem por servidores STUN/TURN: vai direto do host para cada convidado, criptografado pelo WebRTC (DTLS‑SRTP).
- **Atualizações:** a verificação consulta somente a API pública do GitHub neste repositório e o download vai direto para o asset oficial da Release. Nenhum dado seu é enviado.
- **Arquivos locais:** configurações em `%APPDATA%\LiveNowDC\settings.json`; atualizações em `%APPDATA%\LiveNowDC\updates\`.

## Limitações conhecidas

- **Somente vídeo** (sem áudio do sistema ou microfone): a voz continua pelo próprio Discord.
- **Até 6 espectadores por sala**; o upload do host cresce com o número de espectadores.
- **Salas online dependem de internet e do serviço público PeerJS/STUN:** em redes muito restritivas pode ser necessário configurar TURN. O PeerJS Cloud é um serviço público de terceiros; se ele estiver indisponível, a sala não conecta (o vídeo, quando conecta, continua indo direto entre os participantes).
- **Contexto de chamada:** o app não lê a interface do Discord. O botão sobreposto aparece sempre que o Discord está em primeiro plano; fora de uma chamada, oculte o overlay pela bandeja ou em **Aparência**.
- **Calibração:** mudanças grandes de layout, zoom ou tema do Discord podem exigir refazer o ajuste das âncoras e o tamanho do botão.
- **Atualização automática:** funciona no app empacotado e em pasta gravável; o GitHub limita consultas anônimas (o app consulta no máximo 1×/24 h).
- **Somente Windows x64** (Windows 10/11) com Discord Desktop.

## Problemas comuns

- **O overlay não aparece:** confirme que o Discord Desktop está aberto e não minimizado, que ele é a janela ativa, que o painel do LiveNowDC não está na frente e que **Mostrar overlay sobre o Discord** está ligado em **Aparência** (ou na bandeja).
- **Cliquei no lugar errado / o botão não cobre o botão do Discord:** refaça **Ajustar âncoras** e redimensione o botão azul pela alça do canto para ficar exatamente do tamanho do botão de transmissão do Discord.
- **O convidado não entra na sala online:** confira o código (6 caracteres, sem `I`, `O`, `0` ou `1`), se o host está com a sala aberta e com internet. Se o código já estiver em uso, o host clica em **Gerar outro**. Em redes com NAT muito restritivo, configure **TURN** nos dois lados.
- **O overlay não some ao trocar de janela:** desligue **Fixar overlay sempre visível** em **Aparência** ou na bandeja.
- **A atualização não aparece:** clique em **Configurações → Atualizações (GitHub) → Verificar atualizações**. Se o GitHub limitar as consultas, aguarde ou use **Página da release**.
- **A instalação da atualização falhou:** o ZIP é descartado e a pasta do app não é alterada; veja o erro no painel e o log em `%APPDATA%\LiveNowDC\updates\last-update.log`. Se necessário, baixe o ZIP pela **Página da release**, feche o app e substitua a pasta manualmente.
- **Tela preta em uma janela:** alguns apps com DRM não permitem captura; escolha a tela inteira ou outra janela.

## Aviso de marcas

Discord é uma marca de seus respectivos donos. O LiveNowDC é um projeto independente, sem afiliação, patrocínio ou endosso do Discord. Ele não modifica o aplicativo Discord: apenas mantém uma janela de overlay transparente ancorada à janela do Discord Desktop para oferecer uma forma própria de compartilhar e assistir à tela durante suas chamadas.
