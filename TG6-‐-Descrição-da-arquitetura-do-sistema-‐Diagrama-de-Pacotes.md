![image](https://github.com/user-attachments/assets/b6d4b8bf-0803-42b1-a7f2-e313b9134fc6)


Esse diagrama representa a arquitetura em camadas de um sistema de biblioteca, segundo uma estrutura em quatro camadas Apresentação, Aplicação, Negócio e Persistência. Ele mostra a dependência entre as classes e a separação de responsabilidades.

<h3><strong>Camadas da Arquitetura e Suas Funções</strong></h3>
<h4>1. <strong>Apresentação</strong></h4>
<ul>
<li>
<p>Interface com o usuário.</p>
</li>
<li>
<p>Classes:</p>
<ul>
<li>
<p>UIGerenciadorEmprestimo</p>
</li>
<li>
<p>UIGerenciadorAcervo</p>
</li>
</ul>
</li>
<li>
<p>Essas classes dependem de controladores da camada de Aplicação.<br> Responsável por interações com o usuário.</p>
</li>
</ul>
<h4>2. <strong>Aplicação</strong></h4>
<ul>
<li>
<p>Contém a lógica de coordenação do sistema.</p>
</li>
<li>
<p>Classes:</p>
<ul>
<li>
<p>ControladorEmprestimo</p>
</li>
<li>
<p>ControladorBiblioteca</p>
</li>
</ul>
</li>
<li>
<p>Essas classes orquestram a lógica de negócio, interagindo com as classes da camada de Negócio e, eventualmente, com a de Persistência.<br>Responsável por coordenar as ações do sistema conforme as requisições da camada de apresentação.</p>
</li>
</ul>

<h4>3. <strong>Negócio </strong></h4>
<ul>
<li>
<p>Contém as entidades do domínio e a regra de negócio.</p>
</li>
<li>
<p>Classes:</p>
<ul>
<li>
<p>Emprestimo</p>
</li>
<li>
<p>Cliente</p>
</li>
<li>
<p>Livro</p>
</li>
</ul>
</li>
<li>
<p>Responsável por encapsular a lógica e as regras do sistema</p>
</li>
</ul>

<h4>4. <strong>Persistência</strong></h4>
<ul>
<li>
<p>Camada responsável por acesso a dados (banco de dados, arquivos, etc.).</p>
</li>
<li>
<p>Classes:</p>
<ul>
<li>
<p>DAOEmprestimo</p>
</li>
<li>
<p>DAOCliente</p>
</li>
<li>
<p>DAOAcervo</p>
</li>
</ul>
</li>
<li>
<p>São objetos DAO (Data Access Object) que fazem a leitura e gravação de dados.Responsável por armazenar e recuperar os dados das entidades.</p>
</li>
</ul>
<hr>
<h3> Fluxo de Dependências</h3>
<p>As setas tracejadas indicam as dependências entre classes:</p>
<ul>
<li>
<p>A UI (Apresentação)depende da Aplicação </p>
</li>
<li>
<p>A <strong>Aplicação</strong> depende da <strong>Negócio</strong> </p>
</li>
<li>
<p>A Negócio depende da Persistência </p>
</li>
</ul>

<hr>
<h3>✅ <strong>Vantagens desse modelo</strong></h3>
<ul>
<li>
<p>Separação de responsabilidades: Cada camada tem um papel claro.</p>
</li>
<li>
<p> Facilidade de manutenção: Mudanças em uma camada (como trocar o banco de dados) impactam minimamente as demais. </p>
</li>
<li>
<p>Reutilização de código: A lógica de negócio pode ser reutilizada por diferentes interfaces.</p>
</li>
<li>
<p>Testabilidade: A lógica pode ser testada isoladamente da interface ou da persistência.</p>
</li>
</ul>

</body>
</html>