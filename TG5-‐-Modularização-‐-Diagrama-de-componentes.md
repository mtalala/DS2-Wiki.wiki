<br>

## 👥 Integrantes do Grupo <br>
* CAROLINA SUN RAMOS NANTES DE CASTILHO - 10386494 <br>
* JULIA DAGRELA ARAUJO -  10426655 <br>
* LUANA XIN YI WU - 10418571 <br>
* MILLIE TALALA ZOGHEIB - 10443653 <br>
* RAFAEL CARVALHO CORDEIRO -  10437533 <br>

<br>

## Diagrama de componentes:
![image](https://github.com/user-attachments/assets/63a557a8-9ee2-466a-9822-4096101100c7)

Gerenciador Estoque fornece interface para o Gerenciador Empréstimo 

SGBD fornece interface para o Gerenciador Estoque e  Gerenciar Conta, fazendo com que o Banco de dados possa consumir eles, além de que o Gerenciador de Banco de dados depende deles para funcionar, já que essas funcionalidades não são dele, precisando então desses outros componentes, para exibi-las 

Pagamento sendo um componente  fornece interface para Gerenciamento Empréstimo

Então através do Gerenciamento de Empréstimo o usuário poderá Gerenciar o Estoque,
O usuário também poderá Gerenciar contas. Onde tudo ficará armazenado no Banco de dados.