## TG1 ‐ Cenário de negócio, concepção do sistema e modelo de caso de uso


<br>

## 👥 Integrantes do Grupo <br>
* CAROLINA SUN RAMOS NANTES DE CASTILHO - 10386494 <br>
* JULIA DAGRELA ARAUJO -  10426655 <br>
* LUANA XIN YI WU - 10418571 <br>
* MILLIE TALALA ZOGHEIB - 10443653 <br>
* RAFAEL CARVALHO CORDEIRO -  10437533 <br>

<br>

# Cenário de Negócio / Concepção - Biblioteca

## 📌 **O problema ou oportunidade percebida:** 
Bibliotecas enfrentam dificuldades na gestão de empréstimos, estoque e recomendação de títulos para clientes.

<br>

## 📌 **A razão ou justificativa para esta demanda:** 
O controle manual ou sistemas defasados podem gerar perda de livros, demora na localização de exemplares e baixa eficiência no atendimento.
A digitalização e automação dos processos de empréstimo, venda e recomendação de livros permitem maior controle do acervo, melhor experiência para leitores/clientes e otimização do tempo dos funcionários.

<br>

## 📌 **Descrição sucinta do produto de software que será produzido:** 
Um sistema web e mobile para bibliotecas e livrarias que permite gerenciar empréstimos e reservas de livros, com funcionalidades como controle de estoque, recomendações personalizadas, listas de espera e notificações automáticas.

<br>

## 📌 **Clientes, usuários e demais envolvidos/impactados:** <br>
* Clientes: Bibliotecas públicas e privadas <br> 
* Usuários: Bibliotecários, estudantes <br>
* Impactados: Administração das instituições, fornecedores de livros e editoras

<br>

## 📌 **Principais critérios de qualidade para o produto:** <br>
* Usabilidade: Interface intuitiva e fácil navegação
* Desempenho: Tempo de resposta ágil para consultas e operações
* Segurança: Proteção de dados dos usuários e controle de acessos
* Escalabilidade: Suporte a múltiplas unidades e grande volume de dados

<br>

#  Modelo de caso de uso:

## 📌 **Identificação casos de uso de negócio por ator** <br>

👤 **Cliente:** <br>
> Buscar catálogo <br>
> Reservar livro <br>
> Solicitar empréstimo <br>
> Renovar empréstimo <br>
> Devolver livro <br>
> Pagar multa <br>

👤 **Bibliotecário:** 
> Cadastrar livro <br>
> Atualizar informações de livro <br> 
> Registrar empréstimo <br>
> Registrar devolução <br>
> Registrar renovacao emprestimo <br>
> Cadastrar cliente <br>
> Buscar catálogo <br>


## 📌 Descrição dos casos de uso de forma resumida:<br>

## 👤**Bibliotecário:** 

1- Cadastrar livro:
O Bibliotecário recebe um livro novo para cadastrar no Sistema de Biblioteca. Bibliotecario loga no sistema. Sistema autentifica o login. Bibliotecário acessa o menu de opções e clica no botão de catálogo de livro. Sistema retorna página de catálogo.Bibliotecário clica no botão de cadastrar um novo livro. Sistema retorna um formulário que deve ser preenchido. Bibliotecario preenche os campos indicados com as informações do livro. O Sistema verifica se há algum campo vazio, todos os campos devem estar preenchidos para prosseguir. O Bibliotecário confirma o envio das informações. Sistema realiza o registro.

2-Atualizar infolivro:
Bibliotecario loga no sistema. Sistema autentifica o login. Bibliotecário acessa o menu de opções e clica no botão de catálogo de livro. Sistema retorna página de catálogo.Bibliotecário clica no botão de atualizar informação de livro. Sistema retorna um formulário que deve ser preenchido. Bibliotecário preenche os campos indicados com as informações atualizadas do livro. Sistema verifica se as informações são válidas. O Bibliotecário confirma o envio das informações. Sistema realiza o registro.

3-Registrar empréstimo:
O Cliente chega no local de registro com o livro. Bibliotecário, logado e autenticado no sistema, acessa no menu o botão de registrar empréstimo.Sistema retorna formulário.Bibliotecário preenche as informações sobre o empréstimo. Sistema verifica os dados, calcula data de devolução prevista e retorna um recibo com as informações do empréstimo. Bibliotecário imprime uma cópia do recibo e dá para o cliente. Cliente retira o livro com o recibo de informações do empréstimo.

4- Registrar devolucao:
O Cliente chega no local de registro com o livro.O  Bibliotecário,logado e autenticado no sistema, acessa no menu o botão de registrar devolução. Sistema retorna formulário. Bibliotecário preenche a data de devolução. Sistema realiza o registro de devolução, compara a data de devolução prevista com a data de devolução realizada e exibe se houve atrasos ou não. Caso haja atraso, bibliotecario informa ao cliente.

5 - Registrar renovação do empréstimo
O Cliente vai até a biblioteca física e deseja renovar o empréstimo durante o período. O Bibliotecário,logado e autenticado no sistema, acessa no menu o botão de registrar renovação de empréstimo. Sistema retorna formulário.Biliotecário preenche formulário. O Sistema verifica disponibilidade e reservas vinculadas ao livro. Bibliotecário prossegue com a solicitação de renovação caso esteja disponível. Sistema realiza a renovação da data de devolução e gera um novo recibo com as informações do empréstimo. Bibliotecário imprime cópia do recibo e devolve livro ao cliente.

6- Cadastrar cliente:
O Bibliotecário,logado e autenticado no sistema, acessa no menu o botão de registrar novo cliente. Sistema retorna formulário. O Cliente informa seus dados cadastrais. Bibliotecário preenche as informações nos campos indicados. Sistema autentifica as informações. Cliente é cadastrado.

7-Buscar catalogo:
Bibliotecario loga no sistema. Sistema autentifica o login. Bibliotecário acessa o menu de opções e clica no botão de catálogo de livro. Sistema retorna página de catálogo. O Bibliotecário procura um livro no catálogo. Sistema retorna os itens encontrados, e informa sua disponibilidade. 


## 👤 **Cliente:** <br>

1- Buscar catalogo:
Cliente loga no sistema. Sistema autentifica o login. Cliente acessa o menu de opções e clica no botão de catálogo de livro. Sistema retorna página de catálogo. O Cliente procura um livro no catálogo. O Sistema retorna os itens encontrados, e informa sua disponibilidade. 

2- Reservar livro:
O Cliente, logado e autenticado no sistema, acessa a opção de catálogo de livro no menu. Sistema retorna página de catálogo. Cliente busca um livro. Sistema retorna indisponível. Cliente solicita reserva. Sistema recebe o pedido com as informações e realiza o registro, vinculando o Cliente na fila de espera.

3- Solicitar empréstimo:
O cliente, logado e autenticado no sistema, acessa a opção de catálogo de livro no menu. Sistema retorna página de catálogo. Cliente busca um livro. Sistema retorna disponível. Cliente solicita o empréstimo do livro. Sistema valida empréstimo, altera a disponibilidade do livro, vincula o cliente ao livro emprestado, calcula data de devolução limite e gera um comprovante de empréstimo. Cliente vai à biblioteca física retirar o livro, com o comprovante de empréstimo 

4- Renovar empréstimo:
O Cliente logado e autenticado no sistema, acessa a opção de renovar empréstimo no menu. Sistema retorna formulário. Cliente preenche formulário. Sistema valida informações e verifica reservas.Cliente prossegue com a solicitação de renovação caso esteja disponível. Sistema realiza a renovação da data de devolução e gera um novo comprovante com as informações do empréstimo.

5- Devolver livro:
O Cliente chega no local para devolver o livro, o Bibliotecário, logado e autenticado no sistema, clica na opção de registrar a devolução no menu. Sistema realiza o registro e verifica se houve atraso, o valor da multa é calculado com base na data de devolução.

6- Realizar pagamento:
Cliente devolve livro após a data limite. O biliotecário, registra a devolução. O Sistema calcula o valor com base nas datas de empréstimo e devolução e retorna uma fatura e informa as opções de pagamento. Bibliotecário informa fatura com o valor calculado e as opções de pagamento. Cliente escolhe e efetua o pagamento. Bibliotecário registra forma de pagamento. Sistema registra o pagamento. 

<br> 

## 📌 **Descrição completa do caso de uso crítico: Solicitar Empréstimo** <br>

![image](https://github.com/user-attachments/assets/a7c1be76-7865-4849-a2da-adb50251311c)

![image](https://github.com/user-attachments/assets/732b9d4c-0872-4962-9ac2-2eb7a7431e2f)

![image](https://github.com/user-attachments/assets/9af49362-9021-4636-8ee8-5cdf566c29a0)

![image](https://github.com/user-attachments/assets/676a0417-cd07-45c2-a72f-46cbbe40878d)

![image](https://github.com/user-attachments/assets/6a817ed1-0528-41b8-95ce-9e20259283b8)



<br>

<br>

## 📌 **Descrição completa do caso de uso crítico: Devolver Livro** <br>

![image](https://github.com/user-attachments/assets/f85b7c87-fe14-434e-b9b3-997e5c6768fc)

![image](https://github.com/user-attachments/assets/a20bd2ec-9151-49ae-8cf6-a7f3e5d237d3)

![image](https://github.com/user-attachments/assets/80e11a8c-31b6-4ab1-9967-ad0c8ae32f87)

![image](https://github.com/user-attachments/assets/8d6b32cd-d134-4e03-95e0-41563307cc2a)



### 📌 **Diagrama de caso de uso UML:** <br>

![Diagrama de caso de uso](https://github.com/user-attachments/assets/3add962a-4d3b-4cc8-a697-c9d1c89d7865)







