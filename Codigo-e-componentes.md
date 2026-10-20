# Código e componentes

Os scripts são escritos em **C#**. A Unity executa os componentes associados aos objetos das cenas. As pastas `Runtime` contêm o comportamento do jogo; as pastas `Editor` contêm ferramentas de preparação e teste dentro do Editor.

## Organização

```text
Assets/
  TCCEgito/
    Runtime/   movimento, câmera, diálogos, missão e interface
    Editor/    ferramentas de integração e configuração
    Scenes/    exterior e interior jogáveis
  TCCBrasil/
    Runtime/   movimento de Lucas e instruções na tela
    Editor/    integração da praia e validação
    Scenes/    praia jogável
Packages/      dependências da Unity
ProjectSettings/ configurações e versão do projeto
Docs/          registros técnicos
```

## Movimento e limites

| Componente ou script | Responsabilidade |
|---|---|
| `CharacterController` | Move uma cápsula física considerando chão, degraus e colisões |
| `EgyptInput.cs` | Centraliza a leitura das teclas usadas pelas fases |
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
| `BrazilExplorationHUD.cs` | Mostra o título e os controles da praia |

A interface do Egito utiliza IMGUI. A cobertura de transição usa um Canvas de tela inteira que permanece durante a troca de cena e utiliza tempo independente da pausa.

O escaravelho é desenhado por uma câmera exclusiva em uma `RenderTexture` transparente de 512 × 512 pixels. A interface exibe essa imagem no painel e no canto da tela. A rotação é de 35 graus por segundo.

## Ferramentas do Editor

`EgyptInteriorRepair`, `EgyptExplorationSetup`, `EgyptPresentationSetup` e `EgyptDialogueSetup` reaplicam configurações específicas. `EgyptPlayPreview` oferece os atalhos de teste. No Brasil, `BrazilSceneSetup` prepara/abre a cena e `BrazilValidation` contém verificações da exploração.

Essas ferramentas não precisam ser executadas a cada abertura do projeto. Algumas modificam cenas e referências; utilize-as para a finalidade indicada e revise os arquivos alterados antes do commit.

## Por onde começar uma explicação do código

Abra [BrazilPlayer25D.cs](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Assets/TCCBrasil/Runtime/BrazilPlayer25D.cs) e acompanhe a sequência **entrada → cálculo do movimento → colisão → animação**. Depois, mostre `EgyptMovementBounds` para as barreiras e `EgyptStage` para a progressão da missão.

Os [scripts do Egito](https://github.com/GustavoTM2/TCC_Acrossing_the_World/tree/main/Assets/TCCEgito/Runtime) e os [scripts do Brasil](https://github.com/GustavoTM2/TCC_Acrossing_the_World/tree/main/Assets/TCCBrasil/Runtime) podem ser consultados diretamente no navegador.
