# Tutorial 2: Inserindo mais recursos no mapa!

Com o editor rodando, vamos abrir o nosso primeiro mapa do tutorial anterior.

![image](https://user-images.githubusercontent.com/24687357/121393680-f9186d80-c926-11eb-95f2-d9dba4e6fcfb.png)

Vamos começar adicionar um plano de fundo ao mapa, onde toda a parte que for visível ao jogar estiver sem nenhum terreno, será preenchido por um terreno de nossa escolha, para isso eu escolhi um terreno de água e nas configurações especiais do item, eu coloquei que ele é um plano de fundo e desmarquei a opção de permitir teleporte, pois não vai ser um terreno transponível.

![image](https://user-images.githubusercontent.com/24687357/121393684-fa499a80-c926-11eb-8eb8-2ae61e5de1cf.png)

Após isso basta clicar em qualquer canto do mapa para o editor atualizar o mapa com o terreno desejado.

![image](https://user-images.githubusercontent.com/24687357/121393695-fd448b00-c926-11eb-86e4-fdc949e79ee4.png)

Caso não queira mais utilizar esta função basta ir no canto direito superior, acima do botão de paletas e clicar no botão para remover o plano de fundo.

![image](https://user-images.githubusercontent.com/24687357/121393704-ffa6e500-c926-11eb-9453-f5497de0a85f.png)

Vamos adicionar uns inimigos para este mapa, clique na paleta de unidades e selecione algum inimigo de sua preferência.

![image](https://user-images.githubusercontent.com/24687357/121393711-0170a880-c927-11eb-92a0-30e43156e13e.png)

Após selecionar, clique na parte do mata para gerar a unidade, pode fazer isso quantas vezes quiser.

![image](https://user-images.githubusercontent.com/24687357/121393715-03d30280-c927-11eb-85fa-073448b66487.png)

Agora eu quero adicionar um baú de tesouro que deixa cair um item toda vez que for destruído, para isso eu vou selecionar o baú de tesouro na paleta de unidades (mas pode ser qualquer outra unidade de sua preferência) e nos campos do item eu vou informar o nome da variável para a configuração de geração de item, o campo chamado “item-drop”, pode ser com qualquer nome de sua preferência, desde que lembre-se dele para utilizar depois.

![image](https://user-images.githubusercontent.com/24687357/121393721-059cc600-c927-11eb-863a-6992694128aa.png)

Após editar o campo eu já posso colocar o baú no campo desta forma.

![image](https://user-images.githubusercontent.com/24687357/121393727-07ff2000-c927-11eb-8395-3fbac8824f0c.png)

Agora para configurar o tipo de item que eu quero que este baú deixe cair ao morrer, é necessário criar um arquivo de roteiros, para isso clique no botão Trigger no cabeçalho do programa.

![image](https://user-images.githubusercontent.com/24687357/121393762-0a617a00-c927-11eb-8405-8443cad98af3.png)

Após isso o sistema irá criar automaticamente um arquivo JSON na subpasta Trigger no mesmo diretorio do mapa e irá informar o caminho.

![image](https://user-images.githubusercontent.com/24687357/121393767-0cc3d400-c927-11eb-9006-97584cfebe89.png)

Agora podemos acessar o arquivo JSON com qualquer editor de texto e criar a configuração dos tipos de itens que o baú pode deixar cair.

![image](https://user-images.githubusercontent.com/24687357/121393774-0e8d9780-c927-11eb-8d9a-7eef54dae027.png)

Perceba que é possível inserir vários tipos de geração de item, dentro de cada configuração eu devo informar o nome, a chance de cair o item de 0 a 100% e o que pode cair dele, sendo que cairá apenas um dos itens que estão na lista.

![image](https://user-images.githubusercontent.com/24687357/121393782-10eff180-c927-11eb-8257-0ff57f7b9a0b.png)

Após editar salve o arquivo e volte ao editor vamos colocar alguns itens de ambientação, diferente dos obstáculos eles não geram colisão com unidades no mapa, para isso selecione a Paleta de Ambientações (Environments) e selecione qualquer item de sua preferência para preencher.

![image](https://user-images.githubusercontent.com/24687357/121393795-13524b80-c927-11eb-95cd-2ac4a314b853.png)

O arbusto que selecionei é pequeno demais para preencher no mapa e eu desejaria uma versão um pouco maior, não tem problema, vamos utilizar a opção de escalonamento que esta no canto inferior direito do editor, basta clicar no campo e preencher com a escala necessária sendo 100 o valor padrão representando 100% da escala original. Para este caso eu quero um tamanho triplicado, então eu irei alterar o valor para 300.

![image](https://user-images.githubusercontent.com/24687357/121393802-151c0f00-c927-11eb-8c84-764822603c63.png)

Após a edição já é possível preencher no mapa, este campo funciona tanto com ambientação como com terreno e obstáculos. Veja que no mapa eu inseri a versão comum dele do lado esquerdo e a versão alterada no lado direito.

![image](https://user-images.githubusercontent.com/24687357/121393814-1816ff80-c927-11eb-9b86-3db44ebe7212.png)

Vamos adicionais alguns itens espalhados pelo mapa, no caso eu quero adicionar moedas mas é possível adicionar qualquer outro tipo de item disponível na biblioteca. Primeiro selecione paleta de itens e selecione qualquer objeto de sua preferência.

![image](https://user-images.githubusercontent.com/24687357/121393824-19e0c300-c927-11eb-8029-6e829170bd74.png)

Após ter o item selecionado preencha-o nos lugares de sua preferência dentro do mapa.

![image](https://user-images.githubusercontent.com/24687357/121393832-1c431d00-c927-11eb-8bc0-9b8a4e6aa949.png)

Agora vamos salvar o mapa e testá-lo no game.

![image](https://user-images.githubusercontent.com/24687357/121393843-1fd6a400-c927-11eb-905b-1c786f4cc1a4.png)
![image](https://user-images.githubusercontent.com/24687357/121393854-2238fe00-c927-11eb-9dd7-835bdc653865.png)
![image](https://user-images.githubusercontent.com/24687357/121393862-249b5800-c927-11eb-975c-e905475e6659.png)