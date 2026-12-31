# Jukebox Party

**Sua festa, sua música, sua fila.**

Uma jukebox colaborativa para festas: o organizador cria uma sala, compartilha o link ou o QR Code, e os convidados pedem músicas pelo próprio celular. A fila toca no Spotify do organizador.

**Acesse:** https://rubenbruno89.github.io/jukebox/

## Como funciona

1. O organizador cria a festa e conecta o Spotify.
2. Os convidados entram pelo link ou QR Code, sem instalar nada.
3. Cada um busca e pede músicas, que entram na fila.
4. A fila toca em ordem, direto no Spotify do organizador.

## Funcionalidades

- Fila colaborativa com limite de pedidos por pessoa (1 a 20)
- Busca no catálogo do Spotify feita pelo próprio convidado
- QR Code e compartilhamento por WhatsApp e Telegram
- Nome, recado e capa personalizados para cada festa
- Capa da música e progresso em tempo real para todos
- Auto-avanço: quando uma música termina, a próxima começa sozinha
- Se a fila acabar, o próximo pedido começa a tocar automaticamente
- O organizador pode pausar, pular, reordenar a fila e moderar pedidos
- Pausar e liberar novos pedidos a qualquer momento
- Bloqueio de participantes e remoção de pedidos
- Convidados podem remover os próprios pedidos
- Reconexão automática dos convidados
- A tela do organizador permanece acesa (quando o navegador permite)
- Layout adaptado para celular e computador

Tudo direto no navegador: sem app, sem cadastro e sem custo.

## Requisitos

- **Organizador:** conta Spotify **Premium** (necessária para controlar a reprodução) e um Client ID do Spotify (veja abaixo)
- **Convidados:** apenas um navegador com internet — não precisam de Spotify

Qualquer pessoa pode organizar uma festa nesta mesma página, desde que tenha Spotify Premium e seu próprio Client ID.

## Criando uma festa (organizador)

### 1. Crie seu app no Spotify

1. Acesse o [Dashboard do Spotify para Desenvolvedores](https://developer.spotify.com/dashboard) e faça login.
2. Clique em **Create app** e escolha um nome qualquer.
3. Em **Redirect URI**, adicione exatamente: `https://rubenbruno89.github.io/jukebox/`
4. Em **User Management**, adicione sua conta Spotify (enquanto o app estiver em modo de desenvolvimento, apenas usuários cadastrados podem conectar).
5. Copie o **Client ID** do app.

### 2. Abra a festa

1. Acesse https://rubenbruno89.github.io/jukebox/
2. Preencha o nome da festa, um recado (opcional) e uma capa (opcional).
3. Cole o Client ID e toque em **Criar festa**.
4. Toque em **Conectar Spotify** e autorize o acesso.
5. Compartilhe o QR Code ou o link com os convidados.

## Entrando em uma festa (convidado)

1. Abra o link recebido ou escaneie o QR Code.
2. Digite um apelido.
3. Busque a música e toque em **Pedir**.

A música entra na fila e toca no aparelho do organizador.

## Limitações

- A página do organizador precisa **ficar aberta** durante toda a festa: é ela que guarda a fila e controla a reprodução.
- O Spotify precisa estar aberto em algum aparelho do organizador antes da primeira música tocar.
- Os dados da festa ficam salvos apenas no navegador do organizador.
- O bloqueio de participantes é simples: quem limpa os dados do navegador consegue entrar novamente.
- Apps do Spotify em modo de desenvolvimento aceitam apenas usuários adicionados manualmente.

## Tecnologias

- HTML, CSS e JavaScript puros, em um único arquivo, sem build
- [Spotify Web API](https://developer.spotify.com/documentation/web-api) — busca e controle da reprodução
- [PeerJS](https://peerjs.com/) — comunicação em tempo real entre organizador e convidados
- [qrcodejs](https://github.com/davidshimjs/qrcodejs) — geração do QR Code

## Hospedando sua própria cópia

1. Faça um fork ou copie este repositório.
2. Ative o GitHub Pages em **Settings → Pages** (branch `main`).
3. Ao criar seu app no Spotify, use a URL da **sua** página como Redirect URI — ela precisa ser idêntica, caractere por caractere.
4. O HTTPS é obrigatório para o login com o Spotify (o GitHub Pages já fornece).
