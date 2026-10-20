# Problemas conhecidos

## Exportação de executável

O jogo foi validado no **Play do Editor**. A tentativa de exportação foi bloqueada por `Assets/Settings/UniversalRenderPipelineGlobalSettings.asset`: o asset herdado está serializado na versão 11, enquanto a URP 17.5 usada no Unity 6000.5.7f1 exige a versão 10.

É necessário preparar essas configurações na versão correta antes de repetir a exportação. Não basta trocar manualmente o número serializado. Não há executável independente validado nesta entrega.

## Limitações atuais

| Situação | Estado |
|---|---|
| Voltar para o menu | Botão visível, mas desativado |
| Progresso do Egito | Preservado entre as cenas durante a sessão; sem salvamento permanente |
| Salto de Amira | Movimento implementado, sem clip específico de animação de salto |
| Plantas do exterior | Materiais substitutos de cor sólida; texturas de cor originais ausentes nos arquivos recebidos |
| Brasil | Exploração inicial; sem minigame, diálogos ou prêmio |
| Resoluções de tela | Capturas e verificações feitas em janela ampla; não equivalem a teste em todas as resoluções |

## Se o cenário não aparecer

Confirme que abriu a **cena jogável correta**, e não uma cena vazia ou uma versão original ainda sem a integração. As cenas estão listadas em [Abrir e testar](https://github.com/GustavoTM2/TCC_Acrossing_the_World/wiki/Abrir-e-testar).

Aguarde a importação e a compilação da Unity. Se houver erros vermelhos no Console, registre a primeira mensagem completa e o nome da cena antes de tentar alterações.

## Se o personagem não responder

Confira se o Play está ativo e clique na aba **Game**. No Egito, diálogos e transições podem bloquear temporariamente a exploração; conclua a conversa ou aguarde a transição. No Brasil, somente caminhada está disponível.

## Se Rami não iniciar a conversa

Suba a escadaria e aproxime-se da múmia no patamar. A interação verifica distância e diferença de altura, impedindo que a conversa comece a partir do piso inferior.

## O que já foi verificado

Os registros técnicos descrevem verificações de compilação, movimento e colisões, escadaria, câmera, sequência das falas, transições, recompensa única e retorno ao exterior. A versão brasileira teve a caminhada, o chão, a animação e os limites conferidos no Editor.

- [Ajustes e validação do Egito](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Docs/EGITO_AJUSTES_VISUAIS.md)
- [Correções do interior](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Docs/EGITO_CORRECOES.md)
- [Exploração do Brasil](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Docs/BRASIL_EXPLORACAO.md)
