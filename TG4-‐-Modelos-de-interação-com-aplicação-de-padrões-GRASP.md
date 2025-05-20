
<br>

## 👥 Integrantes do Grupo <br>
* CAROLINA SUN RAMOS NANTES DE CASTILHO - 10386494 <br>
* JULIA DAGRELA ARAUJO -  10426655 <br>
* LUANA XIN YI WU - 10418571 <br>
* MILLIE TALALA ZOGHEIB - 10443653 <br>
* RAFAEL CARVALHO CORDEIRO -  10437533 <br>

<br>

![image](https://github.com/user-attachments/assets/ceed88bb-bdaa-4781-aca9-d649de2a193f)

# Análise de Padrões Aplicados no Diagrama

## 1. Padrão MVC (Model-View-Controller) 

**Como foi aplicado**:
- **Views**: Interface inicial que apresenta opções ao usuário
- **Controllers**: Recebe a ação do usuário e coordena o fluxo
- **Models**: Gerencia a lógica de negócio e dados do empréstimo

**Motivo da utilização**:
- Separar claramente a apresentação (View) da lógica de negócio (Model)
- Permitir que o Controller gerencie as operações sem acoplamento rígido
- Facilitar a manutenção e evolução independente dos componentes

## 2. Explicando como usamos o padrão MVC:

### View 
**Função**: Interface visual que interage com o usuário
- tela inicial
- mostra resultados
- exibe o comprovante final

**Características**:
- apenas exibe dados e captura interações
- só recebe dados para exibição, não conhece o Model
- atualizada por callbacks, quando o Model muda de estado

### Controller
**Função**: Intermediário que recebe entradas e orquestra ações
- `solicita empréstimo` (ação inicial)
- gerencia `getDisponibilidade()` e `abrirEmprestimo()`

**Características**:
- não retorna dados, só dispara comandos
- conhece View e Model, mas não faz trabalho deles
- mantém fluxo de trabalho, sequência lógica de operações

### Model 
**Função**: Contém a lógica central e dados do sistema
- `modelEmprestimo` 
- `calcularDataDevolucao` 
- `setDisponibilidade` (gestão de estado)

**Características**:
- contém toda lógica de negócio
- notifica mudanças, avisa a View quando atualizado


###  Exemplo do Fluxo de Empréstimo

1
   - Usuário interage com a View
   - View apenas registra a interação (não processa)

2.
   - Controller detecta a ação e:
     - Valida requisitos
     - Seleciona qual Model acionar
     - Dispara `modelEmpresário()` com parâmetros

3.
   - Model executa:
     - Regras de negócio (`getDisponibilidade()`)
     - Cálculos (`calcularDataDevolucao()`)
     - Atualiza estado (`setDisponibilidade`)

4. 
   - Model notifica View dos novos dados
   - View atualiza a interface (`apresenta Comprovante`)



## Benefícios desta Arquitetura:

1. **Baixo Acoplamento**:
   - Componentes podem ser modificados isoladamente
   - Novos tipos de empréstimo podem ser adicionados sem impactar outras partes

2. **Alta Coesão**:
   - Cada classe tem responsabilidade única e bem definida
   - Lógica relacionada fica agrupada no mesmo componente

3. **Extensibilidade**:
   - Novos estados de disponibilidade podem ser adicionados
   - Novas estratégias de cálculo de datas são fáceis de implementar

4. **Manutenibilidade**:
   - Mudanças na interface não afetam a lógica de negócio
   - Regras complexas ficam encapsuladas nos objetos apropriados

