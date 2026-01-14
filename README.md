# Salesforce Aplicativo de Suporte tecnico

## Descrição
Sistema de gestão de chamados desenvolvido em **Salesforce Lightning**, com foco em **controle de chamados críticos, automação via Flow e relatórios visuais**.

---

## Objetivo
- Acompanhar chamados técnicos por **cliente** e **prioridade**.  
- Automatizar alertas para chamados críticos via **Flow**.  

---

## Funcionalidades do Sistema

### 1. Objetos Customizados
- **Cliente__c**: gerencia informações de clientes (Nome, Email, Telefone, Tipo de Cliente).  
- **Chamado__c**: gerencia chamados (Status, Prioridade, Descrição, Responsável, Data de Abertura e Fechamento).  

### 2. Layouts de Página
- Informações do cliente  
- Detalhes do chamado  

### 3. Quick Actions
- Botão **Fechar Chamado**:  
  - Atualiza **Status = Resolvido**  
  - Preenche **Data_Fechamento__c = TODAY()**  

### 4. Automação (Flow)
- **Flow – Alerta de Chamado Crítico:**  
  - Dispara quando **Chamado é criado com Prioridade = Crítica**  
  - Envia **Email de alerta** para o gerente com a data de abertura do chamado  


---

## Relatório
- **Gráfico de barras deitado** mostrando a **quantidade de chamados em cada prioridade** (Baixa, Média, Alta, Crítica).  


## Screenshots

### Home Page
![Home](images/home.png)

### Dados do Cliente
![Dados do Cliente](images/dados-cliente.png)

### Dados do Chamado
![Dados do Chamado](images/dados-chamado.png)

### Chamadas
![Chamadas](images/chamadas.png)

### Clientes
![Clientes](images/clientes.png)

### Relatório de Prioridade
![Relatório de Prioridade](images/report-.png)

---

## Como usar
1. Criar clientes no objeto **Cliente__c**  
2. Criar chamados no objeto **Chamado__c**  
3. Para chamados com **Prioridade Crítica**:  
   - O Flow envia **email de alerta** para o gerente  
4. Consultar o **gráfico de barras** para ver a quantidade de chamados por prioridade

---

## Resultado
- Demonstra domínio de **Salesforce Lightning**, **Flow** e **objetos customizados**.  
- Projeto completo para portfólio de **Analista/Admin Júnior Salesforce**.  
- Tempo de execução aproximado: **1 hora**
