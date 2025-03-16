## Editing TG1 ‐ Cenário de negócio, concepção do sistema e modelo de caso de uso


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
* Usuários: Bibliotecários, estudantes (e leitores em geral??) <br>
* Impactados: Administração das instituições, fornecedores de livros e editoras.?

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
O Bibliotecário recebe um livro novo para cadastrar no Sistema de Biblioteca, preenche os
campos indicados com as informações do livro. O Sistema verifica se há algum campo vazio,
todos os campos devem estar preenchidos para prosseguir. O Bibliotecário confirma o envio das
informações e o Sistema realiza o registro.

2-Atualizar infolivro:
O Bibliotecário busca o livro que deseja modificar, seleciona, realiza as alterações nas
informações do livro nos campos indicados, o Sistema verifica se as informações são válidas e
realiza o registro.

3-Registrar emprésGmo:
O Cliente chega no local de registro com o livro, o Bibliotecário preenche as informações sobre o
emprésGmo, o Sistema verifica os dados, e realiza o registro.

4- Registrar devolucao:
O Cliente chega no local de registro com o livro, o Bibliotecário preenche a data de devolução,
envia as informações, o Sistema realiza o registro e verifica eventuais atrasos, e exibe. 

5 - Registrar renovação do empréstimo
O Cliente vai até a biblioteca física e deseja renovar o empréstimo durante o período. O Bibliotecário recebe a solicitação e inicia um novo pedido de renovação, o Sistema verifica se há reservas vinculadas ao livro, o Bibliotecário prossegue com a solicitação caso esteja disponível, o Sistema realiza a renovação da data de devolução.

6- Cadastrar cliente:
O Cliente chega no local de registro, informa seus dados cadastrais, o Bibliotecário preenche as
informações nos campos indicados, o Sistema verifica, o Cliente é cadastrado.

7-Buscar catalogo:
O Bibliotecário procura um livro no catálogo, o Sistema retorna os itens encontrados, e informa sua
disponibilidade. 


## 👤 **Cliente:** <br>

1- Buscar catalogo:
O Cliente procura um livro no catálogo, o Sistema retorna os itens encontrados, e informa sua
disponibilidade. 

2- Reservar livro:
O Cliente busca um livro que está indisponível, solicita a reserva do livro, o Sistema recebe o
pedido com as informações e realiza o registro, vinculando o Cliente na fila.

3- Solicitar empréstimo:
O Cliente busca um livro que está disponível, solicita o empréstimo do livro, o Bibliotecário
preenche inicia um novo pedido de empréstimo e preenche as informações, o Sistema recebe o
pedido com as informações e realiza o registro, vinculando o Cliente ao livro emprestado.

4- Renovar empréstimo:
O Cliente deseja renovar o empréstimo durante o período, solicita a renovação, o Cliente
inicia um novo pedido de renovação na plataforma, o Sistema verifica se há reservas vinculadas ao livro, caso esteja disponível, o Sistema realiza a renovação da data de devolução.

5- Devolver livro:
O Cliente chega no local para devolver o livro, o Bibliotecário registra a devolução, o Sistema
realiza o registro e verifica se houve atraso, o valor é calculado com base na data de devolução.

6- Realizar pagamento:
O Sistema calcula o valor com base nas datas de emprésGmo e devolução, o Bibliotecário emite
a fatura com o valor calculado, o Sistema disponibiliza as opções de pagamento, o Bibliotecário
pergunta ao Cliente e seleciona no Sistema o método escolhido, o Cliente efetua o pagamento,
o Sistema registra o pagamento. 

<br> 

## 📌 **Descrição completa do caso de uso crítico: Solicitar Empréstimo** <br>

![image](https://github.com/user-attachments/assets/87579c51-1031-431e-8345-daff9280111f)
<br>
![image](https://github.com/user-attachments/assets/548a68f0-34df-41f1-82c8-6874c8046491)
<br>
![image](https://github.com/user-attachments/assets/bb27310e-5208-4d32-afd1-e4f2114c596b)
<br>
![image](https://github.com/user-attachments/assets/b0e9264d-6056-4812-bf28-4ae64790c96a)
<br>
![image](https://github.com/user-attachments/assets/75d46a04-942e-438e-95c5-2d7ac0e7e612)

<br>

[TG1_caso_de_uso_critico_1.pdf](https://github.com/user-attachments/files/19274704/TG1_caso_de_uso_critico_1.pdf)

<br>

## 📌 **Descrição completa do caso de uso crítico: Devolver Livro** <br>

![image](https://github.com/user-attachments/assets/9ee99402-4d27-460e-b0ff-48e7ba8b23c5)
<br>
![image](https://github.com/user-attachments/assets/cfec1495-ae53-45d6-a94f-61acd94b4d62)
<br>
![image](https://github.com/user-attachments/assets/373ade41-ae08-439a-9733-6bd94755a891)
<br>
![image](https://github.com/user-attachments/assets/938c6b53-fd97-4a7e-b0d0-f147accd55a2)

[TG1_caso_de_uso_critico.pdf](https://github.com/user-attachments/files/19274695/TG1_caso_de_uso_critico.pdf)


### 📌 **Diagrama de caso de uso UML:** <br>

![Diagrama de caso de uso](https://github.com/user-attachments/assets/3add962a-4d3b-4cc8-a697-c9d1c89d7865)







