Com o editor rodando, vamos abrir o nosso primeiro mapa do tutorial anterior.

![img-01](https://user-images.githubusercontent.com/24687357/178339674-41f5cc1f-cc99-432f-a112-789cfa26c00c.png)

Vamos adicionar uns inimigos para este mapa, clique na paleta de unidades e selecione algum inimigo de sua preferência.

![img-03](https://user-images.githubusercontent.com/24687357/178344752-c8aca15e-768e-45d8-845a-3aa0636cae07.png)

Após selecionar, clique na parte do mata para gerar a unidade, pode fazer isso quantas vezes quiser.

![img-04](https://user-images.githubusercontent.com/24687357/178344783-53346611-cc09-4f71-b8ae-da2e76ffc55e.png)

Agora eu quero adicionar um baú de tesouro que deixa cair um item toda vez que for destruído, para isso eu vou selecionar o baú de tesouro na paleta de unidades (mas pode ser qualquer outra unidade de sua preferência) e nos campos do item eu vou informar o nome da variável para a configuração de geração de item, o campo chamado “item-drop”, pode ser com qualquer nome de sua preferência, desde que lembre-se dele para utilizar depois.

Após editar o campo eu já posso colocar o baú no campo desta forma.

![image](https://user-images.githubusercontent.com/24687357/121393727-07ff2000-c927-11eb-8395-3fbac8824f0c.png)

Agora para configurar o tipo de item que eu quero que este baú deixe cair ao morrer, é necessário criar um arquivo de roteiros, para isso clique no botão Trigger no cabeçalho do programa.

![img-06](https://user-images.githubusercontent.com/24687357/178345031-8f0af670-39a6-4321-b4e0-d1d84378f15f.png)

Após isso o sistema irá criar automaticamente um arquivo JSON na subpasta Trigger no mesmo diretório do mapa e irá informar o caminho.

![image](https://user-images.githubusercontent.com/24687357/121393767-0cc3d400-c927-11eb-9006-97584cfebe89.png)

Agora podemos acessar o arquivo JSON com qualquer editor de texto e criar a configuração dos tipos de itens que o baú pode deixar cair.

![img-10](https://user-images.githubusercontent.com/24687357/178345069-2194eeb1-ae96-48b2-99ca-700f92a8db99.png)

Perceba que é possível inserir vários tipos de geração de item, dentro de cada configuração eu devo informar o nome, a chance de cair o item de 0 a 100% e o que pode cair dele, sendo que cairá apenas um dos itens que estão na lista.

![image](https://user-images.githubusercontent.com/24687357/121393782-10eff180-c927-11eb-8257-0ff57f7b9a0b.png)

Após editar salve o arquivo e volte ao editor.

Caso abra o mapa com o jogo, perceberá que o jogador poderá sobrepor o arbusto, vamos corrigir isso vamos ativar o modo de seleção de item pressionando a tecla 'I' e logo após selecionando o arbusto.

![img-07](https://user-images.githubusercontent.com/24687357/178363019-a836ce27-b6e9-4fcb-914c-e2e78f315754.png)

Agora com as configurações do arbusto carregadas, eu vou na opção "Front" e altero para "True" selecionando e apertando a tecla ENTER para trocar.

![img-08](https://user-images.githubusercontent.com/24687357/178363123-deb271ca-c214-44f3-bc13-4beb4c4ff881.png)

Vamos adicionar agora alguns itens espalhados pelo chão, selecione a Item Tab na paleta e selecione o item de sua preferência, no meu caso eu selecionei a moeda para espalhar no chão.

![img-11](https://user-images.githubusercontent.com/24687357/178363420-3b9ef6ae-a549-4db8-9fc6-e9b0e858b42d.png)

E por fim, colocaremos alguns detalhes no mapa com ambientacao e terreno, adicionando pedras na Environments Tab e gramas e floresta com a Terrain Tab.

Adicionando pedras selecionando a Environment Tab:

![img-12](https://user-images.githubusercontent.com/24687357/178363613-7cab4379-5b69-4f8e-a4ce-fd00e2ac76b8.png)

Adicionando mais gramas e flores:

![img-13](https://user-images.githubusercontent.com/24687357/178367104-9806140c-3b39-4e87-8946-542d36c311d3.png)

O resultado da nova versão do mapa de testes:

![img-14](https://user-images.githubusercontent.com/24687357/178367245-4b3d3eef-5e0e-4a70-add0-782ecbeceaaf.png)

#

[>> Continue to Part 3 / 3](https://github.com/boltcraft/realm-editor/wiki/Tutorial-3:-Connection-between-two-maps,-weather-and-scripts)

[Return to Wiki](https://github.com/boltcraft/realm-editor/wiki/realm-editor)