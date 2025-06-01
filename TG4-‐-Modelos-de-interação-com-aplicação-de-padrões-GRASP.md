
<br>

## 👥 Integrantes do Grupo <br>
* CAROLINA SUN RAMOS NANTES DE CASTILHO - 10386494 <br>
* JULIA DAGRELA ARAUJO -  10426655 <br>
* LUANA XIN YI WU - 10418571 <br>
* MILLIE TALALA ZOGHEIB - 10443653 <br>
* RAFAEL CARVALHO CORDEIRO -  10437533 <br>

<br>


![TG4sequencia](https://github.com/user-attachments/assets/8299cd41-2051-4975-9ef3-287612c0304b)

# Análise de Padrões GRASP Aplicados no Diagrama

## 1. Controller
**Função**: Intermediário que recebe entradas e orquestra ações
- `CrtllEmprestimo` atua como mediador entre as Views e os Models
- Conhece View e Model, mas não faz trabalho deles
- Recebe eventos da `CatalogoView` e `ViewEmprestimo`
- Coordena o fluxo de empréstimos sem executar lógica de negócio
- Mantém fluxo de trabalho, sequência lógica de operações
- Gerencia `getDisponibilidade()` e `abrirEmprestimo()`


## 2. Baixo Acoplamento (Low Coupling)
- Views só conhecem o Controller
- Models não conhecem Views
- Comunicação via interfaces bem definidas

## 3. Especialista da Informação 
- `Acervo` é especialista em livros (busca, disponibilidade)
- `Emprestimo` é especialista em regras de empréstimo (cálculo de datas)
- Cada Model conhece e gerencia seus próprios dados

## 4. Alta Coesão

- `CatalogoView` só lida com exibição do catálogo
- `View/Emprestimo` só gerencia formulários de empréstimo
- `Acervo` só manipula dados do acervo
- `Emprestimo` só gerencia regras de empréstimo

## 5. Criador 
- `CrtllEmprestimo` cria instâncias de Emprestimo (passo 12)
- Motivo: Controller tem toda informação necessária para criação

## 6. Fabricação
- `CrtllEmprestimo` é uma abstração que não existe no domínio, criado para manter baixo acoplamento e alta coesão



###  Exemplo do Fluxo de Empréstimo

1

   - Usuário interage com a View
   - View apenas registra a interação (não processa)

2.

   - Controller detecta a ação e:
     - Valida requisitos
     - Seleciona qual Model acionar

3.

   - Model executa:
     - Regras de negócio (`getDisponibilidade()`)
     - Cálculos (`calcularDataDevolucao()`)
     - Atualiza estado (`setDisponibilidade`)

4. 

   - Model notifica View dos novos dados
   - View atualiza a interface (`apresenta Comprovante`)



