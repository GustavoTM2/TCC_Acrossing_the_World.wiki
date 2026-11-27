# Código e componentes

O projeto usa **C#**, **Unity 6000.5.7f1** e **URP 17.5.0**. As pastas `Runtime` contêm o comportamento do jogo. As pastas `Editor` guardam ferramentas de configuração e verificação no Unity Editor.

## Módulos

| Diretório | Responsabilidade | Componentes para consulta |
|---|---|---|
| `Assets/TCCMenu` | Menu, seleção de destinos, opções, créditos e progresso | `TravelMenu`, `TravelProgress` |
| `Assets/TCCEgito` | Pirâmide, interação, diálogos, câmera e escaravelho | `EgyptStage`, `EgyptStageUI`, `EgyptPlayer25D`, `EgyptSceneTransition` |
| `Assets/TCCBrasil` | Praia, conversas, desafio de embaixadinhas e berimbau | `BrazilStage`, `BrazilStageUI`, `BrazilTimingChallenge`, `BrazilPlayer25D` |
| `Assets/TCCItalia` | Rua, restaurante, diálogos, preparo das pizzas e recompensa | `ItaliaAvvio`, `ItaliaFase` |
| `Assets/TCCJapao` | Exterior, interior do templo, diálogos e entrega da katana | `JapanQuest` |
| `Packages` e `ProjectSettings` | Dependências, versão da Unity e configuração das cenas | `manifest.json`, `ProjectVersion.txt`, `EditorBuildSettings.asset` |

## Fluxo do jogo

1. [TravelMenu](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Assets/TCCMenu/Runtime/TravelMenu.cs) recebe a seleção por teclado ou mouse e abre a cena de entrada do destino.
2. O componente da fase controla diálogos, objetivos, transições e recompensa. `DialogueShot` faz o enquadramento em conversas.
3. [TravelProgress](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Assets/TCCMenu/Runtime/TravelProgress.cs) registra o progresso da sessão com `PlayerPrefs`. As conquistas aparecem ao retornar ao menu, e uma nova execução reinicia o progresso.
4. `EgyptSceneTransition` recobre a tela durante o carregamento. `StageExperience` reúne recursos como a pausa nas fases.

## Desafios e missões

- [Lógica do desafio de embaixadinhas](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Assets/TCCBrasil/Runtime/BrazilTimingChallenge.cs)
- [Missão e minigame da Itália](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Assets/TCCItalia/Scripts/ItaliaFase.cs)
- [Missão do Japão](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Assets/TCCJapao/Runtime/JapanQuest.cs)

## Movimento e limites

| Componente ou script | Responsabilidade |
|---|---|
| `CharacterController` | Move uma cápsula física considerando chão, degraus e colisões |
| `EgyptInput.cs` | Reúne entradas usadas pelo Egito e pelo Brasil |
| `EgyptPlayer25D.cs` | Controla Amira, incluindo movimento, gravidade, pulo e ajuste visual de altura |
| `BrazilPlayer25D.cs` | Controla a caminhada de Lucas, a direção do modelo e a gravidade |
| `EgyptMovementBounds.cs` | Cria quatro barreiras invisíveis com `BoxCollider` |
| `Animator` | Controla a reprodução da animação; Lucas recebe o parâmetro `Speed` para alternar parado/caminhando |

Em `BrazilPlayer25D`, `Update()` lê as entradas e chama `TickMovement()`. O cálculo combina um eixo lateral e outro de profundidade, limita a entrada diagonal e aplica a gravidade. `CharacterController.Move()` efetua o deslocamento.

`Time.deltaTime` adapta o deslocamento ao tempo entre quadros. `Respawn()` retorna Lucas à posição inicial caso ele caia abaixo do limite configurado. O *root motion* está desligado: a posição é controlada pelo script.

## Câmera

`EgyptCamera25D.cs` é reaproveitado pelas duas fases. No interior do Egito, o modo `useWallRail` limita a câmera a um segmento de trilho. Ela se desloca lateralmente, sem acompanhar a profundidade, o pulo ou a subida da personagem.

`EgyptCameraObstruction.cs` trata objetos que obstruem a visão. No interior, somente os elementos configurados, como pilares e corrimãos, podem ficar translúcidos; paredes e piso permanecem opacos.

## Interação, diálogos e missão

| Script | Responsabilidade |
|---|---|
| `EgyptInteractionPoint.cs` | Define o tipo de interação e verifica distância e diferença de altura |
| `EgyptInteractor.cs` | Detecta a interação disponível e responde a E/Enter |
| `EgyptStage.cs` | Coordena diálogos, objetivos, troca de cena e entrega da recompensa |
| `EgyptDialogueContent.cs` | Centraliza nomes e falas do roteiro Horizon Travel |
| `EgyptQuestProgress.cs` | Representa o estado da missão durante a sessão |
| `EgyptNpcIdle.cs` | Acrescenta movimentos sutis aos NPCs e gestos durante a fala |

Os estados da missão são `MeetGuide`, `EnterPyramid`, `ListenToMummy` e `Complete`. Assim, a entrega do escaravelho depende da conclusão da conversa.

As falas também ficam salvas nas cenas. Ao alterar `EgyptDialogueContent.cs`, o comando **TCC → Egito → Aplicar falas Horizon Travel** reaplica o conteúdo aos arrays das duas cenas. Faça isso fora do Play, revise e salve as mudanças.

## Interface e transição

| Script | Responsabilidade |
|---|---|
| `EgyptStageUI.cs` | Desenha objetivos, caixas de diálogo e painel de conquista |
| `EgyptSceneTransition.cs` | Escurece a tela, carrega o destino e revela a nova cena |
| `EgyptScarabDisplay.cs` | Renderiza o escaravelho 3D girando para a interface |
| `BrazilStageUI.cs` | Mostra objetivos, diálogos, desafio e conquista do Brasil |

A interface do Egito utiliza IMGUI. A cobertura de transição usa um Canvas de tela inteira que permanece durante a troca de cena e utiliza tempo independente da pausa.

O escaravelho é desenhado por uma câmera exclusiva em uma `RenderTexture` transparente de 512 × 512 pixels. A interface exibe essa imagem no painel e no canto da tela. A rotação é de 35 graus por segundo.

## Ferramentas do Editor

`EgyptInteriorRepair`, `EgyptExplorationSetup`, `EgyptPresentationSetup` e `EgyptDialogueSetup` reaplicam configurações específicas. `EgyptPlayPreview` oferece os atalhos de teste. No Brasil, `BrazilSceneSetup` prepara/abre a cena e `BrazilValidation` contém verificações da exploração.

Essas ferramentas não precisam ser executadas a cada abertura do projeto. Algumas modificam cenas e referências; utilize-as para a finalidade indicada e revise os arquivos alterados antes do commit.

## Por onde começar uma explicação do código

Abra [BrazilPlayer25D.cs](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Assets/TCCBrasil/Runtime/BrazilPlayer25D.cs) e acompanhe a sequência **entrada → cálculo do movimento → colisão → animação**. Depois, mostre `EgyptMovementBounds` para as barreiras e `EgyptStage` para a progressão da missão.

Os [scripts do Egito](https://github.com/GustavoTM2/TCC_Acrossing_the_World/tree/main/Assets/TCCEgito/Runtime) e os [scripts do Brasil](https://github.com/GustavoTM2/TCC_Acrossing_the_World/tree/main/Assets/TCCBrasil/Runtime) podem ser consultados diretamente no navegador.
