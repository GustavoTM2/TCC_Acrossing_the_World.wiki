# Brasil — Praia do Rio de Janeiro

A fase brasileira está na etapa de exploração inicial. **Lucas já caminha pela praia**, com câmera em 2,5D, animação e uma área delimitada.

## O que está implementado

- Cena jogável em `Assets/TCCBrasil/Scenes/Brasil_Praia_Jogavel.unity`.
- Movimento lateral e em profundidade com `CharacterController`.
- Gravidade, contato com o chão e colisão.
- Modelo e animação de caminhada fornecidos pela equipe.
- Quatro paredes invisíveis, delimitando aproximadamente 50 metros de extensão e 8 metros de profundidade.
- Câmera de acompanhamento e instruções de movimento na tela.

A cena jogável deriva do cenário `Assets/Scenes/brasil.unity`, preservando a cena original.

## Desafio planejado

O primeiro minigame será um campeonato de embaixadinhas. A proposta definida é apertar **Espaço no momento certo** para manter a bola no ar e completar **dez embaixadinhas consecutivas**.

Essa mecânica ainda não está implementada. O modelo de Lucas foi fornecido, mas não foi recebida uma animação específica de embaixadinha.

Também estão previstas a presença do guia, outro personagem brasileiro, os diálogos e a tela de prêmio. Chão e escala dos elementos ainda serão revisados.

## Como demonstrar agora

Abra a cena, entre em Play e use **A/D e W/S**, ou as setas. Apresente a caminhada, a animação e a limitação da área. Espaço e E não iniciam minigame ou conversa nesta entrega.

[Registro técnico da exploração](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Docs/BRASIL_EXPLORACAO.md)
