# Tutorial 3: Conexão entre dois mapas, clima e roteiros.

Com o editor aberto, caso esteja no primeiro mapa ainda, clique para gerar um novo mapa em branco.

![image](https://user-images.githubusercontent.com/24687357/121395606-fdde2100-c928-11eb-89d6-c91783836ccc.png)

Agora está na hora de criar um mapa do zero e fazer ele interligar com o nosso mapa antigo, para isso vamos começar a moldá-lo. Selecione um terreno de sua preferência e para este caso vamos criar uma área um pouco maior sem utilizar matriz e sim aumentando o tamanho da quantidade de itens gerados com o clique, vá no canto inferior direito da tela e aumente o tamanho da ‘brush’.

![image](https://user-images.githubusercontent.com/24687357/121395607-ffa7e480-c928-11eb-9303-cfbc4b89b276.png)

Após isso já é possível preencher o mapa com a forma do tamanho maior conforme imagem abaixo.

![image](https://user-images.githubusercontent.com/24687357/121395616-020a3e80-c929-11eb-981c-1146f5181d27.png)

Verifique o tamanho do mapa dando zoom apertando a tecla [-] do seu teclado numérico, é possível aumentar o zoom e voltar ao normal apertando [+] ou a barra de espaço.

![image](https://user-images.githubusercontent.com/24687357/121395621-033b6b80-c929-11eb-8562-b67244ddf264.png)

Agora vou utilizar a matriz e preencher uma coluna de árvores para dar o ar da divisão entre os dois níveis. A diferença de usar matriz e usar o modo de preencher segurando o botão do cursor é que pela matriz o tamanho dos objetos saem mais espaçados.

![image](https://user-images.githubusercontent.com/24687357/121395640-06365c00-c929-11eb-9e09-62931cfb3d73.png)

Após realizar o preenchimento, vou criar uma abertura entre as arvores para mostrar o caminho por onde o jogador veio e por onde ele pode voltar. Para isso eu preciso apagar algumas arvores do meio do caminho e desmarcarei a opção de matriz e utilizar a opção de borracha.

![image](https://user-images.githubusercontent.com/24687357/121395650-0898b600-c929-11eb-9618-a4201082eaf2.png)

Com esta opção habilitada agora eu posso clicar diretamente nas árvores que não quero que estejam no caminho que elas serão apagadas, deixando o caminho mais limpo.

![image](https://user-images.githubusercontent.com/24687357/121395664-0c2c3d00-c929-11eb-8399-db5227cecc82.png)

Farei  este nível como um pequeno vilarejo onde possui um mercado para compras de itens para o jogador, para isso vou estar clicando na paleta de mercados e colocando um mercado de itens de minha preferência.

![image](https://user-images.githubusercontent.com/24687357/121395679-0e8e9700-c929-11eb-81cf-c21ad3e010fa.png)

Com o mercado selecionado, coloque-o num lugar de sua preferência no mapa.

![image](https://user-images.githubusercontent.com/24687357/121395685-10585a80-c929-11eb-9cde-019d596744d2.png)

Também quero que tenha um NPC neste mapa que dê as boas vindas ao jogador, para isso vou selecionar a paleta de unidades e escolher uma unidade de minha preferência.

![image](https://user-images.githubusercontent.com/24687357/121395699-12bab480-c929-11eb-81a1-731b2fbbcdc6.png)

Um detalhe importante agora é nos campos de configurações eu devo alterar o tipo de campo de aliança de invés de inimigo para neutro e colocando um nome na variável da unidade para utilizarmos no roteiro mais tarde, conforme imagem.

![image](https://user-images.githubusercontent.com/24687357/121395707-14847800-c929-11eb-9ff3-60fc4d4d47e5.png)

Depois já pode-se posicionar a unidade no mapa.

![image](https://user-images.githubusercontent.com/24687357/121395712-15b5a500-c929-11eb-984e-ff878b592eeb.png)

Colocarei  também para sempre que eu entrar neste nível, tiver uma tempestade com raios, então no campo que se localiza na parte superior aos botões de paletas eu mantenho a chance de ocorrer o efeito em 100% e coloco o nome do clima que ocorrerá de rainstorm, para verificar mais efeitos, consulte a pasta ‘data/weather’ é também possível criar o seu próprio clima editando arquivos JSON.

![image](https://user-images.githubusercontent.com/24687357/121395721-1817ff00-c929-11eb-9171-1eb4dbd7542d.png)

Agora vou estar configurando o tamanho do mapa como no Tutorial 1.

![image](https://user-images.githubusercontent.com/24687357/121395724-19e1c280-c929-11eb-9907-e7209f606ffd.png)

Altero para o tamanho necessário.

![image](https://user-images.githubusercontent.com/24687357/121395736-1b12ef80-c929-11eb-8c84-e43ccb052158.png)

E confirmo visualizando tanto o mapa como o mini-mapa no canto inferior direito.

![image](https://user-images.githubusercontent.com/24687357/121395749-1e0de000-c929-11eb-9a1a-92dc544be73e.png)

Caso tenha interesse em ver o mapa sem a exibição da grade clique na ferramenta de tecla [G] para poder alternar a visibilidade da grade.

![image](https://user-images.githubusercontent.com/24687357/121395756-20703a00-c929-11eb-82fe-45301f5e9455.png)

Agora vou selecionar um terreno e preenche-lo no modo matriz.

![image](https://user-images.githubusercontent.com/24687357/121395766-236b2a80-c929-11eb-99ee-8d329d5baf0d.png)

Agora imagem com o terreno preenchido.

![image](https://user-images.githubusercontent.com/24687357/121395780-25cd8480-c929-11eb-946f-b8f2ba809b49.png)

Está na hora de colocarmos o spawner do jogador. Vamos estar fazendo isso conforme o Tutorial 1.

![image](https://user-images.githubusercontent.com/24687357/121395789-282fde80-c929-11eb-840e-e5c9fb18c18e.png)

Agora chegou a hora onde vamos vincular este mapa com o nosso primeiro mapa, para isso é necessário selecionar o objeto ‘level’ o segundo objeto da lista da paleta de portais.

![image](https://user-images.githubusercontent.com/24687357/121395803-29f9a200-c929-11eb-9766-f428f504d284.png)

Com o objeto level selecionado é necessário configurar seus atributos para que seja configurado a área do portal de mudança de fase, para qual spawner ele deve levar e qual o nome do mapa que ele deve carregar após o jogador ter entrado nele. Neste caso eu aumentei o índice para 10 para não ocorrer problema de conflito com o spawner do próprio mapa, o target-index é o índice do spawner para onde o portal vai levar, neste caso colocamos 1 pois vamos criar um spawner dentro do primeiro mapa e alteramos a largura e altura para poder pegar toda a área entre o buraco da muralha de arvores.

![image](https://user-images.githubusercontent.com/24687357/121395812-2c5bfc00-c929-11eb-8a5c-88be99562723.png)

E por fim colocamos o nome do mapa que o portal levará sempre lembrando do caminho da pasta.

![image](https://user-images.githubusercontent.com/24687357/121395819-2ebe5600-c929-11eb-8484-5bef78849c7c.png)

Agora clique na parte onde será gerado o portal.

![image](https://user-images.githubusercontent.com/24687357/121395890-3b42ae80-c929-11eb-904c-d6d4015163e0.png)

Dê um nome ao mapa e salve-o na pasta. Logo após gere o arquivo de script clicando no botão [Trigger] conforme Tutorial 2, vamos para a parte onde configuramos o roteiro onde o NPC dá as boas vindas ao jogador.

![image](https://user-images.githubusercontent.com/24687357/121395900-3da50880-c929-11eb-8799-c2f8c28ebc67.png)

No arquivo de linguagem, na parte de “DIALOGUES” procure ou insira o registro do NPC que deseja criar uma conversa. Como é uma conversa realizada por ‘script’ então fica no grupo de ‘QUESTS’ e você pode determinar um nome para utilizar no roteiro e os textos que são gerados conforme imagem abaixo.

![image](https://user-images.githubusercontent.com/24687357/121395917-40076280-c929-11eb-8134-601142cffc6d.png)

Caso sua unidade não possua um nome no arquivo de linguagem, não esqueça de coloca-lo no grupo ‘UNITS’.

![image](https://user-images.githubusercontent.com/24687357/121395925-4269bc80-c929-11eb-980a-8fc63e4c3787.png)

Agora acesse o arquivo de roteiro e implemente o código de geração de dialogo. Note os parâmetros de variáveis que foram incluídos, caso tenha duvidas como funciona roteiros e scripts, procure o nosso guia de roteiros nesta wiki.

![image](https://user-images.githubusercontent.com/24687357/121395935-44338000-c929-11eb-9a98-d0ae53bfa60a.png)

Agora chegou a hora onde vamos editar o nosso primeiro mapa fazendo pequenas alterações para que ele comporte a mudança de nivel. Para isso abra ele no editor.

![image](https://user-images.githubusercontent.com/24687357/121395948-4695da00-c929-11eb-982a-887f66c3d9bb.png)

Com o mapa aberto, vamos colocar um novo spawner que definimos no mapa anterior, agora abra a paleta de portais e pegue o spawner, mude o índice para 1 e coloque 0 no campo Default, para que sempre que for carregar o mapa sem nenhuma referência, o primeiro ponto a ser carregado seja o anterior.

![image](https://user-images.githubusercontent.com/24687357/121395958-485f9d80-c929-11eb-8ca7-6147c747056a.png)

Depois de editado, o spawner pode ser inserido.

![image](https://user-images.githubusercontent.com/24687357/121395968-4ac1f780-c929-11eb-8597-fe9434f509b7.png)

Percebi que o baú está no meio do caminho do novo spawner, mas não quero apaga-lo nem cria-lo novamente, então vou seleciona-lo e move-lo, para isso estarei clicando na opção de selecionar item.

![image](https://user-images.githubusercontent.com/24687357/121395979-4d245180-c929-11eb-9f01-fd3c93588ab2.png)

Com a opção marca, selecione o baú.

![image](https://user-images.githubusercontent.com/24687357/121395989-4f86ab80-c929-11eb-997e-79908aab6372.png)

Agora clique na opção que habilita mudança deposição de itens pelo mapa.

![image](https://user-images.githubusercontent.com/24687357/121396000-52819c00-c929-11eb-9103-e8eff4034b6d.png)

Com esta opção habilitada e com o item já selecionado clique em qualquer canto do mapa de sua preferência para mover o baú.

![image](https://user-images.githubusercontent.com/24687357/121396007-544b5f80-c929-11eb-8187-277ff453944b.png)

Para melhorar a conexão entre os dois níveis, apague um pouco das árvores do meio que interligam os caminhos e mova o spawner mais para frente para dar espaço ao portal-level.

![image](https://user-images.githubusercontent.com/24687357/121396015-56adb980-c929-11eb-8431-643bd7208400.png)

Selecione o level na paleta de portais e configure para que ele aponte para o nível do mapa anterior.

![image](https://user-images.githubusercontent.com/24687357/121396030-59a8aa00-c929-11eb-8456-69956af16eee.png)
![image](https://user-images.githubusercontent.com/24687357/121396043-5ca39a80-c929-11eb-8f63-9908f537e0df.png)

Agora coloque no lugar onde o jogador ira entrar em contato para poder mudar de mapa.

![image](https://user-images.githubusercontent.com/24687357/121396055-5f05f480-c929-11eb-9afa-96b7fbe6aaf6.png)

Pronto, agora já é possível realizar os testes em ambos os mapas.

![image](https://user-images.githubusercontent.com/24687357/121396073-63321200-c929-11eb-9864-1deae1649f7d.png)
![image](https://user-images.githubusercontent.com/24687357/121396089-662d0280-c929-11eb-8a23-c0d5170711d3.png)
![image](https://user-images.githubusercontent.com/24687357/121396101-6927f300-c929-11eb-8ad7-47f1b3a935f0.png)
![image](https://user-images.githubusercontent.com/24687357/121396115-6c22e380-c929-11eb-90b4-9416598a0e28.png)
