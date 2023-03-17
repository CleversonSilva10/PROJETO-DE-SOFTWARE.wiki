
## 4.1 Lista de atividades de negócio em que cada elemento participa

•	Especialista em Impressão 3D - O especialista em impressão 3D é responsável por operar as impressoras 3D, manter a qualidade da impressão e selecionar os melhores materiais para as diferentes impressões. Ele também é responsável por realizar a manutenção e reparos nas impressoras, garantindo que estejam sempre em boas condições.

•	Designer 3D - O designer 3D é responsável por transformar as ideias e projetos dos clientes em modelos digitais prontos para impressão 3D. Ele trabalha em estreita colaboração com os clientes para entender suas necessidades e transformá-las em modelos 3D viáveis.

•	Especialista em Suporte ao Cliente - O especialista em suporte ao cliente é responsável por ajudar os clientes com quaisquer problemas ou dúvidas relacionadas à impressão 3D. Ele trabalha em estreita colaboração com os clientes, oferecendo suporte técnico para ajudá-los a enviar seus modelos de impressão, solucionar problemas técnicos ou selecionar os melhores materiais.

•	Software - O software é responsável por gerenciar as solicitações requeridas pelos clientes para enviar seus modelos de impressão e gerenciar suas assinaturas mensais.

•	Cliente: seria enviar seus modelos 3D para impressão, escolher os materiais e opções de impressão que deseja, gerenciar suas assinaturas mensais e acompanhar o status de seus pedidos por meio da aplicação (software) oferecida pela empresa. Além disso, o usuário pode fornecer feedback à empresa sobre a qualidade dos serviços de impressão e solicitar suporte técnico e atendimento ao cliente, se necessário.

## 4.2 Diagrama do modelo do negócio:

![AWS Architecture Diagram (5)](https://user-images.githubusercontent.com/94580080/225776110-4f051f1c-6a6f-478c-8348-e2bb3ad4c882.png)

## 4.3 Levantamento de requisitos do software

> •	Registro de usuário: O software deve permitir que os usuários se cadastrem e criem uma conta para enviar seus pedidos.

> •	Gerenciamento de pedidos: O software deve ter uma interface fácil de usar para gerenciar pedidos de impressão 3D, onde os usuários possam enviar seus arquivos de modelo 3D, escolher materiais e definir opções de impressão, como resolução e tamanho.

> •	Visualização de modelo 3D: O software deve permitir que os usuários visualizem seus modelos 3D antes de enviá-los para impressão, permitindo-lhes verificar erros e fazer ajustes necessários antes da impressão.

> •	Calculadora de custos: O software deve incluir uma calculadora de custos que permita aos usuários estimar o preço de seus pedidos com base no material, tamanho e opções de impressão selecionados.

> •	Opções de pagamento: O software deve permitir que os usuários façam pagamentos online, usando cartão de crédito, transferência bancária ou outras opções de pagamento eletrônico.

> •	Status de pedido: O software deve fornecer aos usuários informações sobre o status do seu pedido, como a data de entrega prevista e atualizações de rastreamento.
> •	Comunicação com o cliente: O software deve permitir que os usuários se comuniquem diretamente com a equipe de atendimento ao cliente, caso tenham dúvidas ou necessitem de assistência adicional.

> •	Sistema de arquivamento: O software deve ter um sistema de arquivamento que permita que os usuários armazenem e gerenciem seus modelos 3D enviados, histórico de pedidos e recibos.

> •	Suporte a vários formatos de arquivo: O software deve suportar vários formatos de arquivo 3D para permitir que os usuários enviem modelos de diferentes softwares de modelagem 3D.



## 4.4 Informações de entrada e saída de cada atividade de negócio

Receber pedidos de impressão 3D
> •	Entrada: informações do cliente, como nome, endereço de e-mail, modelo 3D para impressão, material de escolha e opções de impressão.

> •	Saída: confirmação do pedido, prazo de entrega, custos e opções de pagamento.

Selecionar materiais e opções de impressão
> •	Entrada: pedido do cliente, informações do catálogo de materiais e opções de impressão.

> •	Saída: lista de materiais e opções selecionados.

Configurar a impressora 3D
> •	Entrada: lista de materiais e opções selecionados, modelo 3D do cliente.

> •	Saída: impressora 3D configurada e pronta para impressão.

Imprimir o modelo 3D
> •	Entrada: impressora 3D configurada, modelo 3D do cliente.

> •	Saída: modelo 3D impresso de acordo com as especificações do cliente.

Testar e inspecionar o modelo 3D impresso
> •	Entrada: modelo 3D impresso.

> •	Saída: modelo 3D inspecionado e testado quanto à qualidade, precisão e conformidade com as especificações do cliente.

Entregar o modelo 3D impresso ao cliente
> •	Entrada: modelo 3D impresso, informações de entrega do cliente.

> •	Saída: modelo 3D entregue ao cliente dentro do prazo acordado.

Fornecer suporte técnico e atendimento ao cliente
> •	Entrada: solicitações de suporte técnico e atendimento ao cliente do cliente.

> •	Saída: suporte técnico e atendimento ao cliente fornecidos ao cliente de acordo com as políticas e procedimentos da empresa.

