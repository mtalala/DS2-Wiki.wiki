<br>

## 👥 Integrantes do Grupo <br>
* CAROLINA SUN RAMOS NANTES DE CASTILHO - 10386494 <br>
* JULIA DAGRELA ARAUJO -  10426655 <br>
* LUANA XIN YI WU - 10418571 <br>
* MILLIE TALALA ZOGHEIB - 10443653 <br>
* RAFAEL CARVALHO CORDEIRO -  10437533 <br>

<br>

## Diagrama de Componentes: 

![Diagrama componentes](https://github.com/user-attachments/assets/151ec01c-817a-4185-b6ae-29210cb0a86e)

* SGBD
Funciona como um componente de suporte que fornece serviços de armazenamento de dados para outros componentes. Responsável por fornecer interface para o GerenciadorAcervo e Autenticador, fazendo com que o Banco de dados possa consumir eles, além de que o Gerenciador de Banco de dados depende deles para funcionar, já que essas funcionalidades não são deste componente, precisando então desses outros componentes, para exibi-las. 

* Autenticador
  Representa a resposabilidade de verificar a identidade do usuário que está solicitando as ações, além de iniciar sessões.

* GerenciadorAcervo
  Responsável por confirmar se o livro está disponível e quais os livros presentes na biblioteca. Pode interagir com o gerenciador de emprestimo através de interfaces, pois quando um empréstimo é criado, o GerenciadorEmprestimo solicita ao GerenciadorAcervo as informações do livro e atualiza a disponibilidade.

* GerenciadorEmprestimo 
 Depende do GerenciadorAcervo, pois livros compõe empréstimos. Responsável por gerenciar todo o ciclo dos empréstimos, desde sua criação e registro até sua conclusão. Então através do GerenciadorEmpréstimo o usuário poderá Gerenciar o Acervo. Onde tudo ficará armazenado no Banco de dados.
  
  
* Pagamento
 Depende do GerenciadorEmprestimo para processar pagamentos e faturas em relação aos empréstimos. Pagamento sendo um componente  fornece interface para GerenciadorEmpréstimo
