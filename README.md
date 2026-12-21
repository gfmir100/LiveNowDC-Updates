<p align="center">
  <img src="assets/icon.png" width="128" alt="Ícone do LiveNowDC">
</p>

<h1 align="center">LiveNowDC</h1>

<p align="center">Overlay de transmissão de tela ancorado ao Discord Desktop, com salas online simples e transmissão WebRTC ponto a ponto de até 1080p a 60 fps.</p>

<p align="center">
  <a href="https://github.com/gfmir100/LiveNowDC-Updates/releases/latest"><strong>⬇️ Baixar a versão mais recente (v1.3.0)</strong></a>
</p>

---

## Sobre este repositório

Este é o **canal público de atualizações e downloads** do LiveNowDC.

- Aqui ficam **somente os pacotes prontos** (Releases), este README e o ícone.
- O **código-fonte é privado** e não é publicado neste repositório.
- Cada nova versão é publicada como uma Release com o arquivo `LiveNowDC-vX.Y.Z-win32-x64.zip`. O próprio app consulta a última Release daqui para se atualizar (veja **Atualização automática**).

## Versão atual — v1.3.0

| Item | Valor |
| --- | --- |
| Download direto | [LiveNowDC-v1.3.0-win32-x64.zip](https://github.com/gfmir100/LiveNowDC-Updates/releases/download/v1.3.0/LiveNowDC-v1.3.0-win32-x64.zip) |
| Tamanho do ZIP | 158,0 MB (165.639.804 bytes) |
| SHA-256 do ZIP | `0aef85bfa187172c20a9aa3d9b79e452141d309dfb0b903a58967ae180adaae5` |
| Requisitos | Windows 10/11 x64 · Discord Desktop |
| Conteúdo | `LiveNowDC.exe`, `resources\` (app, `WindowTracker.exe`, Electron com suporte a PeerJS/WebRTC), `server\`, `version.json`, `README.md`, `RELEASE_NOTES.md` |

Para conferir o arquivo baixado no PowerShell:

```powershell
Get-FileHash .\LiveNowDC-v1.3.0-win32-x64.zip -Algorithm SHA256
```

O resultado deve ser o SHA-256 da tabela acima (o mesmo *digest* `sha256:0aef85bf...` informado na Release e conferido pelo atualizador automático).

> **Quem já usa o LiveNowDC:** quem está na v1.2.0 ou anterior recebe a v1.3.0 **dentro do próprio app**, sem abrir link externo nem baixar nada por fora — basta clicar em **Reiniciar e atualizar agora** / **Atualizar agora**. Quem ainda estiver na v1.0.0 baixa o ZIP novo uma única vez.

## Novidades da v1.3.0

- **Convidados também transmitem na mesma sala (um por vez):** não é só o host. Quem entrou para assistir pode compartilhar a própria tela com todos os outros participantes, sem sair da sala e sem criar outra.
  - Na folha do botão sobreposto, o convidado agora vê **Transmitir minha tela** (ou **Transmitir minha tela também** quando já está assistindo a alguém). Ao clicar, escolhe a tela/janela e a qualidade na mesma folha do host e inicia a transmissão.
  - O vídeo vai direto de quem transmite para cada espectador por WebRTC: quando quem transmite é um convidado, o host recebe direto e os demais convidados recebem com a sinalização encaminhada pelo host — **o vídeo não passa pelo host**.
  - **Troca de apresentador sem encerrar a sala:** se alguém começa a transmitir enquanto outra pessoa já transmite (o host ou outro convidado), a nova transmissão assume automaticamente; quem estava transmitindo para de capturar e passa a assistir, e os espectadores trocam para o novo vídeo.
  - Quem está transmitindo vê a **prévia local** com **Transmitindo**, estatísticas e **Parar transmissão** (no vídeo e na folha); quem assiste vê **Ao vivo** e o nome de quem transmite nos detalhes. A folha de quem está assistindo mostra quem está transmitindo e permite assumir a transmissão.
  - **Parar transmissão** encerra só a transmissão da pessoa (a sala continua); sair da sala ou o host encerrar a sala interrompe a transmissão de quem estava transmitindo e avisa os demais.
  - Disponível nas **salas online** (convites só com código). Em convites antigos com `Servidor: ...` (relay legado), apenas o host transmite.
- **Painel atualizado:** os selos e dicas mostram **Transmitindo**, **Assistindo**, **Sala aberta** ou **Conectado** conforme o papel de cada um, deixando claro que o participante pode assistir e transmitir.
- **Continua da v1.2.0:** entrar na sala direto pelo botão sobreposto (código/convite + **Entrar**, sem abrir o painel) e atualização automática toda dentro do app (**Reiniciar e atualizar agora**, com download em segundo plano, validação de tamanho/SHA-256 e reaproveitamento do pacote pendente).
- **Continua da v1.1.0:** salas online simples (criar sala → mandar o convite com código → entrar, entre redes diferentes), botão sobreposto retangular no formato do botão do Discord (84×30 px por padrão, móvel e redimensionável na calibração) e transmissão WebRTC ponto a ponto até 1080p60.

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
3. **Entrem na sala, assistam e transmitam:** com o Discord em primeiro plano, quem entra clica no botão sobreposto, digita/cola o convite (ou só o código) no campo **Entrar na sala de alguém** e clica em **Entrar** — entra ali mesmo no overlay, sem abrir o painel. Para transmitir, qualquer participante (host ou convidado) escolhe a tela/janela, a qualidade (`1080p • 60 fps` é o padrão) e **Iniciar transmissão**; no convidado, basta clicar em **Transmitir minha tela** na folha. O vídeo aparece na área ancorada para quem transmite (prévia local) e para os demais (ao vivo), com estatísticas e controles ao passar o mouse. Se alguém começar a transmitir enquanto outra pessoa transmite, a nova transmissão assume e a anterior para automaticamente.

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
- **Salas online para até 6 convidados (7 pessoas com o host):** qualquer participante pode transmitir, uma transmissão ativa por vez, com topologia em estrela (um fluxo WebRTC por espectador). Presets `1080p60` (padrão, até 12 Mbps por espectador), `1080p30`, `720p60` e `720p30`; preferência por H.264 (aceleração por hardware quando disponível), com VP9, VP8 e AV1 como alternativas; estatísticas reais de resolução, fps, bitrate, codec, latência e quadros.
- **Conexões entre redes diferentes:** STUN ligado por padrão (`stun:stun.l.google.com:19302`) e TURN opcional configurável em **Configurações → Conexões online** para redes com NAT restritivo.

## Privacidade

- **Sem telemetria, sem conta, sem login e sem injeção no Discord.** O app não lê mensagens, não se conecta à sua conta e não modifica os arquivos do Discord.
- **Salas online:** o código da sala e a sinalização (oferta/resposta SDP e candidatos ICE) passam pelo serviço público PeerJS (`0.peerjs.com`), com o host encaminhando ofertas/respostas/ICE entre convidados quando quem transmite é um convidado. O vídeo **não** passa por lá nem por servidores STUN/TURN: vai direto de quem está transmitindo para cada espectador, criptografado pelo WebRTC (DTLS‑SRTP).
- **Atualizações:** a verificação consulta somente a API pública do GitHub neste repositório e o download vai direto para o asset oficial da Release. Nenhum dado seu é enviado.
- **Arquivos locais:** configurações em `%APPDATA%\LiveNowDC\settings.json`; atualizações em `%APPDATA%\LiveNowDC\updates\`.

## Limitações conhecidas

- **Somente vídeo** (sem áudio do sistema ou microfone): a voz continua pelo próprio Discord.
- **Até 6 convidados por sala (7 pessoas com o host)**; **uma transmissão ativa por vez** e o upload de quem transmite cresce com o número de espectadores.
- **Transmissão de convidados nas salas online:** funciona nas salas online (convites só com código). Em convites antigos com `Servidor: ...` (relay legado), apenas o host transmite.
- **Salas online dependem de internet e do serviço público PeerJS/STUN:** em redes muito restritivas pode ser necessário configurar TURN. O PeerJS Cloud é um serviço público de terceiros; se ele estiver indisponível, a sala não conecta (o vídeo, quando conecta, continua indo direto entre os participantes).
- **Contexto de chamada:** o app não lê a interface do Discord. O botão sobreposto aparece sempre que o Discord está em primeiro plano; fora de uma chamada, oculte o overlay pela bandeja ou em **Aparência**.
- **Calibração:** mudanças grandes de layout, zoom ou tema do Discord podem exigir refazer o ajuste das âncoras e o tamanho do botão.
- **Atualização automática:** funciona no app empacotado e em pasta gravável; o GitHub limita consultas anônimas (o app consulta no máximo 1×/24 h). Em pasta sem permissão de gravação, a página da release fica como alternativa.
- **Somente Windows x64** (Windows 10/11) com Discord Desktop.

## Problemas comuns

- **O overlay não aparece:** confirme que o Discord Desktop está aberto e não minimizado, que ele é a janela ativa, que o painel do LiveNowDC não está na frente e que **Mostrar overlay sobre o Discord** está ligado em **Aparência** (ou na bandeja).
- **Cliquei no lugar errado / o botão não cobre o botão do Discord:** refaça **Ajustar âncoras** e redimensione o botão azul pela alça do canto para ficar exatamente do tamanho do botão de transmissão do Discord.
- **O convidado não entra na sala online:** confira o código (6 caracteres, sem `I`, `O`, `0` ou `1`), se o host está com a sala aberta e com internet. Se o código já estiver em uso, o host clica em **Gerar outro**. Em redes com NAT muito restritivo, configure **TURN** nos dois lados. O convidado pode entrar direto pelo botão sobreposto, digitando o código no campo **Entrar na sala de alguém**, ou pelo painel → **Sala**.
- **O convidado não consegue transmitir:** confirme que a sala é online (convite só com código, sem linha `Servidor:`), que o botão sobreposto está visível com o Discord em primeiro plano e que a folha do convidado mostra **Transmitir minha tela** (ou **Transmitir minha tela também** quando alguém já está transmitindo). Só há uma transmissão ativa por vez: ao iniciar, a sua assume a transmissão e quem estava transmitindo passa a assistir.
- **O overlay não some ao trocar de janela:** desligue **Fixar overlay sempre visível** em **Aparência** ou na bandeja.
- **A atualização não aparece:** clique em **Configurações → Atualizações automáticas (GitHub) → Verificar atualizações**. Se o GitHub limitar as consultas, aguarde e tente de novo.
- **A atualização foi baixada mas não instalou:** clique em **Reiniciar e atualizar agora** ou **Tentar novamente**. Se ainda falhar, o ZIP é descartado e a pasta do app não é alterada; veja o erro no painel e o log em `%APPDATA%\LiveNowDC\updates\last-update.log`. Só se a pasta não permitir gravação use a **Página da release (alternativa)**, feche o app e substitua a pasta manualmente.
- **Tela preta em uma janela:** alguns apps com DRM não permitem captura; escolha a tela inteira ou outra janela.

## Aviso de marcas

Discord é uma marca de seus respectivos donos. O LiveNowDC é um projeto independente, sem afiliação, patrocínio ou endosso do Discord. Ele não modifica o aplicativo Discord: apenas mantém uma janela de overlay transparente ancorada à janela do Discord Desktop para oferecer uma forma própria de compartilhar e assistir à tela durante suas chamadas.
