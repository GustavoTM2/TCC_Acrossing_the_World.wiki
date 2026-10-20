# Egito — Areias do Tempo

Amira explora o exterior de uma pirâmide, recebe orientações da Horizon Travel e entra na construção para conhecer Rami. Ao concluir a conversa, recebe o **Velho Escaravelho**.

## Cenas

| Cena | Arquivo |
|---|---|
| Exterior | `Assets/TCCEgito/Scenes/Egito_Exterior_Jogavel.unity` |
| Interior | `Assets/TCCEgito/Scenes/Egito_Interior_Jogavel.unity` |

## Sequência da missão

**Conversar com o guia → entrar na pirâmide → subir até Rami → concluir o diálogo → receber o escaravelho → continuar explorando.**

O guia apresenta o destino em **cinco caixas de diálogo**. Rami possui **onze caixas**, com temas como o Nilo, a escrita, a construção das pirâmides, a mumificação e o simbolismo do escaravelho, além da parte fictícia da aventura.

As falas foram integradas a partir do roteiro fornecido pela equipe, `Falas_Horizon_Travel.docx`. O conteúdo está centralizado em `EgyptDialogueContent.cs` e aplicado às duas cenas. O documento original permanece uma referência de roteiro; não é necessário copiá-lo para abrir o jogo.

## Exploração e câmera

Amira usa um `CharacterController`, com movimento lateral, profundidade, gravidade e pulo. Paredes invisíveis delimitam o espaço.

No interior, a personagem começa na extremidade oposta à múmia e pode percorrer a sala até a escadaria. Rami fica no patamar superior, junto ao portal. Os degraus são percorridos com os colliders do cenário.

A câmera interna funciona como se estivesse em um trilho preso à parede. Sua altura, distância da parede e rotação permanecem fixas; ela acompanha somente o comprimento da sala. O enquadramento fica aproximadamente na altura da cabeça de Rami no patamar, com uma leve inclinação para baixo.

Uma barreira frontal impede Amira de passar sob a câmera. Paredes opacas e um fechamento sob o piso evitam revelar o vazio fora da construção. Alguns pilares e corrimãos podem ficar translúcidos quando encobrem a personagem.

## Transição e recompensa

Ao entrar ou sair, a tela escurece até o preto completo. A nova cena é carregada enquanto a cobertura permanece visível; depois, a imagem reaparece gradualmente. O movimento e novas interações ficam bloqueados durante a troca.

O escaravelho é entregue somente ao concluir o diálogo de Rami. Após a entrega animada, abre-se o painel de conquista com uma prévia 3D girando.

- **Continuar a fase:** fecha o painel e libera a exploração.
- **Voltar para o menu:** aparece desativado; depende da futura integração do menu.

Ao continuar, o escaravelho permanece girando no canto direito, inclusive após retornar ao exterior. O progresso vale para a sessão atual; não há salvamento permanente.

## Apresentação

As caixas de texto possuem cores, bordas e contador de falas. Os NPCs recebem movimentos sutis de cabeça e braços. A posição visual de Amira foi abaixada no exterior para aproximar seus pés da areia.

A vegetação utiliza materiais substitutos de cor sólida em tons secos e terrosos, pois as texturas de cor originais não estavam nos arquivos recebidos.

Consulte o [registro técnico dos ajustes](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Docs/EGITO_AJUSTES_VISUAIS.md) para parâmetros e verificações realizadas.
