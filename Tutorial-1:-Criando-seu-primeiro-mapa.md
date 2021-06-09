# Tutorial 1: Criando seu primeiro mapa

Para começar a criar o nosso primeiro mapa, com o editor aberto, selecione a paleta de terreno e selecione uma textura de sua preferência.

![image](https://user-images.githubusercontent.com/24687357/121364477-33c1dc00-c90e-11eb-8808-e7a110885c2a.png)

Com a textura selecionada, já é possível clicar no mapa e preencher com a mesma, mas para facilitar o preenchimento em uma larga área vamos utilizar o preenchimento em matriz, para isso clique no botão que habilita o preenchimento em matriz.

![image](https://user-images.githubusercontent.com/24687357/121364639-58b64f00-c90e-11eb-9a81-8c23c574a238.png)

Agora clique em qualquer canto da área do mapa e arraste para criar o terreno do tamanho que preferir, logo após definir o tamanho, solte o botão do mouse para criar a área.

![image](https://user-images.githubusercontent.com/24687357/121364658-5ce26c80-c90e-11eb-900b-23490b0f6ef5.png)

A área de terreno será criada de acordo com a textura inserida conforme imagem abaixo.

![image](https://user-images.githubusercontent.com/24687357/121364727-6bc91f00-c90e-11eb-9204-a869a01b7360.png)

Está na hora de colocarmos um obstáculo na frente, para isso vamos selecionar a aba de Obstáculos e colocar um no mapa, desmarque a opção de geração de matriz antes para poder fazer isso.

![image](https://user-images.githubusercontent.com/24687357/121364742-6e2b7900-c90e-11eb-861e-47f62e5520c6.png)

Neste caso eu acabei colocando uma árvore mesmo.

![image](https://user-images.githubusercontent.com/24687357/121364753-71bf0000-c90e-11eb-9b6f-83d2037d8f08.png)

Vamos fazer uma parede de árvores agora para dar uma ‘cobertura’ as margens do terreno, para isso selecione um obstáculo de sua preferência, no meu caso eu escolhi uma árvore um pouco mais estreita exatamente para este tipo de finalidade e habilite a função de gerar ao segurar o clique do mouse, isso vai facilitar um pouco as coisas na hora de preencher com os obstáculos no mapa.

![image](https://user-images.githubusercontent.com/24687357/121365173-cebab600-c90e-11eb-8abf-3054a91f5af2.png)

Após selecionar o item e clicar no botão, mova seu cursor para dentro do mapa clique e arraste do começo ao fim onde deseja preencher.

![image](https://user-images.githubusercontent.com/24687357/121365184-d24e3d00-c90e-11eb-84c3-8375b3820530.png)

Para o meu caso agora, vou realizar o contorno no resto do terreno, selecionar a paleta de terreno e com a opção de clicar e arrastar ainda ativa, vou selecionar um terreno de estrada para detalhar o nível.

![image](https://user-images.githubusercontent.com/24687357/121365209-d7ab8780-c90e-11eb-9079-35cd52a4e2d4.png)

Bom, agora eu consegui fazer um mapa simples sem muitos detalhes, agora vou decidir onde fazer o jogador nascer, o ponto de ‘spawn’, para isso selecione a paleta de portais e selecione o item chamado ‘spawner’, o primeiro item da lista.

![image](https://user-images.githubusercontent.com/24687357/121365224-daa67800-c90e-11eb-9be7-58125899cc5f.png)

Após selecioná-lo basta escolher o lugar do mapa que deseja colocá-lo e clicar no ponto para gerá-lo e pronto.

![image](https://user-images.githubusercontent.com/24687357/121365237-dd08d200-c90e-11eb-8a1c-37553b626297.png)

O mapa “já” está pronto, só falta mais alguns detalhes e podemos salvar, mas antes precisamos atentar em algo, o tamanho disponível do mapa, por padrão até o dia que este guia foi lançado o padrão de geração de mapa é de 1000x1000 pixels, precisamos conferir se esta área está valida com a nossa geração de mapa.

Para isso vamos utilizar a opção que mostra a área transponível atual do mapa, ou seja, a area onde os jogadores conseguem andar. Para mostrar esta área clique no botão da barra de ferramentas conforme mostrado na imagem abaixo.

![image](https://user-images.githubusercontent.com/24687357/121365259-e003c280-c90e-11eb-9196-af053e94f3a8.png)

Com isso já é possível ver o tamanho atual do mapa sendo mostrado na tela.

![image](https://user-images.githubusercontent.com/24687357/121365276-e2feb300-c90e-11eb-81b6-2fcc1fa56f34.png)

É possível notar que apenas metade do mapa é transponível para o jogador, ou seja a outra metade ele não vai conseguir passar, para resolver este problema, vá no campo de tamanho do mapa na parede superior do programa e altere o valor de largura.

![image](https://user-images.githubusercontent.com/24687357/121365287-e5610d00-c90e-11eb-851f-5fbeff0d293e.png)

Após a edição verifique se o tamanho do mapa cobrirá toda a área gerada do nível.

![image](https://user-images.githubusercontent.com/24687357/121365304-e85bfd80-c90e-11eb-8340-95d12d781730.png)

Agora podemos fazer os ritos finais para finalmente poder salvar e testar o mapa, ainda na parte de informações do mapa embaixo dos campos de tamanho do mapa há o campo que informa o nome do mapa, você pode colocar o nome de sua preferência e a música também, verifique a pasta de músicas dentro da subpasta ‘resources’ para saber o nome de todas as músicas disponíveis para escolha.

![image](https://user-images.githubusercontent.com/24687357/121365316-eb56ee00-c90e-11eb-93c6-34caa88cc3a7.png)

Após isso clique no botão salvar para finalizar o processo.

![image](https://user-images.githubusercontent.com/24687357/121365321-edb94800-c90e-11eb-81e5-2f1168ae9c2e.png)

Lembre-se sempre de colocar na pasta “data/maps/custom” para que consiga acessar mais tarde na pasta de mapas personalizados quando o game for aberto.

Com o mapa salvo na pasta, agora é hora de abrir o game, após criar o personagem, selecione a opção, Mapas Personalizados e escolha o mapa que foi criado por você para testá-lo.

![image](https://user-images.githubusercontent.com/24687357/121365335-f01ba200-c90e-11eb-9e9c-6eddfe1274f7.png)
![image](https://user-images.githubusercontent.com/24687357/121365346-f3169280-c90e-11eb-9cf1-852693801ffd.png)