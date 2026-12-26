# Nexora Client

Client de Minecraft 1.8.9 para Windows, com launcher próprio, Fabric e Forge.

Este repositório tem só os arquivos de instalação e de atualização. O código-fonte não fica aqui.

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

- `updates/stable`: versões estáveis
- `updates/beta`: versões de teste
- [Releases](https://github.com/SenhorMKG/Nexora-Client/releases): os pacotes

---

O Nexora Client não é afiliado à Mojang, à Microsoft, à FabricMC nem ao MinecraftForge. "Minecraft" é marca da Mojang Studios.
