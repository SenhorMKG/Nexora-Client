<p align="center">
  <img src="imagens/nexora.png" alt="Nexora Client: feito para PvP, com mais FPS e mais fluidez" width="100%">
</p>

# Nexora Client

O **Nexora** é um client de Minecraft 1.8.9 feito para quem joga PvP. A promessa é simples: **muito FPS e muita fluidez no seu jogo**, com os mods de PvP que você usa em toda partida e um visual do seu jeito.

Já usa outro client? O Nexora **importa as suas configurações do Lunar Client e do Badlion Client**, e você continua jogando do jeito que está acostumado.

Funciona no **Fabric** e no **Forge**, com launcher próprio para Windows.

### [Baixar o Nexora Client](https://github.com/SenhorMKG/Nexora-Client/releases)

Abra a versão mais recente e baixe o arquivo `Nexora-Client-Setup`.

## Muito FPS e muita fluidez

Desempenho é a prioridade do Nexora. Jogadores, nomes, chunks, partículas e textos são desenhados de um jeito mais leve, sem baixar a qualidade da imagem.

Na versão 1.3.5, o ganho sobre a versão anterior do próprio Nexora foi este:

| Cena | Fabric | Forge |
|---|---|---|
| 63 jogadores por perto | de 500 para **909 FPS** | de 483 para **703 FPS** |
| Combate com 18 jogadores | de 876 para **1.137 FPS** | de 646 para **933 FPS** |
| RAM com 63 jogadores | de 1.626 para **958 MB** | de 2.131 para **1.422 MB** |

<sub>Medido em um Ryzen 7 5700X com RTX 2060, em 1600x900 e sem limite de FPS. O resultado muda com o computador, o servidor, a textura e os outros mods.</sub>

- **Mouse na última hora:** o movimento é lido logo antes de desenhar o quadro. A diferença aparece com limite de FPS ou VSync ligado.
- **Raw Mouse Input:** a câmera segue o mouse, sem a aceleração do Windows.
- **Cliques sem travar:** o jogo não ignora mais os seus cliques quando você clica rápido. O Nexora não clica por você.

## Mods de PvP

- **Na tela:** Keystrokes, CPS, combo, alcance, alvo, armadura, efeitos, flechas e coordenadas.
- **Movimento:** Toggle Sprint e Toggle Sneak.
- **Mira:** 27 prontas, editor de pixels e importação do Lunar Client.
- **Visual de combate:** animações antigas da 1.7, cor de dano, hitboxes e controle do balanço da tela.
- **Campo de visão:** um valor para cada situação, ou fixo.
- **Também tem:** Fullbright, Block Overlay, Zoom, Perspective e Motion Blur.

Cada mod liga e desliga sozinho. Confira as regras do servidor antes de usar.

## Vindo do Lunar ou do Badlion

Em **Configurações > Importar configurações**, o launcher encontra os seus perfis e converte cada opção para a do Nexora.

- **O que vem:** sensibilidade, teclas, FOV, zoom, câmera livre, mira, HUDs com lugar e tamanho, visual e vídeo.
- **Você confere antes:** o resumo mostra o que fica igual, o que é aproximado e o que não tem equivalente.
- **Sem risco:** tudo vai para um perfil novo, e dá para voltar ao de antes. Os arquivos do Lunar e do Badlion só são lidos.

## Do seu jeito

- **Editor de HUD:** arraste, agrupe, mude o tamanho e as cores de cada elemento.
- **Capas grátis,** inclusive animadas, com prévia em 3D na sua skin. Aparecem para quem também usa o Nexora.
- **Menus no tamanho que você quiser,** do inventário à tela de pausa.
- **Fundo do launcher** com a sua imagem ou GIF.
- **Player de mídia:** a música que toca no Windows, dentro do jogo.
- **Perfis:** os mesmos ajustes no Fabric e no Forge, com opção de compartilhar com os amigos.
- **Texturas por código:** envie uma textura ou uma pasta inteira para um amigo com um código de resgate.
- **Sensibilidade do mouse** com multiplicador próprio e calibração, sem aceleração.
- **Amigos e grupos** com conversa, direto no launcher.

## Para jogar

- Windows 10 ou 11, 64 bits.
- Uma conta Microsoft que tenha o **Minecraft: Java Edition**. O Nexora confere isso nos serviços oficiais e não abre sem ela.

## Login

O login é feito no navegador, com a sua conta Microsoft. O launcher nunca vê a sua senha.

## Capas, amigos e o logo

Essas partes usam o serviço online do Nexora. Ele recebe o UUID da conta e uma prova de que ela é original, nunca a senha ou o token. Guarda a capa que você usa, a lista de amigos, os grupos e as mensagens, que não são criptografadas de ponta a ponta. O servidor em que você joga não é enviado.

Para desligar ou apagar os seus dados: **Configurações > Amigos e privacidade** no launcher.

## Atualizações

O launcher procura e baixa as atualizações sozinho, em segundo plano. Elas só são aplicadas com o Minecraft fechado, sem você clicar em nada. Mundos, texturas, contas e configurações não são alterados.

Cada atualização é assinada (Ed25519) e tem o SHA-256 conferido antes de instalar. Se algo falhar, a versão anterior volta sozinha.

Este repositório tem só os arquivos de instalação e de atualização. O código-fonte não fica aqui.

- `updates/stable`: versões estáveis
- `updates/beta`: versões de teste
- [Releases](https://github.com/SenhorMKG/Nexora-Client/releases): os pacotes

---

O Nexora Client não é afiliado à Mojang, à Microsoft, à FabricMC nem ao MinecraftForge. "Minecraft" é marca da Mojang Studios.
