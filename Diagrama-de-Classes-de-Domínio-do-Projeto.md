# 7.1 Construção do diagrama de classes com as principais entidades do domínio (do cenário de negócio):


* Identificar os substantivos na descrição dos casos de uso;
* Os substantivos podem ser geralmente, candidatos a classes;
* Neste momento, não é necessário se preocupar inicialmente com as estruturas de herança e agregação.


Substantivos: 
Cliente, pedido, produto, Impressora 3D, material de impressão e pagamento.

![Untitled](https://user-images.githubusercontent.com/94580080/230654012-4c406ca3-2300-4063-95bb-4aac56e47838.png)

## 7.2 Manter as classes adequadas

* As classes apresentadas possui uma responsabilidade única e distinta, com atributos e métodos específicos que não são encontrados em outra classe.

## 7.3 Dicionário do Modelo

**Classe: Cliente**
* Descrição: Representa um cliente da empresa de impressão 3D. Possui atributos como nome, endereço, e-mail e telefone. Além de métodos para criar, atualizar e visualizar informações do cliente.


**Classe: Pedido**
* Descrição: Representa um pedido feito pelo cliente para impressão de uma ou mais objetos. Possui atributos como data do pedido, status do pedido e informações de entrega. Além de métodos para criar, atualizar e visualizar informações do pedido.


**Classe: Impressora 3D**
* Descrição: Representa uma impressora 3D utilizada para produzir os produtos solicitados pelos clientes. Possui atributos como modelo, velocidade, tecnologia.

**Classe: Material de Impressão**
* Descrição: Representa o material utilizado na impressão 3D. Possui atributos como o tipo de material, cor, infill, preço pelas unidades, e métodos para gerenciar a disponibilidade e uso do material.


**Classe: Pagamento**
* Descrição: Representa um pagamento feito pelo cliente pelo pedido de impressão 3D. Na qual, possui atributos como o valor e data.


**Classe: Plano Mensal**
* Descrição: Representa um plano mensal oferecido pela empresa aos clientes. Possui atributos como valor do planos, quantidade de produtos que podem ser impressos mensalmente e desconto em produtos adicionais. Além dos métodos para gerenciar o plano e sua utilização.

# 7.4 Definição dos nomes das classes conceitualmente

* A classe Pedido se relaciona com a classe Impressora 3D por meio de uma associação de composição. Isso indica que um pedido é composto por uma ou mais impressoras 3D.


* A classe Impressora 3D se relaciona com a classe Material Impressão. Isso indica que uma impressora 3D pode ter vários tipos de material de impressão disponíveis para o uso.


* A classe Pedido se relaciona com a classe Pagamento por meio de uma associação simples. Isso indica que um pedido pode estar relacionado a um pagamento específico, mas um pagamento não está necessariamente vinculado a um pedido específico.


* A classe Pagamento se relaciona com a classe Cliente por meio de uma associação simples. Isso indica que um pagamento é vinculado a um cliente específico.

# 7.5 Identificar os atributos das classes e das classes associativas

**Classes:**

* Cliente: Nome, endereço, telefone, e-mail, plano mensal.
* Pedido: Número do pedido, data de criação, data de entrega, status.
* Impressora 3D: Modelo, nome, velocidade, volume, tecnologia.
* Material Impressão: Data início da criação, data de entrega, quantidade, material, cor, infill.
* Pagamento: Número, nome, data de expiração e valor.

**Atributos das classes associativas:**

* Pedido: quantidade : int
* Material Impressão: quantidade : int
* Cardinalidade: N:N

**Formalização do diagrama de classes:**

* Cliente pode ter um ou mais pedidos: cardinalidade 1 : N
* Impressora 3D pode imprimir muitos pedidos: cardinalidade 1 : N
* Material de impressão pode ser utilizado em um ou mais pedidos: cardinalidade N : N (sendo um caso de classe associativa).
* Pagamento pertence a um e somente um pedido: cardinalidade 1 : 1
* Plano mensal pertence apenas a um cliente: cardinalidade 1: 1

![image_2023-04-07_150456756](https://user-images.githubusercontent.com/94580080/230656277-8ed5bc27-58db-43d1-be2e-76890d6058c7.png)



