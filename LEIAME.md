# Guia de Plantas em RA – passo a passo

O projeto já está completo: o `targets.mind` foi gerado com as suas 5 fotos e o reconhecimento das 5 foi testado.

## Conteúdo da pasta
- `index.html` – a aplicação de Realidade Aumentada (A-Frame + MindAR)
- `targets.mind` – as 5 fotos compiladas como alvos (Image Targets)
- `paineis/` – os painéis de informação que aparecem em RA
- `cartoes/` – as 5 fotos que servem de "cartão" para apontar o celular (e um PDF para imprimir)

Ordem dos alvos: 0 Erva-doce, 1 Bromélia, 2 Orquídea, 3 Hortelã, 4 Jade.

## 1. Publicar no GitHub Pages (10 a 15 min)
1. No GitHub, crie um repositório **público**, por exemplo `guia-plantas-ra`.
2. Clique em **Add file → Upload files** e arraste `index.html`, `targets.mind` e as pastas `paineis` e `cartoes`. Clique em **Commit changes**.
3. Vá em **Settings → Pages**. Em *Source*, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)**, e salve.
4. Em 1 a 2 minutos aparece o link: `https://SEU-USUARIO.github.io/guia-plantas-ra/`

## 2. Mostrar os cartões
- Abra as fotos da pasta `cartoes` na tela do PC (uma por vez, em tela cheia e com brilho alto) **ou** imprima `cartoes_para_imprimir.pdf`.
- Precisam ser **exatamente estas fotos**: o app reconhece a imagem, não a planta ao vivo.

## 3. Testar e gravar no celular Android
1. Abra o link no **Chrome** do celular e permita o uso da câmera.
2. Aponte para cada cartão, a uns 30 a 50 cm de distância: o painel da planta aparece por cima, com animação, e a barra de baixo mostra o nome dela.
3. Grave a tela com o gravador nativo do Android, **com o microfone ligado**, explicando (roteiro abaixo). **Sem música de fundo.**
4. Dica para o vídeo: comece mostrando a planta de verdade e depois o cartão dela sendo reconhecido.

## 4. YouTube e entrega
- Envie o vídeo ao YouTube (pode ser como "Não listado") e entregue o link no AVA, em Trabalhos.

---

## Roteiro de fala (2 a 3 minutos)

**Abertura (15 s)**
"Olá, meu nome é Johnes Nunes, RU 3710143. Este é o meu protótipo de Realidade Aumentada para a disciplina de Realidade Virtual e Aumentada: o Guia de Plantas em RA."

**Problema e utilidade (30 s)**
"Aqui em casa temos várias plantas: erva-doce, bromélias e orquídeas nas árvores, hortelã e jade. Quem não conhece não sabe como cuidar de cada uma: quanto sol ela precisa, de quanto em quanto tempo regar, se é tóxica para animais. O app resolve isso: você aponta o celular para o cartão da planta, e as informações de cuidado aparecem na tela. Serve, por exemplo, para alguém que vai cuidar das plantas enquanto o dono viaja, ou como plaquinha inteligente num jardim ou num viveiro."

**Como foi feito (40 s)**
"O projeto é uma aplicação de RA para a web, feita com as bibliotecas A-Frame e MindAR. Ela roda direto no navegador do celular, sem instalar nada. Funciona por rastreamento de imagem, o mesmo conceito de Image Target do Vuforia: fotografei cada planta, compilei as fotos num arquivo de alvos, e cada alvo tem um painel 3D ancorado nele. Quando a câmera reconhece a imagem, o evento targetFound dispara, o painel aparece com uma animação e a barra de status mostra o nome da planta. Quando a imagem sai da câmera, o evento targetLost esconde o painel."

**Demonstração (60 a 90 s)**
Mostre a planta real e depois aponte para o cartão dela. Faça isso com 3 ou 4 plantas e leia um destaque de cada:
- Bromélia: "aqui ele alerta para trocar a água do copo central, por causa da dengue".
- Jade: "aqui avisa que ela é tóxica para cães e gatos".
- Hortelã: "aqui a dica de plantar em vaso separado, porque ela se espalha".
- Mostre também que, ao tirar a câmera do cartão, o painel some e a barra volta a pedir um cartão.

**Encerramento (15 s)**
"Como próximo passo, o app poderia identificar a espécie direto pela foto da planta, usando uma API de reconhecimento de plantas. Obrigado!"
