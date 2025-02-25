# TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso

<br>

  CAROLINA SUN RAMOS NANTES DE CASTILHO - 10386494 <br>
JULIA DAGRELA ARAUJO -  10426655 <br>
LUANA XIN YI WU - 10418571 <br>
MILLIE TALALA ZOGHEIB - 10443653 <br>
RAFAEL CARVALHO CORDEIRO -  10437533 <br>

<br>

## Cenário de Negócio / Concepção - Biblioteca


- **O problema ou oportunidade percebida:** <br>
Bibliotecas enfrentam dificuldades na gestão de empréstimos, estoque e recomendação de títulos para clientes.

- **A razão ou justificativa para esta demanda:** <br>
O controle manual ou sistemas defasados podem gerar perda de livros, demora na localização de exemplares e baixa eficiência no atendimento.
A digitalização e automação dos processos de empréstimo, venda e recomendação de livros permitem maior controle do acervo, melhor experiência para leitores/clientes e otimização do tempo dos funcionários.

- **Descrição sucinta do produto de software que será produzido:** <br>
Um sistema web e mobile para bibliotecas e livrarias que permite gerenciar empréstimos e reservas de livros, com funcionalidades como controle de estoque, recomendações personalizadas, listas de espera e notificações automáticas.

- **Clientes, usuários e demais envolvidos/impactados:** <br>
Clientes: Bibliotecas públicas e privadas <br> 
Usuários: Bibliotecários, estudantes (e leitores em geral??) <br>
Impactados: Administração das instituições, fornecedores de livros e editoras.?

- **Principais critérios de qualidade para o produto:** <br>
Usabilidade: 
Desempenho:
Disponibilidade:.
Segurança: 
Escalabilidade:

<br>

## Modelo de caso de uso:

- **Identificação casos de uso de negócio por ator** <br>

**Cliente:** <br>
> Buscar catálogo <br>
> Reservar livro <br>
> Solicitar empréstimo <br>
> Renovar empréstimo <br>
> Devolver livro <br>
> Pagar multa <br>

**Bibliotecário:** 
> Cadastrar livro <br>
> Atualizar informações de livro <br> 
> Registrar empréstimo <br>
> Registrar devolução <br>
> Cadastrar cliente <br>

**Sistema:** 
> Notificar atrasos <br>
> Verificar disponibilidade <br>
> Notificar disponibilidade <br>
> Calcular multa <br>
> Emitir nota fiscal <br>
> Autenticar cadastro <br>


- **Descrição dos casos de uso de forma resumida:** <br>
     O Cliente busca um livro no catálogo e, se disponível, solicita o empréstimo. Se o livro estiver indisponível, o cliente pode reservá-lo e o Sistema notificará quando estiver disponível. Durante o período de empréstimo, o cliente pode renovar caso não haja reservas. Antes do prazo final, o Cliente deve devolver o livro. Se houver atraso, o Sistema irá notificar o Cliente e o Bibliotecário. Após a devolução do livro, o Sistema calcula a multa, e o Cliente pode realizar o pagamento, concluindo a transação. <br> O Bibliotecário cadastra e atualiza informações dos livros, garantindo a organização do acervo. O Sistema autentifica esses cadastros. O bibliotecário registra empréstimos e devoluções, verificando se houve atraso. Além disso, pode cadastrar clientes, o qual será autenticado pelo Sistema, permitindo que utilizem os serviços da biblioteca.

- **Descrição completa do caso de uso crítico:** <br>

![image](https://github.com/user-attachments/assets/2787d551-9235-42f8-ad75-c414bb79072d)

![image](https://github.com/user-attachments/assets/6c0a8c93-7497-4272-baa9-ba789a87e3af)

![image](https://github.com/user-attachments/assets/178a1f2a-41f3-471b-aa9d-c2cd258d8128)

- **Diagrama de caso de uso UML:** <br>



![Diagrama de caso de uso](https://github.com/user-attachments/assets/e4b40eeb-4ed4-4087-823f-68af7c802350)

[Diagrama de caso de uso.pdf](https://github.com/user-attachments/files/18952059/Diagrama.de.caso.de.uso.pdf)


