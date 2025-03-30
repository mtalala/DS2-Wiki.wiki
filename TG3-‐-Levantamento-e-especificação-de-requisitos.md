
<br>

## 👥 Integrantes do Grupo <br>
* CAROLINA SUN RAMOS NANTES DE CASTILHO - 10386494 <br>
* JULIA DAGRELA ARAUJO -  10426655 <br>
* LUANA XIN YI WU - 10418571 <br>
* MILLIE TALALA ZOGHEIB - 10443653 <br>
* RAFAEL CARVALHO CORDEIRO -  10437533 <br>

<br>

# Especificação Suplementar 

<br>

## 📌 Histórico de Revisões 

| Versão | Data | Descrição | Autor |
|--------------------|-----------|------------|------------|
| Levantamento e especificação de requisitos |28/03/2025|Primeiro levantamento de requisito. A ser refinada, principalmente durante a elaboração. | Carolina Sun Ramos Nantes de Castilho - 10386494 Julia Dagrela Araujo - 10426655 Luana Xin Yi Wu - 10418571 Millie Talala Zogheib - 10443653 Rafael Carvalho Cordeiro - 10437533 

<br>

## 📌 Introdução 

Este documento tem como objetivo apresentar o levantamento e a especificação dos requisitos do sistema para a automação de processos em bibliotecas. Nele, foram definidos os requisitos funcionais e não funcionais necessários para o desenvolvimento do sistema. O trabalho busca implementar um sistema eficiente, seguro e que atenda às necessidades dos usuários, sejam bibliotecários ou clientes. 

<br>

## 📌 Segurança 

* Toda utilização requer autenticação do usuário através de login e senha de acesso. 
* O sistema garante a confidencialidade conforme a lei de proteção de dados. 

A segurança dos clientes é uma parte fundamental do sistema, garantir a confidência dos dados do usuário e históricos de empréstimos, assegurando assim o armazenamento seguro e protegido das informações do cliente por criptografia. 

<br>

## 📌 Usabilidade 

* A interface do sistema deve ser intuitiva e acessível, permitindo que usuários realizem empréstimos e devoluções sem necessidade de treinamento avançado. 

* O sistema deve adaptar automaticamente seu layout para diferentes dispositivos, como smartphones e computadores, para garantir uma experiência constante em cada formato de tela. 

A experiência do usuário deve ser simples e eficiente, permitindo que qualquer tarefa seja realizada de forma natural e sem complicações. Além disso, a navegação deve ser consistente, adaptando-se automaticamente a diferentes dispositivos e formatos de tela. 

<br>

## 📌 Confiabilidade 

* O sistema deve realizar backups diários dos dados para prevenir a perda de informações em casos de falhas de hardware ou software. 

* O sistema deve ser capaz de retomar a operação caso seja interrompido durante um processo de empréstimo ou pagamento. 

* O sistema deve enviar confirmações de transação para o usuário após operações críticas como pagamentos, empréstimos e devoluções realizados 

A segurança e continuidade das operações devem ser garantidas, com medidas que protejam os dados e permitam a retomada das atividades em caso de falhas. Além disso, a comunicação com o usuário deve ser simples e confiável, sendo exibidas confirmações após transações importantes. 

<br>

## 📌 Desempenho 

* O sistema deve processar solicitações de empréstimo e devolução de livros em um tempo médio inferior a 3 segundos. 

* O sistema deve garantir que as buscas no catálogo de livros sejam realizadas em no máximo 2 segundos. 

* O sistema deve suportar até 100 usuários simultâneos acessando o sistema sem degradação de desempenho 

* O sistema deve ser capaz de processar pelo menos 50 requisições simultâneas sem degradação de desempenho. 

A performance do sistema deve ser ágil e eficiente, de forma que as solicitações e buscas sejam processadas rapidamente, sem comprometer a experiência do usuário. Além disso, o sistema precisa suportar diversos acessos simultâneos sem apresentar queda de desempenho. 

<br>

## 📌 Lista de Requisitos Funcionais: 

<br>

| Tipos de Requisito | Requisito | Prioridade |
|--------------------|-----------|------------|
| RF01 | O bibliotecário pode cadastrar novos produtos no catálogo. | Alta |
| RF02 | O bibliotecário pode modificar informações do produto. | Média |
| RF03 | O sistema deve permitir que o bibliotecário realize o cadastro de novos clientes. | Alta |
| RF04 | O bibliotecário pode gerenciar novo empréstimo para clientes. | Alta |
| RF05 | O bibliotecário pode registrar renovação de empréstimos. | Média |
| RF06 | O bibliotecário deve registrar devolução do produto no sistema. | Alta |
| RF07 | O sistema deve permitir ao cliente acessar o catálogo de livros. | Alta |
| RF08 | O sistema deve permitir que o cliente busque livros no catálogo. | Alta |
| RF09 | O sistema deve retornar os itens encontrados com a respectiva disponibilidade quando o cliente realizar uma busca. | Alta |
| RF10 | O sistema deve informar a disponibilidade do livro ao cliente após a busca. | Alta |
| RF11 | O sistema deve permitir que o cliente faça uma reserva para um livro indisponível. | Alta |
| RF12 | O sistema deve registrar o pedido de reserva vinculando o cliente à fila de espera. | Alta |
| RF13 | O sistema deve registrar a posição do cliente na fila de espera para um livro reservado. | Baixa |
| RF14 | O sistema deve permitir que o cliente solicite o empréstimo de um livro disponível. | Alta |
| RF15 | O sistema deve calcular a data limite de devolução a partir da data do requerimento de empréstimo. | Alta |
| RF16 | O sistema deve gerar um comprovante de empréstimo com os dados do livro, cliente e data limite de devolução. | Alta |
| RF17 | O cliente deve poder renovar um empréstimo. | Alta |
| RF18 | O sistema deve realizar a renovação da data de devolução e gerar um novo comprovante. | Média |
| RF19 | O sistema deve verificar se o livro possui reservas antes de permitir a renovação. | Média |
| RF20 | O sistema deve calcular e atualizar a data de devolução após a renovação do empréstimo. | Alta |
| RF21 | O sistema deve calcular possíveis multas caso o livro seja devolvido após o prazo. | Alta |
| RF22 | O sistema deve disponibilizar opções de pagamento para multas de atraso. | Média |
| RF23 | O sistema deve registrar a quitação do pagamento da multa após a confirmação do bibliotecário. | Média |
| RF24 | O bibliotecário deve poder fazer login e autenticar sua identidade. | Alta |
| RF25 | O cliente deve poder fazer login e autenticar sua identidade. | Alta |

<br>

## 📌 Descrição dos requisitos Funcionais: 

* **Bibliotecário - Cadastros (RF01, RF03):** 

O sistema possibilita a adição de novos recursos, como a criação de produtos e clientes novos, e acrescentar suas informações de forma estruturada no momento do cadastro, como nome, descrição, categoria e preço para produtos, além de nome, endereço, contato e outras informações relevantes para clientes. 
 

* **Bibliotecário - Registros (RF02, RF04, RF05, RF06):**

O sistema é capaz de gerir as informações cadastradas, e realizar o registro de novas ações de empréstimos, devoluções e renovações, garantindo o controle da biblioteca. Os registros devem incluir os detalhes, como a data, o cliente vinculado, o exemplar e os prazos estabelecidos. 

* **Cliente - Catálogo de livros (RF07, RF08, RF09, RF10):**

Para acessar o sistema, o cliente deve autenticar-se utilizando login e senha (RF24). Após a autentificação, o cliente pode navegar pelo catálogo de livros disponíveis na biblioteca. O sistema deve fornecer funcionalidades de busca avançada, permitindo que o cliente filtre os livros por título, autor ou gênero. Uma vez realizada a busca, o sistema exibe os itens encontrados e informa sua disponibilidade em tempo real, permitindo ao cliente tomar decisões sobre reservas ou empréstimos. 
 

* **Cliente – Reservas (RF11, RF12, RF13):**

Caso um livro desejado não esteja disponível no momento da busca, o cliente opta por realizar uma reserva. Para isso, o sistema processa a solicitação, vinculando o cliente a uma lista de espera para o livro desejado e a posição do cliente na fila de espera. 
 

* **Cliente – Empréstimo (RF14, RF15, RF16):** 

Quando um livro está disponível, o Cliente pode solicitar seu empréstimo diretamente pelo sistema. O sistema deve validar a solicitação, verificando se o cliente atende aos critérios de empréstimo (como o limite de livros emprestados simultaneamente). Caso o empréstimo seja aprovado, o sistema atualiza sua disponibilidade no catálogo, calcular a data limite de devolução e gera um comprovante eletrônico contendo os dados do livro, do cliente e as datas. 
 

* **Cliente – Renovação de empréstimo (RF17, RF18, RF19, RF20):** 

O cliente pode solicitar a renovação de um empréstimo diretamente pelo sistema. O sistema deve verificar se há reservas pendentes para o livro em questão. Caso não haja reservas e a renovação seja permitida, o sistema atualiza a data de devolução e gera um novo comprovante com as informações atualizadas do empréstimo. Esse processo garante que os livros sejam compartilhados de forma justa entre os usuários da biblioteca. 
 

* **Cliente – Devolução de livros (RF06, RF21):**

Para devolver um livro, o cliente deve comparecer à biblioteca e entrega ao bibliotecário.   O bibliotecário registra a devolução e o sistema se houve atraso na entrega, valor da fatura. Se o livro foi devolvido dentro do prazo, o sistema atualiza a disponibilidade do livro no catálogo.  
 

* **Cliente – Pagamento de multas (RF22, RF23):**  

Se um livro for devolvido com atraso, o sistema calcula automaticamente o valor da multa com base no tempo de atraso. Após a confirmação do valor, o sistema apresenta ao cliente as opções de pagamento disponíveis. O cliente pode efetuar o pagamento diretamente na biblioteca. Assim que o pagamento for confirmado o sistema deve registrar a quitação. 

* **Cliente e Bibliotecário - (RF24, RF25):** 

O sistema deve permitir que tanto o cliente quanto o bibliotecário realizem o login para que possam acessar suas respectivas funcionalidades dentro da biblioteca. O login ocorrerá através de um nome de usuário ou e-mail e senha, assegurando que cada usuário só tenha acesso às funcionalidades relacionadas ao seu perfil. 

<br>

## 📌 Regras de negócio: 

**1. Autenticação Obrigatória **

* Todo acesso ao sistema requer autenticação via login e senha (usuário/cliente e bibliotecário). 

* Nenhuma ação pode ser realizada sem login e senha validados 

* Credenciais devem ser armazenadas de forma criptografada. 

 

**2. Proteção de Dados** 

* Dados pessoais e históricos de empréstimos devem seguir a  

* Acesso a informações sensíveis é restrito por perfil (cliente/bibliotecário). 

 

**3. Interface  **

* O sistema deve permitir empréstimos, renovações e buscas sem necessidade de treinamento. 

* Mensagens de erro devem ser claras e direcionar o usuário à solução. 

* Clientes só veem seus próprios empréstimos; bibliotecários têm acesso completo. 

*  Apenas bibliotecários podem adicionar títulos ao acervo, com todos os detalhes preenchidos no formulário 

* Dados de livros podem ser ajustados, mas o histórico de empréstimos não pode ser alterado. 

* Qualquer usuário logado pode procurar livros, filtrando por título, autor ou categoria 

 

**4. Prazos e Limites **

* Cada cliente pode emprestar no máximo 2 livros simultaneamente. 

* O prazo padrão para devolução é de 7 dias, podendo ser renovado uma vez por mais 7 dias. 

**2. Renovações  **

* A renovação só pode ser feita se não houver reserva pendente para o mesmo livro. 

* Renovações podem ser realizadas online ou presencialmente. 

**3. Multas **

* Caso um livro seja devolvido após o prazo, será cobrada uma multa de R$ 1,00 por dia de atraso, bloqueando novos empréstimos até o pagamento. 

**4. Reservas **

* Se um livro estiver emprestado, o cliente pode entrar na fila e será avisado quando chegar sua vez. 

* Quando um livro é devolvido, vai direto para o próximo da fila, não ficando disponível para empréstimo geral. 


**7. Notificação **

* Toda ação importante (empréstimo, renovação, pagamento) gera um comprovante para o usuário. 

**8. Sistema e desempenho **

* O sistema deve responder em até 3 segundos, mesmo com 100 pessoas usando ao mesmo tempo. 

* Backup Diário: Todos os dados são copiados automaticamente para evitar perdas. 

* Recuperação de Falhas: Se o sistema cair durante uma operação, retoma de onde parou sem perder informações. 

**9. Restrições e Validações **

* Clientes com pendências não podem pegar novos livros. 

**10. Responsabilidade pelo Livro **

* O cliente é responsável por devolver o livro em bom estado. 

* Em caso de perda ou dano, o cliente deverá repor o exemplar ou pagar uma taxa equivalente ao valor do livro. 