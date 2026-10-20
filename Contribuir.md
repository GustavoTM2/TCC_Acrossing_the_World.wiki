# Contribuir com o projeto

## Arquivos que fazem parte do projeto

Versione `Assets`, `Packages`, `ProjectSettings` e a documentação. **Mantenha os arquivos `.meta` junto dos assets:** eles guardam os identificadores usados pelas cenas e pelos prefabs.

Caches como `Library`, arquivos temporários e logs ficam fora do repositório conforme o `.gitignore`. Não é necessário enviá-los para outra pessoa abrir o projeto.

Mova ou renomeie assets pelo painel Project da Unity quando possível, para preservar suas referências.

## Fluxo com GitHub Desktop

1. Antes de trabalhar, use **Fetch origin** e confira se existe atualização para baixar.
2. Se houver, use **Pull origin**. Resolva mudanças locais pendentes antes de integrar alterações conflitantes.
3. Abra o projeto na versão **6000.5.7f1** e faça uma melhoria com objetivo definido.
4. Teste no Play, saia do Play e salve as cenas/arquivos necessários.
5. No Desktop, confira a lista de arquivos e o conteúdo das diferenças.
6. Selecione somente os arquivos da melhoria e crie um commit com uma descrição clara.
7. Use **Push origin** para enviar ao GitHub.
8. Confira no site se o commit apareceu.

**Commit** registra uma versão local. **Push** envia os commits ao GitHub. **Pull** traz mudanças do repositório remoto.

Exemplos de mensagens para futuras entregas, quando realmente concluídas:

- `fix: ajustar escala dos objetos da praia`
- `feat: adicionar desafio de embaixadinhas`
- `docs: atualizar instrucoes de teste`

Divida os commits por mudanças reais e revisáveis. Registre o trabalho conforme ele acontece, mantendo descrições fiéis ao conteúdo.

## Trabalho em equipe

Combinem quem editará cada cena, pois mudanças simultâneas no mesmo arquivo `.unity` podem gerar conflitos difíceis de resolver. Para alterações maiores, uma branch permite revisar o trabalho antes de integrá-lo à `main`.

O repositório documentado aqui é [GustavoTM2/TCC_Acrossing_the_World](https://github.com/GustavoTM2/TCC_Acrossing_the_World), um fork do repositório de Guilherme-Nunes777. Enviar para esse fork não atualiza automaticamente o repositório de origem; essa integração deve ser combinada entre os responsáveis.

## Atualizar a documentação

Quando uma funcionalidade mudar, revise a página da fase, os controles e o planejamento. Registre o que foi testado e as limitações que continuam existentes.

A Wiki possui histórico próprio, separado dos commits do projeto Unity. Suas páginas também podem ser editadas pela aba **Wiki** no GitHub, por quem tiver permissão.

Consulte o arquivo [LICENSE](https://github.com/GustavoTM2/TCC_Acrossing_the_World/blob/main/LICENSE) para a licença registrada no repositório. Preserve também as atribuições e condições aplicáveis aos assets de terceiros.
