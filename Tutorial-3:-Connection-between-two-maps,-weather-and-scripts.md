Para fazer a conexão entre dois mapas, vamos começar aproveitando o mapa criado no Tutorial 1 e fazer outro mapa para conectar-se com ele.

Crie um novo arquivo e começe preenchendo o terreno.

![img-01](https://user-images.githubusercontent.com/24687357/178388754-fa3189ba-024d-45f5-be0f-0c84e1f9e937.png)

É possivel preencher com vários itens de uma única vez alterando a quantidade de preenchimento.

![img-02](https://user-images.githubusercontent.com/24687357/178388767-39fa2c1f-1a35-4202-aca5-f832d54834ac.png)

![img-03](https://user-images.githubusercontent.com/24687357/178388771-80f24718-edce-4c50-b498-f44b409aa927.png)

É possível estar adicionando um clima no campo indicado na imagem abaixo, a lista de climas disponíveis pode ser vista na pasta _**"data\weather"**_.

![img-04](https://user-images.githubusercontent.com/24687357/178388783-6f431809-f887-419e-ba56-f455f247de3f.png)

Agora vamos adicionar um portal de Spawn do jogador assim como feito no Tutorial 1.

![img-05](https://user-images.githubusercontent.com/24687357/178388789-2823e5c7-c035-42f4-9fbb-b48c14d48df9.png)

Agora para realizar a transição, abra a Portals Tab e selecione o Item Azul, após isso, altere as configurações do mesmo para configurar que a região levará para o primeiro mapa. 

![img-06b](https://user-images.githubusercontent.com/24687357/178392926-c97923ef-c587-4dbb-bb26-c8f67fe6a2c2.png)

É importante notar que o índice deve ser atualizado para o valor 1, pois o portal com indice 0 é o portal inicial do mapa e pretendemos colocar para o usuário ter o spawn do outro lado do mapa.

![img-06](https://user-images.githubusercontent.com/24687357/178388806-6edd05a2-5c51-4a33-9037-6c7178cb1eeb.png)

Após ter configurado o indice, tamanho e nome do mapa em que o portal vai levar, clique na região em que deseja que o portal seja criado.

![img-07](https://user-images.githubusercontent.com/24687357/178388838-226c0ab3-4c4e-4a47-ab08-8d49e8a886d7.png)

Para tornar este mapa especial, vamos adicionar um mercado indo no Merchant Tab e selecionando um mercado de nossa preferência.

![img-08](https://user-images.githubusercontent.com/24687357/178388844-506b3c72-8ad9-41ce-80a7-43c6f7904390.png)

![img-09](https://user-images.githubusercontent.com/24687357/178388871-b788810e-b3d7-46cd-9cb5-ab05a5852e04.png)

Agora já é possível nomear o mapa e salva-lo.

![img-10](https://user-images.githubusercontent.com/24687357/178388894-63f293f8-de50-4dbe-b500-157071a8660d.png)

### Voltando ao primeiro mapa

Agora vamos estar adicionar um outro portal de Spawn de jogador, porém ao adiciona-lo, coloque o valor de Default para 0 e coloque o Indice para 1 (o mesmo indice indicado no portal do mapa anterior). O valor de Default indica que a preferência do primeiro spawn do mapa sempre será do primeiro portal criado (para casos de quando um novo jogo se iniciar no mapa por exemplo).

![img-11](https://user-images.githubusercontent.com/24687357/178388909-8b859ab7-979a-4f99-bd9a-1fb315811f8c.png)

![img-12](https://user-images.githubusercontent.com/24687357/178388927-74b1b35f-e28a-4db5-b438-0a7a016bec83.png)

Da forma de como o portal foi colocado, o báu ficou no meio do caminho, é póssivel move-lo de lugar ativando o modo de seleção de item 'I', cliquando no báu e logo em seguida movendo-o para a direção indicada, conforme imagem abaixo, após fazer a edição, é possivel desativar o modo de seleção de items pressionando a mesma tecla de ativação.

![img-13](https://user-images.githubusercontent.com/24687357/178388943-a5212080-334b-442a-82db-6e861bb843ca.png)

O próximo passo agora é colocar um novo portal azul para ser a conexão com o segundo mapa, para isso basta selecionado igual foi realizado no segundo mapa e configurar de maneira que o indice do alvo fique 0, indicando o Spawn de Player e o nome do mapa seja o segundo mapa salvo.

![img-14](https://user-images.githubusercontent.com/24687357/178388961-a2572da4-285a-4531-b808-3cde2129b132.png)

Após isso basta colocar o portal no local indicado, sempre prezando em manter a distância com os portais amarelos.

![img-15](https://user-images.githubusercontent.com/24687357/178388984-87d9a12d-769b-4d49-831c-c205ae3d1514.png)

Vamos aproveitar e adicionar mais alguns detalhes no mapa como sombra para o arbusto, para isso selecione a Environment Tab e selecione a sombra oval.

![img-16](https://user-images.githubusercontent.com/24687357/178389006-5de884e9-4955-45c8-8171-6197cf9c85af.png)

Com a sombra selecionada, altere o subtipo dela para 1, que indica que é um subtipo de sombreamento.

![img-17](https://user-images.githubusercontent.com/24687357/178389017-7ce4e96d-4c13-43b3-a696-e99a3958c99e.png)

Agora já é possivel coloca-la no mapa, mesmo que visivelmente apareça por cima no editor, ao carregar o mapa dentro do jogo ela estará devidamente sobreposta.

![img-18](https://user-images.githubusercontent.com/24687357/178389045-877c47ae-2bd7-47dc-9592-c851c0699056.png)

Porém, ao testar o mapa, surgirá um pequeno problema, onde estão as skills?

![img-19](https://user-images.githubusercontent.com/24687357/178389058-ae31008b-79a6-4eb3-8c2c-174f11bfdac9.png)

![img-20](https://user-images.githubusercontent.com/24687357/178389062-b274c628-44e7-426b-80d9-df0b9e6f5db2.png)

Vamos voltar a sessão de triggers criado no Tutorial 2.

![img-21](https://user-images.githubusercontent.com/24687357/178389103-aceb999f-4cac-4aae-9d4b-3d23576a57a6.png)

E no grupo "triggers" adicione o seguinte código abaixo:

`{   
            "events":
            [
                {"event": "initialization"}
            ], 
            "then": 
            [
                {"action" : "set-gold-all-players", "integerValue": 5000}, 
                {"action" : "game-select-subclass"}
            ]
        }`

![img-22](https://user-images.githubusercontent.com/24687357/178389109-d63e213b-1d39-4b11-875e-ffad02844244.png)

{"event": "initialization"} -> indicador que dispara o evento, neste caso ao abrir o mapa.

{"action" : "set-gold-all-players", "integerValue": 5000} -> adiciona gold para o jogador.

{"action" : "game-select-subclass"} -> abre o menu de seleção de subclasses de acordo com a classe selecionada, igual acontece na Campanha

Feito isso, já é possivel salvar o arquivo e testa-lo no jogo.

![img-23](https://user-images.githubusercontent.com/24687357/178389128-96066620-c4df-4d71-bd78-9eb46d05dc5d.png)

![img-24](https://user-images.githubusercontent.com/24687357/178389141-ec1e34bd-d138-4448-9cdc-1ca19b37f51d.png)

![img-25](https://user-images.githubusercontent.com/24687357/178389150-01ed41b7-4b81-4999-821c-eacb5a3a64fd.png)

#

[Return to Wiki](https://github.com/boltcraft/realm-editor/wiki/realm-editor)