# TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso

<br>

### 👥 Integrantes do Grupo <br>
* CAROLINA SUN RAMOS NANTES DE CASTILHO - 10386494 <br>
* JULIA DAGRELA ARAUJO -  10426655 <br>
* LUANA XIN YI WU - 10418571 <br>
* MILLIE TALALA ZOGHEIB - 10443653 <br>
* RAFAEL CARVALHO CORDEIRO -  10437533 <br>

<br>

## Cenário de Negócio / Concepção - Biblioteca


### 📌 **O problema ou oportunidade percebida:** <br>
Bibliotecas enfrentam dificuldades na gestão de empréstimos, estoque e recomendação de títulos para clientes.

### 📌 **A razão ou justificativa para esta demanda:** <br>
O controle manual ou sistemas defasados podem gerar perda de livros, demora na localização de exemplares e baixa eficiência no atendimento.
A digitalização e automação dos processos de empréstimo, venda e recomendação de livros permitem maior controle do acervo, melhor experiência para leitores/clientes e otimização do tempo dos funcionários.

### 📌 **Descrição sucinta do produto de software que será produzido:** <br>
Um sistema web e mobile para bibliotecas e livrarias que permite gerenciar empréstimos e reservas de livros, com funcionalidades como controle de estoque, recomendações personalizadas, listas de espera e notificações automáticas.

### 📌 **Clientes, usuários e demais envolvidos/impactados:** <br>
* Clientes: Bibliotecas públicas e privadas <br> 
* Usuários: Bibliotecários, estudantes (e leitores em geral??) <br>
* Impactados: Administração das instituições, fornecedores de livros e editoras.?

### 📌 **Principais critérios de qualidade para o produto:** <br>
* Usabilidade: Interface intuitiva e fácil navegação
* Desempenho: Tempo de resposta ágil para consultas e operações
* Segurança: Proteção de dados dos usuários e controle de acessos
* Escalabilidade: Suporte a múltiplas unidades e grande volume de dados

<br>

##  Modelo de caso de uso:

### 📌 **Identificação casos de uso de negócio por ator** <br>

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
> Cadastrar cliente <br>

### 📌 Descrição dos casos de uso de forma resumida:<br>

    
O Bibliotecário cadastra e atualiza informações dos livros. Esses registros são autenticados pelo Sistema. Bibliotecário também registra empréstimos e devoluções no Sistema, verificando eventuais atrasos. Além disso, pode cadastrar novos clientes, que são autenticados pelo Sistema antes de utilizarem os serviços da biblioteca.
<br> 
O Cliente busca um livro no catálogo. O Sistema verifica sua disponibilidade. Se disponível, o Cliente solicita o empréstimo. Caso o livro esteja indisponível, o Cliente reserva o livro. O Sistema notifica o Cliente assim que estiver disponível. Durante o período de empréstimo, o Cliente pode renovar o prazo, desde que não haja reservas. Antes do vencimento, o Cliente deve devolver o livro. Se houver atraso, o Sistema notifica tanto o Cliente quanto o Bibliotecário. Após a devolução, o Sistema calcula a multa, caso houver, e o Cliente pode efetuar o pagamento. O Sistema emite a nota fiscal da multa, encerrando a transação.

### 📌 **Descrição completa do caso de uso crítico:** <br>

![image](https://github.com/user-attachments/assets/2787d551-9235-42f8-ad75-c414bb79072d)

![image](https://github.com/user-attachments/assets/6c0a8c93-7497-4272-baa9-ba789a87e3af)

![image](https://github.com/user-attachments/assets/178a1f2a-41f3-471b-aa9d-c2cd258d8128)

### 📌 **Diagrama de caso de uso UML:** <br>

![Diagrama de caso de uso (1)](https://github.com/user-attachments/assets/75891957-1f91-45d4-8394-d1d5ce85b8db)


[Diagrama de caso de uso (1).pdf](https://github.com/user-attachments/files/18999321/Diagrama.de.caso.de.uso.1.pdf)






