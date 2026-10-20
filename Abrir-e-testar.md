# Abrir e testar

## Preparar o projeto

Use a versão **Unity 6000.5.7f1**, registrada em `ProjectSettings/ProjectVersion.txt`. O número completo importa: não é a versão `6000.0.57f1`.

1. Baixe ou clone o [repositório](https://github.com/GustavoTM2/TCC_Acrossing_the_World).
2. Pelo navegador, use **Code → Download ZIP** e extraia o ZIP inteiro para uma pasta local.
3. No Unity Hub, escolha a opção de adicionar um projeto existente.
4. Selecione a pasta que contém **Assets**, **Packages** e **ProjectSettings**. Não selecione somente `Assets`.
5. Abra com **6000.5.7f1** e aguarde a importação e a compilação.

A pasta `Library` é gerada localmente pela Unity e não precisa vir do GitHub. A primeira abertura pode demorar mais.

Para trabalhar em equipe e enviar mudanças, prefira clonar pelo GitHub Desktop. O ZIP é uma cópia para consulta ou teste e não traz o histórico Git.

## Testar o Egito

Abra `Assets/TCCEgito/Scenes/Egito_Exterior_Jogavel.unity` e clique em **Play**. Outra opção é **TCC → Egito → Jogar para testar**, que abre o exterior e inicia o teste.

Roteiro de demonstração:

1. Caminhe com Amira e aproxime-se do guia.
2. Use **E** ou **Enter** para conversar e avançar as cinco falas.
3. Vá à entrada da pirâmide e interaja. A tela deve ficar completamente preta antes de revelar o interior.
4. Explore a sala e suba a escadaria até Rami.
5. Avance as onze falas. A entrega do escaravelho ocorre ao finalizar a conversa.
6. Confira a recompensa girando e clique em **Continuar a fase**.
7. Volte à saída e retorne ao exterior. O escaravelho deve continuar no canto da tela durante a mesma sessão.

Para conferir somente a sala, use **TCC → Egito → Testar interior da piramide**, ou abra `Assets/TCCEgito/Scenes/Egito_Interior_Jogavel.unity`.

Os comandos de atualização e reparo do menu TCC alteram configurações das cenas. **Não é necessário executá-los para jogar as cenas que já estão prontas.**

## Testar o Brasil

Abra `Assets/TCCBrasil/Scenes/Brasil_Praia_Jogavel.unity`, ou use **TCC → Brasil → Abrir praia jogavel**, e clique em **Play**.

Caminhe com Lucas para os lados e em profundidade. Confira a animação, o contato com o chão e os limites invisíveis. Nesta versão não há campeonato, conversas nem recompensa no Brasil.

## Usar no computador da escola

Baixe a versão atual do repositório e abra a pasta extraída na versão correta da Unity. Confira antes da apresentação se a escola possui **6000.5.7f1** e se todos os assets terminaram de importar.

Uma cópia baixada anteriormente não recebe atualizações sozinha. Com GitHub Desktop, use **Fetch origin** e, quando houver atualizações, **Pull origin**. Pelo navegador, baixe um novo ZIP.

O caminho validado atualmente é o **Play do Editor**. Veja [Problemas conhecidos](https://github.com/GustavoTM2/TCC_Acrossing_the_World/wiki/Problemas-conhecidos) antes de tentar exportar um executável.
