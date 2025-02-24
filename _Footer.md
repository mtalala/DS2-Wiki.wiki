# TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso



- CAROLINA SUN RAMOS NANTES DE CASTILHO - 10386494 
- JULIA DAGRELA ARAUJO -  10426655
- LUANA XIN YI WU - 10418571
- MILLIE TALALA ZOGHEIB - 10443653
- RAFAEL CARVALHO CORDEIRO -  10437533


## Cenário de Negócio / Concepção - Biblioteca

O problema ou oportunidade percebida:
	Bibliotecas enfrentam dificuldades na gestão de empréstimos, estoque e recomendação de títulos para clientes.

A razão ou justificativa para esta demanda:
O controle manual ou sistemas defasados podem gerar perda de livros, demora na localização de exemplares e baixa eficiência no atendimento.
	A digitalização e automação dos processos de empréstimo, venda e recomendação de livros permitem maior controle do acervo, melhor experiência para leitores/clientes e otimização do tempo dos funcionários.

Descrição sucinta do produto de software que será produzido:
	Um sistema web e mobile para bibliotecas e livrarias que permite gerenciar empréstimos e reservas de livros, com funcionalidades como controle de estoque, recomendações personalizadas, listas de espera e notificações automáticas.

Clientes, usuários e demais envolvidos/impactados:
Clientes: Bibliotecas públicas e privadas 
Usuários: Bibliotecários, estudantes (e leitores em geral??)
Impactados: Administração das instituições, fornecedores de livros e editoras.?

Principais critérios de qualidade para o produto:
Usabilidade: 
Desempenho:
Disponibilidade:.
Segurança: 
Escalabilidade:

## Modelo de caso de uso:

Identificação casos de uso de negócio por ator

Cliente:
Buscar catálogo
Reservar livro
Solicitar empréstimo
Renovar empréstimo
Devolver livro
Pagar multa
	Bibliotecário:
Cadastrar livro
Atualizar informações de livro
Registrar empréstimo
Registrar devolução
Cadastrar cliente
	Sistema:
Notificar atrasos
Verificar disponibilidade
Notificar disponibilidade
Calcular multa
Emitir nota fiscal
Autenticar cadastro


Descrição dos casos de uso de forma resumida:

O Cliente busca um livro no catálogo e, se disponível, solicita o empréstimo. Se o livro estiver indisponível, o cliente pode reservá-lo e o Sistema notificará quando estiver disponível. Durante o período de empréstimo, o cliente pode renovar caso não haja reservas. Antes do prazo final, o Cliente deve devolver o livro. Se houver atraso, o Sistema irá notificar o Cliente e o Bibliotecário. Após a devolução do livro, o Sistema calcula a multa, e o Cliente pode realizar o pagamento, concluindo a transação.
O Bibliotecário cadastra e atualiza informações dos livros, garantindo a organização do acervo. O Sistema autentifica esses cadastros. O bibliotecário registra empréstimos e devoluções, verificando se houve atraso. Além disso, pode cadastrar clientes, o qual será autenticado pelo Sistema, permitindo que utilizem os serviços da biblioteca.

Descrição completa do caso de uso crítico:

![image](https://github.com/user-attachments/assets/2787d551-9235-42f8-ad75-c414bb79072d)

![image](https://github.com/user-attachments/assets/6c0a8c93-7497-4272-baa9-ba789a87e3af)

![image](https://github.com/user-attachments/assets/178a1f2a-41f3-471b-aa9d-c2cd258d8128)

Diagrama de caso de uso UML:
