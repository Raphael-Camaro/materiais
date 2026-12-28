# Os 13 prompts do tutorial

Do vídeo [O Claude Opus 5.6 faz a maquete 3D da sua empresa?](https://youtu.be/Z7BCW5D9mXM). Cada bloco tem um botão de copiar no canto direito.

Troque **[NOME DA SUA EMPRESA]** pelo nome que vai na fachada. Os prompts em inglês estão como foram usados no vídeo.

## Passo 1: o pedido

[Ver esta parte no vídeo](https://youtu.be/Z7BCW5D9mXM?t=73)

### 1. O pedido completo

É o pedido do vídeo, arrumado: aqui está em um texto só o que eu pedi em três mensagens.

```text
Monte em Three.js, sem custo, a maquete 3D da sede da [NOME DA SUA EMPRESA]. Quero abrir no navegador e assistir como um filme de drone.

LUGAR: sede de empresa em uma avenida de cidade grande, com prédios em volta, sem copiar nenhum prédio real.

MEDIDAS: térreo, 5 andares e cobertura.

MATERIAIS: fachada inteira de vidro, com estrutura de metal preto. No alto, uma placa horizontal acesa com o nome [NOME DA SUA EMPRESA], que dê para ler de longe. No saguão, parede de madeira ripada, balcão de pedra preta e luminárias amarelas. Na cobertura, deck de madeira, piscina, bar e área de estar.

LUZ: anoitecer, com o céu ainda colorido. Luz amarela marcando cada andar e janelas acesas na cidade.

CÂMERA: um voo de drone de uns 28 segundos, sem corte. 1) Chega pelo alto e mostra a placa. 2) Passa pela cobertura. 3) Desce pela fachada. 4) Entra pela porta e para no saguão.

O QUE FAZER AGORA: crie os arquivos nesta pasta, desenhando tudo por código, sem baixar modelo pronto. Abra no navegador, tire uma imagem da fachada, uma da cobertura e uma do saguão, confira cada uma e só então me mostre as três, com o voo funcionando.
```

### 2. O mesmo pedido, em branco

Para qualquer outro projeto. Preencha o que está entre colchetes e apague o que não usar.

```text
Monte em Three.js a maquete 3D de [O QUE É]. Quero abrir no navegador e girar com o mouse.

LUGAR: [onde fica e o que existe em volta]

MEDIDAS: [comprimento, largura e altura, ou número de andares; o que há em cada parte]

MATERIAIS: [do que são feitos o chão, as paredes e os móveis; as cores]

LUZ: [a hora do dia e de onde vem a luz]

CÂMERA: [por onde ela passa, em ordem, e onde ela para]

O QUE FAZER AGORA: crie os arquivos nesta pasta, desenhando tudo por código. Abra no navegador, tire imagens de três ângulos, confira cada uma e só então me mostre.
```

## Passo 2: o código

[Ver esta parte no vídeo](https://youtu.be/Z7BCW5D9mXM?t=91)

### 3. Abra, olhe e confira

Cole sempre que ele disser que terminou. Foi essa conferência que achou a tela preta no vídeo.

```text
Antes de dizer que terminou, confira o seu trabalho. Abra a página em um navegador, tire imagens de três ângulos e do meio do voo, e olhe cada uma.

Procure: tela preta, objeto flutuando, objeto faltando, câmera atravessando parede e placa que não dá para ler.

Corrija o que achar, tire as imagens de novo e só então me mostre o resultado, com uma lista curta do que você consertou.
```

### 4. Se a tela ficar preta

No vídeo, o Opus fez isso sozinho e achou o erro em dois minutos. Se o seu não fizer, cole este.

```text
A tela ficou preta, ou quase toda preta. Não reescreva tudo.

Desligue um efeito de cada vez (sombra, brilho das luzes, vidro, holograma) e abra de novo depois de cada um, até descobrir qual deles causa o problema.

Confira se algum cálculo dá resultado impossível, como potência de número negativo: o efeito de brilho espalha esse erro pela tela inteira.

Corrija só essa linha e me diga qual era.
```

### 5. Ajustes por conversa

Peça poucas coisas por vez e diga o que não pode mudar.

```text
Ficou bom. Faça só estes ajustes e não mexa no resto:

1. A placa do alto está difícil de ler. Faça uma placa horizontal, maior e acesa, com o nome [NOME DA SUA EMPRESA] inteiro, que dê para ler de longe.
2. No saguão, troque o nome pintado na parede por uma placa de metal com relevo e luz por cima.
3. Ao lado do balcão, ponha um holograma amarelo com a miniatura do prédio.

Depois de cada ajuste, abra, olhe e confira.
```

### 6. As imagens para o próximo passo

O passo 3 começa por estas três imagens.

```text
Salve três imagens em 1920 x 1080, sem botão nem texto na frente: a fachada inteira vista do alto, a cobertura e o saguão.

Escolha ângulos em que a placa com o nome [NOME DA SUA EMPRESA] apareça inteira e legível. Guarde a posição da câmera de cada imagem, para eu poder tirar a mesma foto depois de um ajuste.
```

## Prédio de exemplo

### 7. Mexa no prédio de exemplo

Abra o Claude Code na pasta que você baixou, onde está o exemplo-3d.html.

```text
O arquivo exemplo-3d.html desta pasta é um prédio em 3D feito com Three.js. Leia o código e me explique em cinco linhas como ele funciona.

Depois mude: [o que você quer, por exemplo: 8 andares, fachada azul e um estacionamento ao lado].

Trabalhe em uma cópia do arquivo. Abra no navegador, olhe o resultado e confira antes de me mostrar.
```

## Passo 3: da imagem 3D para a foto, no Flux

[Ver esta parte no vídeo](https://youtu.be/Z7BCW5D9mXM?t=266)

Onde: [Flux 3 no kie.ai](https://kie.ai/flux-3), edição de imagem. Envie a imagem 3D, escolha 16:9 e 1K.

### 8. Foto da fachada

Em português, ele diz: transforme esta imagem 3D em uma foto de arquitetura. Mesmo ângulo e cada objeto no mesmo lugar. Troque os materiais por vidro, aço, LED, letreiro, rua e cidade de verdade. Nada de cara de 3D, de jogo ou de ilustração.

```text
Transform this 3D render into a real photograph taken by a professional architecture photographer. Keep the exact same camera angle, framing, perspective, building shape and position of every object. Replace every computer-generated surface with real materials: real curtain-wall glass reflecting the sunset sky, brushed black steel frame, real empty offices with desks lit by warm light, thin amber LED strips on each slab with soft glow. At the top, a dark metal cladding band carries a real illuminated channel-letter sign: thick fabricated letters with dark metal sides and bright yellow acrylic faces, soft yellow glow on the metal behind them, the same smaller sign on the left side of the building. Above the sign only the glass guard-rail, palms and string lights of the rooftop. Real avenue with real cars, real street trees, real detailed city buildings behind with balconies and thousands of windows, atmospheric haze. Shot at blue hour on a full-frame camera, 35mm lens, tripod, natural film grain, realistic exposure. No 3D render look, no video game look, no illustration, no people, no extra text. The sign must keep exactly the same logo and the same letters [NOME DA SUA EMPRESA].
```

### 9. Foto da cobertura

Em português, ele diz: a mesma regra, com os materiais da cobertura: deck de ipê, água com reflexo e luz por baixo, espreguiçadeiras de tecido, garrafas no bar, cordão de luz e a cidade atrás.

```text
Transform this 3D render into a real photograph taken by a professional architecture photographer. Keep the exact same camera angle, framing, perspective, building shape and position of every object. Replace every computer-generated surface with real materials: real glass guard-rail, weathered dark ipe wood deck with natural grain, real turquoise pool water with refraction and underwater lights, fabric sun loungers, real potted palms, real liquor bottles on the back-lit bar, warm string lights with soft lens glow, a real fire pit with sofas. On the metal band below the deck, a real illuminated channel-letter sign with bright yellow faces. Behind it a real dense metropolitan skyline at blue hour with hundreds of detailed high-rise buildings, thousands of small windows, atmospheric haze, orange and pink band on the horizon. Aerial drone photograph, full-frame camera, 24mm lens, natural film grain, realistic exposure. No 3D render look, no video game look, no illustration, no people, no extra text. The sign must keep exactly the same logo and the same letters [NOME DA SUA EMPRESA].
```

### 10. Foto do saguão

Em português, ele diz: a mesma regra, por dentro: madeira ripada, concreto polido com reflexo, balcão de pedra preta, luminárias, e o logo como placa de alumínio com sombra na parede.

```text
Transform this 3D render into a real photograph taken by a professional architecture photographer. Keep the exact same camera angle, framing, perspective, building shape and position of every object. Replace every computer-generated surface with real materials: real vertical oak wood slats with warm amber cove lighting, real polished dark concrete floor with soft reflections, real black stone reception desk, real yellow pendant lamps, real glass walls with the city at dusk outside, real staircase in steel and wood, real potted plants. The logo on the wood wall is a real physical sign made of thick painted aluminium letters standing off the wall, lit from above, casting soft shadows on the slats. The round machined-metal projector on the left shows a finely detailed glowing amber light projection of the building floating above it. Interior architecture photograph, full-frame camera, 24mm lens, f/5.6, natural film grain, realistic exposure. No 3D render look, no video game look, no illustration, no people, no extra text. The sign must keep exactly the same logo and the same letters [NOME DA SUA EMPRESA].
```

## Passo 3: da foto para o vídeo, no Muse

[Ver esta parte no vídeo](https://youtu.be/Z7BCW5D9mXM?t=340)

Onde: [Muse Video 2 no kie.ai](https://kie.ai/muse-video-2). Envie duas imagens, nesta ordem: a foto (`@Image1`) e o logo da empresa (`@Image2`). Escolha 16:9 e a duração do título.

### 11. Vídeo da fachada, 8 segundos

Em português, ele diz: filmagem de drone, um plano só. Começa no enquadramento da foto, avança devagar até a placa e termina com o nome legível. Mesmo prédio e mesma luz do começo ao fim.

```text
Photorealistic live-action aerial drone footage of the real building shown in @Image1. One continuous shot, no cuts: starting exactly from the framing of @Image1, the drone flies slowly and steadily forward and slightly up towards the top of the building, so the illuminated sign gets bigger, and it ends with the upper half of the building filling the frame, sign fully visible and readable. The sign is a physical channel-letter sign fixed on the dark metal band and shows exactly the logo of @Image2, letters [NOME DA SUA EMPRESA], sharp, stable, never changing shape. Same building, same floors, same street, same dusk light as @Image1 during the whole shot. Cars pass on the avenue below, tree leaves move in the wind, string lights sway softly on the rooftop. Natural film grain, real camera exposure, real glass, wood, stone and steel. No video game look, no CGI look, no people, no extra text, no captions. Sound: soft wind and distant city traffic, no music, no voice.
```

### 12. Vídeo da cobertura, 6 segundos

Em português, ele diz: o drone passa baixo por cima da piscina, em direção ao bar. A água, o fogo e as plantas se mexem. Mesma piscina, mesmo bar, mesma luz.

```text
Photorealistic live-action aerial drone footage of the real rooftop shown in @Image1. One continuous shot, no cuts: starting exactly from the framing of @Image1, the drone flies slowly forward low over the turquoise pool towards the wooden bar with its back-lit bottles and yellow stools, water ripples and reflections moving, the fire in the fire pit flickering, palms and string lights swaying in the breeze, thousands of city windows behind. Same rooftop, same pool, same bar, same sun loungers, same dusk light as @Image1 during the whole shot. If the sign on the metal band appears, it shows exactly the logo of @Image2. Natural film grain, real camera exposure, real glass, wood, stone and steel. No video game look, no CGI look, no people, no extra text, no captions. Sound: soft wind, water, distant city, no music, no voice.
```

### 13. Vídeo do saguão, 8 segundos

Em português, ele diz: a câmera anda na altura dos olhos, passa pelo holograma e vira devagar até o balcão, com o logo na parede.

```text
Photorealistic live-action footage inside the real office lobby shown in @Image1. One continuous gimbal shot, no cuts: starting exactly from the framing of @Image1, the camera glides slowly forward at eye level over the polished dark concrete floor, passes close to the round machined-metal projector on the left, where a finely detailed glowing amber light projection of the building floats and rotates slowly, and then turns gently to the right until it faces the black stone reception desk with the logo sign on the wood wall behind it, and stops there. The sign is made of thick painted metal letters fixed on the wood slats and shows exactly the logo of @Image2, letters [NOME DA SUA EMPRESA], sharp and stable. Same lobby, same wood slats with amber light, same yellow pendant lamps as @Image1 during the whole shot. Natural film grain, real camera exposure, real glass, wood, stone and steel. No video game look, no CGI look, no people, no extra text, no captions. Sound: quiet room tone, soft electronic hum, no music, no voice.
```
