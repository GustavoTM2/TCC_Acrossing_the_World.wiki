# Problemas conhecidos

## Exportação para Windows

O [registro técnico de outubro](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Docs/EGITO_AJUSTES_VISUAIS.md) relata uma falha de exportação nas configurações globais da URP. A configuração herdada em `Assets/Settings/UniversalRenderPipelineGlobalSettings.asset` estava serializada na versão 11, enquanto a URP 17.5.0 usada no projeto esperava a versão 10. A exportação da revisão de 27/11/2026 ainda precisa de confirmação.

## Diagnóstico no Editor

| Sintoma | O que conferir |
|---|---|
| Cena vazia ou diferente da demonstração | Abra pelo menu principal ou selecione a cena listada em [Abrir e testar](https://github.com/GustavoTM2/TCC_Acrossing_the_World/wiki/Abrir-e-testar). Aguarde a compilação e confira a primeira mensagem de erro no Console. |
| O teclado parece inativo | Confirme que o Play está ativo e clique na aba **Game**. Diálogos, transições e painéis podem bloquear a movimentação temporariamente. |
| Rami não inicia a conversa | Suba a escadaria da pirâmide e fale com ele no patamar. A interação considera também a diferença de altura. |
| A porta da pizzaria ou do templo não abre | Termine primeiro a conversa com o guia no exterior. Na Itália, procure a porta com dois assentos ao lado. |
| O desafio do Brasil reinicia | Solte **Espaço** entre os toques e aperte a tecla somente quando o indicador chegar à faixa verde. |

## Evidências de teste

Os registros técnicos trazem verificações anteriores de movimento, diálogos, transições e recompensas do [Egito](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Docs/EGITO_CORRECOES.md) e do [Brasil](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/Docs/BRASIL_EXPLORACAO.md). A revisão desta wiki foi feita com leitura do código e das configurações de 27/11/2026. A validação em Play e a exportação dessa revisão seguem sem registro nesta wiki.

Os registros de dezembro, com as correções implementadas e os testes ainda pendentes, estão em [Bugs e melhorias](https://github.com/GustavoTM2/TCC_Acrossing_the_World/wiki/Bugs-e-Melhorias). A exportação final continua sem validação integral documentada.
