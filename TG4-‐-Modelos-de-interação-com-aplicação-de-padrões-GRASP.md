
<br>

## 👥 Integrantes do Grupo <br>
* CAROLINA SUN RAMOS NANTES DE CASTILHO - 10386494 <br>
* JULIA DAGRELA ARAUJO -  10426655 <br>
* LUANA XIN YI WU - 10418571 <br>
* MILLIE TALALA ZOGHEIB - 10443653 <br>
* RAFAEL CARVALHO CORDEIRO -  10437533 <br>

<br>

# Análise de Padrões Aplicados no Diagrama

## 1. Padrão MVC (Model-View-Controller) 

**Como foi aplicado**:
- **View**: Interface inicial que apresenta opções ao usuário
- **Controller (solicita empréstimo)**: Recebe a ação do usuário e coordena o fluxo
- **Model (modelEmprestimo)**: Gerencia a lógica de negócio e dados do empréstimo

**Motivo da utilização**:
- Separar claramente a apresentação (View) da lógica de negócio (Model)
- Permitir que o Controller gerencie as operações sem acoplamento rígido
- Facilitar a manutenção e evolução independente dos componentes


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

