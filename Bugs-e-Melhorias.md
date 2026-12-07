# Bugs e melhorias — Jogo Unity

**Período: 02 a 07/12/2026.** Registro técnico do TCC Acrossing the World, baseado no relatório de Bugs e Melhorias e nos commits da branch main. Os identificadores correspondem ao relatório conjunto do jogo e do Mobile.

## Bugs corrigidos

| ID | Problema | Solução | Validação |
|---|---|---|---|
| BUG-01 | Título incorreto na HUD japonesa | Correção do título e da identificação da fase em JapanQuest e na cena externa. | Compilação aprovada; inspeção visual completa pendente. [1d10c59](https://github.com/GustavoTM2/TCC_Acrossing_the_World/commit/1d10c59) |
| BUG-02 | Identificação inconsistente das fases e desafios na HUD | Padronização dos textos das interfaces. | Compilação aprovada; revisão em diferentes resoluções pendente. [1d10c59](https://github.com/GustavoTM2/TCC_Acrossing_the_World/commit/1d10c59) |
| BUG-06 | Sofia atravessava o mobiliário do restaurante | MeshColliders sólidos associados às malhas dos móveis, com sincronização física. | Compilado; log em Play confirmou 25 colliders. Teste integral de circulação pendente. [4cfa3e7](https://github.com/GustavoTM2/TCC_Acrossing_the_World/commit/4cfa3e7) |

## Melhorias implementadas

| ID | Melhoria | Implementação | Commit |
|---|---|---|---|
| MEL-01 | Organização e ajustes de cenários | Organização de objetos e refinamentos pontuais nas cenas, preservando os nomes técnicos. | [1d10c59](https://github.com/GustavoTM2/TCC_Acrossing_the_World/commit/1d10c59) |
| MEL-02 | Raycast na pizzaria | Physics.Raycast detecta áreas válidas da bancada e da pizza por colliders invisíveis, com conversão das coordenadas do mouse para a área virtual IMGUI. Mantidos os dois pedidos, 120 segundos e nota mínima 7. | [1d10c59](https://github.com/GustavoTM2/TCC_Acrossing_the_World/commit/1d10c59) |
| MEL-04 | Remodelagem italiana | Ajustes das cercas externas e dos balcões/divisórias internas. | [10bb154](https://github.com/GustavoTM2/TCC_Acrossing_the_World/commit/10bb154) |
| MEL-05 | Cenário externo do Egito | Refinamento das posições de objetos decorativos, incluindo a altura de Grass_B. | [803c84c](https://github.com/GustavoTM2/TCC_Acrossing_the_World/commit/803c84c), [ce0ea73](https://github.com/GustavoTM2/TCC_Acrossing_the_World/commit/ce0ea73) |
| MEL-06 | Ambientação audiovisual italiana | Quatro TVs com turismo em Veneza, reportagem em vídeo, gastronomia e futebol simulado; quadros de automobilismo. VideoPlayer em repetição automática, sem áudio. | [32a8200](https://github.com/GustavoTM2/TCC_Acrossing_the_World/commit/32a8200) |
| MEL-07 | Câmera do restaurante | Rotação pelo botão direito do mouse, R para centralizar e teclas 1/2/3 para inspeção das TVs e quadros. Distância nominal de 3,75 unidades e campo de visão de 55° na exploração; limites espaciais e raycasts contra paredes. | [32a8200](https://github.com/GustavoTM2/TCC_Acrossing_the_World/commit/32a8200) |

## Evidências e limites dos testes

- Compilação C# aprovada nas revisões documentadas.
- Reprodução do vídeo confirmada em Play; quatro texturas distintas salvas. Foi observado aviso de timestamps H.264 sem impedir a reprodução verificada.
- A câmera de exploração foi observada em Play; a última aproximação compilou. Os atalhos, a circulação em todos os cantos, o minigame completo, a regressão de todas as fases e a exportação final para Windows ainda precisam de validação integral.
- Os ajustes do Egito foram confirmados por diffs, sem teste funcional integral posterior.

## Arquivos relevantes

- [ItaliaPizzaRaycast.cs](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Assets/TCCItalia/Programacao/ItaliaPizzaRaycast.cs)
- [ItaliaFase.cs](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Assets/TCCItalia/Programacao/ItaliaFase.cs)
- [ItaliaAvvio.cs](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Assets/TCCItalia/Programacao/ItaliaAvvio.cs)
- [ItaliaCameraRestaurante.cs](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Assets/TCCItalia/Programacao/ItaliaCameraRestaurante.cs)
- [Mídias das TVs](https://github.com/GustavoTM2/TCC_Acrossing_the_World/tree/main/Assets/TCCItalia/MidiaTV)

Consulte [Problemas conhecidos](https://github.com/GustavoTM2/TCC_Acrossing_the_World/wiki/Problemas-conhecidos) para diagnósticos e [Bugs e melhorias do Mobile](https://github.com/Guilherme-Nunes777/Mobile_TCC_Acrossing_the_World/wiki/Bugs-e-Melhorias) para o aplicativo informativo.
