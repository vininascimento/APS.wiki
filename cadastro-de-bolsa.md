### NOME
Cadastro de bolsa de estudo para alunos

### DESCRIÇÃO
Realizar o cadastro das bolsa de estudos para os devidos alunos

### ATORES
1. Financeiro

### PRÉ-CONDIÇÕES
1. Ter realizado CDU [Cadastrar Alunos](Cadastrar-Alunos)
2. Ter realizado CDU [Enturmar Aluno](Enturmar-Aluno)

### FLUXO PRINCIPAL
1. Usuário pesquisa pelo aluno no sistema
2. Usuário abre a ficha de matrícula do aluno
3. Usuário clica em "Cadastrar Bolsa de Estudo para o Aluno"
4. Usuário preenche as informações necessárias
5. Usuário clica em "Salvar"
6. Sistema válida (RN1)
7. Sistema exibe a mensagem "Bolsa de Estudo Cadastrada com Sucesso! Aguarde aprovação da coordenação."

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 6 - {Validação da RN1}**
1. Usuário não preenche a origem da bolsa
2. Sistema exibe mensagem "Origem da bolsa é obrigatório"
3. Sistema não efetua o cadastro da bolsa

### ESTRUTURA DE DADOS
**Dados da Bolsa de Estudo**
1. Qual a origem da bolsa?
2. % de desconto na mensalidade

### REGRA DE NEGÓCIO
1. RN1 - A origem da bolsa de estudo é obrigatória
2. RN2 - O cadastro da bolsa deve se aprovado pela coordenação