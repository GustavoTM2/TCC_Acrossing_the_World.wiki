# Itália — Ecos da Arte

Sofia explora um cenário inspirado em Veneza. O guia apresenta as praças italianas, a Roma antiga e o Renascimento. A missão continua na pizzaria do chef Marco com dois pedidos.

## Percurso

1. Converse com o guia na rua usando **E** ou **Enter**.
2. Procure a porta com dois assentos ao lado e entre na pizzaria.
3. Converse com Marco e prepare uma **Margherita** e uma pizza de **calabresa com cebola**. Os dois pedidos compartilham dois minutos, incluindo o forno.
4. Siga as quantidades da receita na tela, retire cada pizza do forno na faixa verde, coloque-a na caixa e corte a Margherita em seis fatias e a de calabresa em oito. É preciso obter pelo menos **7/10 em cada pedido**.
5. Receba a **miniatura da Ferrari F40**. Escolha **Continuar Explorando** ou **Voltar ao Menu**. Se continuar, converse novamente com Marco antes de sair do restaurante.

Use o mouse para preparar as pizzas. O cenário da rua e o interior do restaurante foram integrados à versão de [26/11/2026](https://github.com/GustavoTM2/TCC_Acrossing_the_World/commit/a592ac7c11189e28598f32fdee594af86524265c).

| Ambiente | Cena |
|---|---|
| Rua | `Assets/TCCItalia/Cenas/ITALIA_RUA.unity` |
| Restaurante | `Assets/TCCItalia/Cenas/ITALIA_RESTAURANTE.unity` |

[Lógica da fase e do minigame](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Assets/TCCItalia/Programacao/ItaliaFase.cs)

## Exploração e interação no restaurante

Segure o botão direito do mouse e mova-o para girar a câmera. R centraliza a câmera; mantenha 1, 2 ou 3 pressionado para observar as TVs, o quadro da corrida ou o quadro da equipe. Solte a tecla para retornar à exploração. As quatro TVs exibem conteúdos distintos; uma reproduz um vídeo sem áudio. A preparação das pizzas utiliza Raycast para identificar as áreas de interação, mantendo a mecânica de arrastar e preparar os ingredientes.

Veja as alterações e limites da validação em [Bugs e melhorias](https://github.com/GustavoTM2/TCC_Acrossing_the_World/wiki/Bugs-e-Melhorias).
