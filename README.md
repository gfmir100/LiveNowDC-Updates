<p align="center">
  <img src="assets/icon.png" width="128" alt="Ícone do LiveNowDC">
</p>

<h1 align="center">LiveNowDC</h1>

<p align="center">Overlay de transmissão de tela ancorado ao Discord Desktop, com salas online simples e transmissão WebRTC ponto a ponto de até 1080p a 60 fps.</p>

<p align="center">
  <a href="https://github.com/gfmir100/LiveNowDC-Updates/releases/latest"><strong>⬇️ Baixar a versão mais recente (v1.2.0)</strong></a>
</p>

---

## Sobre este repositório

Este é o **canal público de atualizações e downloads** do LiveNowDC.

- Aqui ficam **somente os pacotes prontos** (Releases), este README e o ícone.
- O **código-fonte é privado** e não é publicado neste repositório.
- Cada nova versão é publicada como uma Release com o arquivo `LiveNowDC-vX.Y.Z-win32-x64.zip`. O próprio app consulta a última Release daqui para se atualizar (veja **Atualização automática**).

## Versão atual — v1.2.0

| Item | Valor |
| --- | --- |
| Download direto | [LiveNowDC-v1.2.0-win32-x64.zip](https://github.com/gfmir100/LiveNowDC-Updates/releases/download/v1.2.0/LiveNowDC-v1.2.0-win32-x64.zip) |
| Tamanho do ZIP | 158,0 MB (165.636.098 bytes) |
| SHA-256 do ZIP | `aefafdaff87462bb13f1596e0c0ce7a943fa87e18ff2ee4d9bd5ba08a815c328` |
| Requisitos | Windows 10/11 x64 · Discord Desktop |
| Conteúdo | `LiveNowDC.exe`, `resources\` (app, `WindowTracker.exe`, Electron com suporte a PeerJS/WebRTC), `server\`, `version.json`, `README.md`, `RELEASE_NOTES.md` |

Para conferir o arquivo baixado no PowerShell:

```powershell
Get-FileHash .\LiveNowDC-v1.2.0-win32-x64.zip -Algorithm SHA256
```

O resultado deve ser o SHA-256 da tabela acima (o mesmo *digest* `sha256:aefafdaf...` informado na Release e conferido pelo atualizador automático).

> **Quem já usa o LiveNowDC:** a partir da v1.1.0, a atualização é feita **dentro do próprio app**, sem abrir link externo e sem baixar nada por fora — ao encontrar a v1.2.0, o app baixa o pacote em segundo plano e basta clicar em **Reiniciar e atualizar agora**. Quem ainda estiver na v1.0.0 baixa o ZIP novo uma única vez.

## Novidades da v1.2.0

- **Entrar na sala direto pelo botão sobreposto (sem abrir o painel):** a folha que abre ao clicar no botão, quando não há sala, agora tem o campo **Entrar na sala de alguém** e o botão **Entrar** (também funciona com `Enter`).
  - Digite/cole o convite inteiro ou só o código de 6 caracteres; o código é validado ali mesmo (mostrando o erro na própria folha se estiver inválido) e a sala abre direto no overlay.
  - O botão **Criar sala e transmitir** continua na mesma folha, como ação secundária.
- **Atualização automática direto pelo app, sem link externo e sem download manual:**
  - ao encontrar versão nova na verificação silenciosa (no máximo 1×/24 h) ou manual, o app **baixa o ZIP automaticamente em segundo plano**, com barra de progresso na faixa e no cartão de atualizações;
  - ao terminar, confere **tamanho e SHA-256** contra o digest da Release e valida `version.json`, `LiveNowDC.exe` e `resources\app.asar`; o botão principal vira **Reiniciar e atualizar agora** — um clique fecha o app, aplica a atualização por um script PowerShell oculto e reabre já na versão nova (`--updated-to vX.Y.Z`), com o aviso “LiveNowDC atualizado”;
  - se o app for fechado antes de reiniciar, o pacote já verificado fica guardado em `%APPDATA%\LiveNowDC\updates\` (`pending-update.json` + ZIP) e é **reaproveitado na próxima abertura sem baixar de novo**;
  - em falha, o ZIP é descartado, o erro aparece no painel e o botão **Tentar novamente** refaz o processo; a **Página da release (alternativa)** só aparece nos casos raros em que a instalação pelo app não é possível (ex.: pasta do app sem permissão de gravação).
- **Continua da 1.1.0:** salas online simples (criar sala → mandar o convite com código → entrar, entre redes diferentes), botão sobreposto retangular no formato do botão do Discord (84×30 px por padrão, móvel e redimensionável na calibração) e transmissão WebRTC ponto a ponto até 1080p60.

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
3. **Convidado entra / host transmite:** com o Discord em primeiro plano, o convidado clica no botão sobreposto, digita/cola o convite (ou só o código) no campo **Entrar na sala de alguém** e clica em **Entrar** — entra ali mesmo no overlay, sem abrir o painel. (O painel → **Sala** também tem o campo **Cole o convite ou digite o código** → **Entrar na sala**.) Com a sala aberta, o host escolhe a tela ou janela, a qualidade (`1080p • 60 fps` é o padrão) e **Iniciar transmissão**. O vídeo aparece na área ancorada para o host (prévia local) e para os convidados (ao vivo), com estatísticas e controles ao passar o mouse.

## Atualização automática

- **Direto pelo app:** o LiveNowDC não manda você abrir links nem baixar arquivos externos. Ao encontrar versão nova, ele baixa o pacote, valida e só pede um clique em **Reiniciar e atualizar agora**.
- **Ao iniciar:** no máximo 1× a cada 24 h, o app consulta a última Release pública deste repositório pela API pública do GitHub (sem token e sem telemetria). Se houver versão nova, começa a baixar em segundo plano e, ao terminar, mostra um balão na bandeja e uma faixa no painel com **Reiniciar e atualizar agora**.
- **Manual:** painel → **Configurações → Atualizações automáticas (GitHub)** → **Verificar atualizações**, ou menu da bandeja → **Verificar atualizações…**. O cartão mostra versão atual, última versão, data e notas da Release; havendo versão nova, o download começa sozinho com progresso e o botão fica **Reiniciar e atualizar agora** (em erro, **Tentar novamente**).
- **Download e instalação:** o ZIP é baixado com barra de progresso para `%APPDATA%\LiveNowDC\updates\` e conferido (tamanho + SHA-256 contra o digest da Release). Ao clicar em **Reiniciar e atualizar agora**, o app fecha, um script oculto extrai o ZIP, valida `version.json`/`LiveNowDC.exe`/`resources\app.asar`, copia os arquivos para a pasta do app e reabre `LiveNowDC.exe --updated-to vX.Y.Z`. Ao voltar, o painel avisa que o app foi atualizado.
- **Se o app for fechado antes de reiniciar:** o ZIP já verificado e o marcador `pending-update.json` são mantidos e reaproveitados na próxima abertura, sem baixar de novo (e a verificação ao abrir não fica presa ao intervalo de 24 h).
- **Se algo falhar:** o ZIP é descartado, o erro aparece no painel e o log fica em `%APPDATA%\LiveNowDC\updates\last-update.log`. Se a pasta do app não permitir gravação, use o botão **Página da release (alternativa)**, feche o app e substitua a pasta manualmente (o `settings.json` fica em `%APPDATA%\LiveNowDC`, não na pasta do app).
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
- **Atualização automática:** funciona no app empacotado e em pasta gravável; o GitHub limita consultas anônimas (o app consulta no máximo 1×/24 h). Em pasta sem permissão de gravação, a página da release fica como alternativa.
- **Somente Windows x64** (Windows 10/11) com Discord Desktop.

## Problemas comuns

- **O overlay não aparece:** confirme que o Discord Desktop está aberto e não minimizado, que ele é a janela ativa, que o painel do LiveNowDC não está na frente e que **Mostrar overlay sobre o Discord** está ligado em **Aparência** (ou na bandeja).
- **Cliquei no lugar errado / o botão não cobre o botão do Discord:** refaça **Ajustar âncoras** e redimensione o botão azul pela alça do canto para ficar exatamente do tamanho do botão de transmissão do Discord.
- **O convidado não entra na sala online:** confira o código (6 caracteres, sem `I`, `O`, `0` ou `1`), se o host está com a sala aberta e com internet. Se o código já estiver em uso, o host clica em **Gerar outro**. Em redes com NAT muito restritivo, configure **TURN** nos dois lados. O convidado pode entrar direto pelo botão sobreposto, digitando o código no campo **Entrar na sala de alguém**, ou pelo painel → **Sala**.
- **O overlay não some ao trocar de janela:** desligue **Fixar overlay sempre visível** em **Aparência** ou na bandeja.
- **A atualização não aparece:** clique em **Configurações → Atualizações automáticas (GitHub) → Verificar atualizações**. Se o GitHub limitar as consultas, aguarde e tente de novo.
- **A atualização foi baixada mas não instalou:** clique em **Reiniciar e atualizar agora** ou **Tentar novamente**. Se ainda falhar, o ZIP é descartado e a pasta do app não é alterada; veja o erro no painel e o log em `%APPDATA%\LiveNowDC\updates\last-update.log`. Só se a pasta não permitir gravação use a **Página da release (alternativa)**, feche o app e substitua a pasta manualmente.
- **Tela preta em uma janela:** alguns apps com DRM não permitem captura; escolha a tela inteira ou outra janela.

## Aviso de marcas

Discord é uma marca de seus respectivos donos. O LiveNowDC é um projeto independente, sem afiliação, patrocínio ou endosso do Discord. Ele não modifica o aplicativo Discord: apenas mantém uma janela de overlay transparente ancorada à janela do Discord Desktop para oferecer uma forma própria de compartilhar e assistir à tela durante suas chamadas.
