## Especificação dos casos de uso

***

## 6.1 Cleverson Pereira da Silva: Gerenciamento de Tickets

![Untitled](https://user-images.githubusercontent.com/94580080/227803886-44d69fb1-8d54-4dc6-847b-a50ca9b5f6f6.png)


## 6.2 Diagrama de caso de uso

| Identificador | UC01 |
| --- | --- |
| Caso de uso geral | Acesso do especialista de suporte |
| Ator primário | Especialista de suporte ao cliente |
| Ator secundário | Usuário |
| Sumário | O especialista em suporte técnico deve proceder com o acesso ao sistema para realizar a análise do caso em questão e, posteriormente, fornecer uma resposta apropriada. |
| Pré-condição | Usuário relatar um problema |
| Pós-condição | Especialista de suporte técnico analisar e fornecer resposta. |

## 6.3 Fluxo Principal
| Fluxo principal | Ações do autor |
| --- | --- |
| 1 | O usuário clica no botão “Suporte”. |
| 2 | O sistema apresentará três campos, sendo eles:<br>- Excluir Ticket<br>- Editar Ticket<br>- Visualizar Ticket |
| 3 | O usuário clica e realiza o campo conforme seu desejo. |
| 4 | O sistema armazena as informações do suporte em um banco de dados. |
| 5 | O sistema registra as mudanças vinculadas com o usuário e o suporte. |
| 6 | Caso de uso encerrado. |

## 6.4 Fluxo Alternativo

<table>
  <tr>
    <td>Ações do autor</td>
    <td>Ações do sistema</td>
  </tr>
  <tr>
    <td>1. Pode ocorrer falha na conexão com o sistema, o especialista de suporte pode ter problemas ao tentar se conectar ao sistema de suporte, o que pode impedir a análise do caso do cliente.</td>
    <td>1. O sistema deve fornecer um feedback ao usuário sobre o problema e orientar o especialista a verificar a conexão com a internet ou outros problemas de rede.</td>
  </tr>
  <tr>
    <td>1. Problemas de comunicação com o cliente, na qual o especialista pode ter dificuldades em se comunicar com o cliente devido a barreiras de idioma.</td>
    <td>2. O sistema deve fornecer uma mensagem ao usuário sobre o problema e orientar a buscar ajuda de tradutores, ou especialistas a buscar.</td>
  </tr>
  <tr>
    <td>1. Falha no registro de atendimento, o especialista pode falhar ao registrar o atendimento ou a solução proposta no sistema de suporte, causando problemas no histórico de atendimentos.</td>
    <td>2. O sistema deve orientar o especialista a registar o atendimento corretamente e a solução proposta.</td>
  </tr>
</table>

## 6.1 Gustavo Teixeira dos Santos: Análise e sugestão de melhorias em projeto 

![image_2023-03-26_180648959](https://user-images.githubusercontent.com/94580080/227804656-3fec401d-8a9d-4d63-9902-745bc26db286.png)

<html>
<body>
<!--StartFragment-->

## 6.2 Diagrama de caso de uso
Identificador | UC02.
-- | --
Caso de uso geral | Análise e sugestão de melhorias em projeto pelo designer especialista
Ator primário | Designer 3D
Ator secundário | Usuário
Sumário | O sistema deve permitir que o designer especialista consiga entrar em contato com o cliente para sugerir correções e melhorias no projeto.
Pré-condição | Usuário enviar projeto para análise pelo designer
Pós-condição | Especialista ter analisado o projeto entrando em contato com o usuário fornecendo sugestões de correções e melhorias.

## 6.3 Fluxo Principal
<table>
  <caption></caption>
  <tr>
    <th>Ações do autor</th>
  </tr>
  <tr>
    <td>1. O usuário clica no botão “Pedido”.</td>
  </tr>
  <tr>
    <td>2. O sistema apresentará quatro campos, sendo eles:<br>
        - Adicionar itens ao pedido<br>
        - Remover itens do pedido<br>
        - Cancelar pedido<br>
        - Visualizar itens do pedido</td>
  </tr>
  <tr>
    <td>3. O usuário clica e realiza o campo conforme seu desejo.</td>
  </tr>
  <tr>
    <td>4. O sistema armazena as informações do suporte em um banco de dados.</td>
  </tr>
  <tr>
    <td>5. O sistema registra as mudanças vinculadas com o usuário e o suporte.</td>
  </tr>
  <tr>
    <td>6. Caso de uso encerrado.</td>
  </tr>
</table>

## 6.4 Fluxo Alternativo
<table>
  <tr>
    <td>Ações do autor</td>
    <td>Ações do sistema</td>
  </tr>
  <tr>
    <td>2. Pode ocorrer falha no sistema, ao iniciar ou não iniciar corretamente, o que pode impedir o usuário de usar o sistema.</td>
    <td>2. O sistema deve fornecer um feedback sobre o problema e orientar o usuário a tentar novamente.</td>
  </tr>
  <tr>
    <td>3. Problemas de compatibilidade, onde o usuário pode encontrar problemas de compatibilidade entre o software e o especialista 3D, como o hardware e software que ambos estão usando.</td>
    <td>4. Nesse caso, o sistema deve informar sobre o problema e orientar o usuário a atualizar o software ou hardware para resolver o problema.</td>
  </tr>
  <tr>
    <td>3. Caso de vulnerabilidade, problemas de segurança, indicando que o software pode ser vulnerável. Podem ser exploradas por hackers, podendo causar danos no sistema.</td>
    <td>4. O sistema deve fornecer uma mensagem ao usuário para a orientação sobre o risco de atualização de software, podendo tomar outras medidas para proteger o sistema.</td>
  </tr>
</table>


## 6.1 Natália de Fátima Teixeira: Análise e modificação da assinatura.

![image_2023-03-26_182748549](https://user-images.githubusercontent.com/94580080/227805641-5cdbbc5a-7ac7-4668-ab60-787f8a3ad348.png)

## 6.2 Diagrama de caso de uso
<table>
  <caption></caption>
  <tr>
    <th>Identificador</th>
    <th>UC03.</th>
  </tr>
  <tr>
    <td>Caso de uso geral</td>
    <td>Alteração de assinatura</td>
  </tr>
  <tr>
    <td>Ator primário</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Sumário</td>
    <td>O sistema deve permitir que o usuário consiga ter acesso aos planos para suas mudanças conforme seu desejo.</td>
  </tr>
  <tr>
    <td>Pré-condição</td>
    <td>Usuário possui acesso ao sistema que contém as assinaturas a serem analisadas, visualizadas e editadas.</td>
  </tr>
  <tr>
    <td>Pós-condição</td>
    <td>A assinatura foi analisada e modificada de acordo com as alterações solicitadas pelo usuário.</td>
  </tr>
</table>

## 6.3 Fluxo principal
<table>
  <caption></caption>
  <tr>
    <th>Ações do autor</th>
  </tr>
  <tr>
    <td>1. O usuário clica no botão "Assinaturas".</td>
  </tr>
  <tr>
    <td>2. O sistema apresentará quatro campos, sendo eles:
      <ul>
         <p>-	Visualizar planos de assinatura</p>
         <p>-	Assinar plano</p> 
         <p>-	Alterar plano</p> 
         <p>-	Cancelar plano de assinatura</p>
      </ul>
    </td>
  </tr>
  <tr>
    <td>3. O usuário clica e realiza o campo conforme seu desejo.</td>
  </tr>
  <tr>
    <td>4. O sistema armazena as informações do suporte em um banco de dados.</td>
  </tr>
  <tr>
    <td>5. O sistema registra as mudanças vinculadas com o usuário e o suporte.</td>
  </tr>
  <tr>
    <td>6. Caso de uso encerrado.</td>
  </tr>
</table>

## 6.4 Fluxo Alternativo

<table>
  <thead>
    <tr>
      <th>Ações do autor </th>
      <th>Ações do sistema</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>3. O usuário tenta acessar a funcionalidade sem ter as permissões necessárias.</td>
      <td>4. Nesse caso, o sistema deve exibir uma mensagem de erro informando ao usuário que ele não tem autorização para acessar essa funcionalidade.</td>
    </tr>
    <tr>
      <td>5. Durante a análise da assinatura, ocorre uma falha no processamento de imagem ou outra parte do sistema.</td>
      <td>6. Nesse caso, o sistema deve exibir uma mensagem orientando a tentar novamente mais tarde ou entrar em contato com o suporte.</td>
    </tr>
    <tr>
      <td>5. O usuário tenta acessar uma funcionalidade ou realizar uma ação para a qual ele não tem permissões.</td>
      <td>6. O sistema deve fornecer uma mensagem de erro informando que o usuário não tem permissão para realizar tal ação.</td>
    </tr>
  </tbody>
</table>

