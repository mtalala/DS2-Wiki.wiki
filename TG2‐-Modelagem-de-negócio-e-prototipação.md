# TG2‐ Modelagem de negócio e prototipação

<br>

# 👥 Integrantes do Grupo <br>
* CAROLINA SUN RAMOS NANTES DE CASTILHO - 10386494 <br>
* JULIA DAGRELA ARAUJO -  10426655 <br>
* LUANA XIN YI WU - 10418571 <br>
* MILLIE TALALA ZOGHEIB - 10443653 <br>
* RAFAEL CARVALHO CORDEIRO -  10437533 <br>

<br>

# 📌 Modelo de Domínio:

<br>

![DiagramaDominioFinal drawio](https://github.com/user-attachments/assets/63abb212-d41a-41aa-a034-aeccf5b41ad1)


## ✏️ Descrição da modelagem: 

As classes conceituais do sistema foram principalmente definidas a partir da análise de frases nominais extraídas de casos de uso relevantes, permitindo a identificação clara dos elementos fundamentais que compõem o domínio do problema.

No que diz respeito ao processo de pagamento de faturas, foram adotados os padrões de análise específicos para o gerenciamento de faturamento e cobrança, como o padrão de "Processamento de Faturas". Esse padrão captura as nuances necessárias para lidar com a criação, validação e recebimento de pagamentos. Além disso, a implementação de outros padrões relacionados a bibliotecas ajudou a estruturar a arquitetura do sistema.

Quanto às modificações realizadas no caso de uso referente ao pagamento, foi alterado a classe associada à fatura, uma vez que as adequamos para o cenário de empréstimo de livro, diferentemente do padrão de venda de produtos. Nesse mesmo sentido, foi-se omitido as interfaces de validação para encaixar no nosso modelo de negócio.

# 📌 Prototipação:

## Fluxo 1

![1](https://github.com/user-attachments/assets/f76461e9-36a2-4da8-9b6a-c42015c24e31)

Ao clicar no ícone da biblioteca presente em todas as páginas, o usuário Cliente ou Bibliotecário retorna para a página inicial do site.

<hr>

## Fluxo 2

![2](https://github.com/user-attachments/assets/49f18da8-0db7-49d7-9de5-970909deeb98)

1. Esta página exibe para o Cliente um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário, presente em todas as páginas, o ícone foi acessado.
2. Esta página exibe o perfil do usuário Cliente com suas informações e um botão para Logout.

<hr>

## Fluxo 3

![3](https://github.com/user-attachments/assets/9265f191-ef0b-43f2-9694-35f8df9f4f18)

1. Esta página exibe para o Bibliotecário um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário, presente em todas as páginas, o ícone foi acessado.
2. Esta página exibe o perfil do usuário Bibliotecário com suas informações e um botão para Logout.

<hr>

## Fluxo 4 - Solicitar Empréstimo

![4](https://github.com/user-attachments/assets/783c17bc-4b4e-4b99-9ff1-65e4124ebe12)

1. Esta página exibe para o Cliente um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário. Ao clicar na opção de Catálogo, leva para a página 2.
2. Esta página apresenta o catálogo com os livros da biblioteca, e possui uma barra superior para realizar a pesquisa por nome do livro ou nome do autor. Um livro foi acessado.
3. Esta página possui as informações sobre o livro, indica a disponibilidade Disponível e possui um botão para realizar o empréstimo. Caso o botão de empréstimo seja pressionado, leva para a página 4.
4. Esta página exibe uma instrução para o usuário Cliente sobre como finalizar o requerimento de empréstimo.

<hr>

## Fluxo 5 - Reservar Livro

![5](https://github.com/user-attachments/assets/c2c1107b-a16e-419d-aace-6285b7202641)

1. Esta página exibe para o Cliente um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário. O Catálogo foi acessado.
2. Esta página apresenta o catálogo com os livros da biblioteca, e possui uma barra superior para realizar a pesquisa por nome do livro. Um livro foi acessado.
3. Esta página possui as informações sobre o livro, indica a disponibilidade Indisponível e possui um botão para reservar o livro. O botão de reserva foi pressionado.
4. Esta página indica o número do usuário Cliente na fila de espera, exibe uma instrução para o usuário Cliente sobre a notificação e como prosseguir com o requerimento de empréstimo.

<hr>

## Fluxo 6 - Renovar empréstimo

![6](https://github.com/user-attachments/assets/d6e1a1ca-83f8-48da-a881-43179d642a02)

1. Esta página exibe para o Cliente um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário.O Histórico de Empréstimos foi acessado.
2. Esta página possui uma lista com o histórico de empréstimos e informa o estado em que se encontram os empréstimos do usuário Cliente. O empréstimo em andamento foi acessado.
3. Esta página possui as informações sobre o livro emprestado, apresenta a data de devolução e um botão para realizar a renovação do empréstimo, o botão de renovação foi pressionado.
4. Esta página exibe a confirmação da renovação de empréstimo, informa a data de devolução e mais informações.

<hr>

## Fluxo 7 

![7](https://github.com/user-attachments/assets/f59e94a0-2caf-4bf7-bdb3-45f084e5ea39)

1.Esta página exibe para o Cliente um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário, o Histórico de Empréstimos foi acessado.
2. Esta página possui uma lista com o histórico de empréstimos e informa o estado em que se encontram os empréstimos do usuário Cliente, o empréstimo devolvido ao prazo foi acessado.
3. Esta página exibe as informações, datas, e outros dados sobre os empréstimos devolvidos ao prazo pelo cliente 

<hr>

## Fluxo 8 - Devolver Livro

![8](https://github.com/user-attachments/assets/9af131ce-f415-4398-85e6-229afe96a312)

1. Esta página exibe para o Cliente um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário, a Devolução do Livro foi acessada.
2. Esta página apresenta as instruções sobre a devolução do livro na biblioteca.

<hr>

## Fluxo 9

![9](https://github.com/user-attachments/assets/2cf30c8d-d671-44fa-b901-5f6297af3e40)

1. Esta página exibe para o Cliente um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário, a Notificações foi acessada.
2. Esta página exibe as notificações com as atualizações e avisos do site.

<hr>

## Fluxo 10 - Pagar Multa

![10](https://github.com/user-attachments/assets/f57d8b47-3dd5-4d99-8a3e-280fc39516b2)

1. Esta página exibe para o Cliente um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário, as Pendências foram acessadas.
2. Está página apresenta um alerta sobre uma multa pendente, a multa foi acessada.
3. Esta página contém as informações sobre a fatura e um botão para prosseguir com o pagamento da multa, o botão de pagamento foi pressionado.
4. Esta página exibe dois botões com as opções de pagamento do usuário Cliente, o botão foi selecionado.

![11](https://github.com/user-attachments/assets/3789f99a-602d-4dc1-8186-1a3cbc053cf1)

5. Esta página exibe um aviso de que o pagamento de forma 1 foi realizado
5. Esta página exibe um aviso de que o pagamento de forma 2 foi realizado

<hr>

## Fluxo 12 - Atualizar Informações Livros

![12](https://github.com/user-attachments/assets/1fb6bd76-d617-4994-bbc7-2ba7a567b348)

1. Esta página exibe para o Bibliotecário um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário, o Catálogo foi acessado.
3. Esta página apresenta o catálogo com os livros da biblioteca, possui uma barra superior para realizar a pesquisa por nome do livro, e dois botões para o Bibliotecário, um para adicionar novo livro e outro para editar informações de livros já cadastrados. O botão de atualizar as informações do livro foi pressionado.
4. Esta página contém os campos para serem preenchidos pelo Bibliotecário e dois botões, um para para cancelar e outro para salvar as alterações. O botão de Salvar Mudanças foi pressionado.
5. Esta página exibe a confirmação sobre as alterações realizadas.

<hr>

## Fluxo 13 - Adicionar Livro

![13](https://github.com/user-attachments/assets/df171e09-6ae2-4e34-90ff-b5826f993bc8)

1. Esta página exibe para o Bibliotecário um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário, o Catálogo foi acessado.
2. Esta página apresenta o catálogo com os livros da biblioteca, possui uma barra superior para realizar a pesquisa por nome do livro, e dois botões para o Bibliotecário. O botão de adicionar livro foi pressionado.
3. Esta página contém os campos para serem preenchidos pelo Bibliotecário e dois botões para cancelar e salvar as alterações, o botão de Salvar informações foi pressionado.
4. Esta página exibe um aviso de que as informações foram salvas com sucesso.

<hr>

## Fluxo 14 - Adicionar Cliente

![14](https://github.com/user-attachments/assets/0b185b86-99bc-4d68-bd58-77d12bf5baf4)

1. Esta página exibe para o Bibliotecário um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário, os Clientes foram acessados.
2. Esta página possui uma lista de clientes cadastrados, apresenta seus dados, e um botão para Adicionar Cliente, o botão foi pressionado.
3. Esta página contém os campos para serem preenchidos pelo Bibliotecário, e dois botões para cancelar e adicionar um cliente novo, o botão de adicionar foi pressionado.
4. Esta página exibe a confirmação sobre as alterações realizadas.

<hr>

## Fluxo 15 - Registrar Novo empréstimo

![15](https://github.com/user-attachments/assets/468331f7-08ed-458f-84ce-12960a6d7171)

1. Esta página exibe para o Bibliotecário um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário, o Gerenciar Empréstimos foi acessado.
2. Esta página possui uma lista de clientes cadastrados, apresenta seus dados, e três botões para Registrar Novo Empréstimo, Registrar Renovação Empréstimo e Registrar Devolução. O botão Registrar Novo Empréstimo foi pressionado.
3. Esta página contém os campos para serem preenchidos pelo Bibliotecário, e dois botões para cancelar e registrar um novo empréstimo. O botão de Novo Empréstimo foi pressionado.
4. Esta página exibe a confirmação de que o empréstimo foi realizado e de que será gerado um recibo.

<hr>

## Fluxo 16 -Renovar Empréstimo - biliotecário

![16](https://github.com/user-attachments/assets/f6a3687e-49c9-49c4-aace-4f07601cf7e6)

1. Esta página exibe para o Cliente um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário, o Gerenciar Empréstimos foi acessado.
2. Esta página possui uma lista de clientes cadastrados, apresenta seus dados, e três botões para Registrar Novo Empréstimo, Registrar Renovação Empréstimo e Registrar Devolução. O botão de renovação de empréstimo foi pressionado.
3. Esta página exibe a confirmação sobre as alterações realizadas.

<hr>

## Fluxo 17 - Devolução Livro - bibliotecário

![17](https://github.com/user-attachments/assets/00112b73-2d55-45af-a76f-567187ab65af)

1. Esta página exibe para o Cliente um menu de botões com as opções de navegação pelo site e um ícone para acessar o perfil do usuário, o Gerenciar Empréstimos foi acessado.
2. Esta página possui uma lista de clientes cadastrados, apresenta seus dados, e três botões para Registrar Novo Empréstimo, Registrar Renovação Empréstimo e Registrar Devolução. O botão Registrar Devolução foi pressionado.
3. Esta página contém os campos para serem preenchidos pelo Bibliotecário, e dois botões para cancelar e confirmar a devolução, o botão de Confirmar Devolução foi pressionado.
4. Esta página exibe a fatura a ser paga e um botão para Realizar Pagamento, o botão foi acessado.

<hr>

## Fluxo 18 - Pagar multa- bibliotecário

![18](https://github.com/user-attachments/assets/00659de1-edd6-4a84-9860-6ea8ff5f040a)

1. Esta página contém as opções de pagamento da devolução, o botão foi selecionado.
2. Esta página exibe a confirmação sobre o pagamento realizado.








