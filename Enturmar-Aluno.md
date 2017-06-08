### NOME
Enturmação do Aluno

### DESCRIÇÃO
Efetua enturmação de alunos em turmas disponíveis

### ATORES
1. Funcionário da Secretaria
2. Coordenador

### PRÉ-CONDIÇÕES
1. Ter realizado CDU [Cadastrar Alunos](Cadastrar-Alunos)
2. Ter realizado CDU [Cadastrar Turmas](Cadastrar-Turma)

### FLUXO PRINCIPAL
1. Usuário acessa a tela de enturmação
2. Sistema exibe a listagem de turmas do ano letivo atual (CÓDIGO, ENTURMADOS/LIMITE)
3. Usuário seleciona turma
4. Sistema exibe alunos já enturmados na turma selecionada
5. Usuário seleciona pesquisa de alunos
6. Sistema mostra os alunos aptos  a fazer parte da turma
7. Usuário seleciona aluno(s) a serem enturmados
8. Usuário clica em "Enturmar"
9. Sistema valida regras de negócio (RN1, RN2, RN3) 
10. Sistema atualiza listagem de alunos na turma
11. Usuário seleciona opção "Finalizar"
12. Sistema atualiza listagem de turmas com contadores

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 9 - {Validação da RN1}**
1. Usuário seleciona mais alunos do que o permitido no cadastro da turma
2. Sistema exibe mensagem "Turma no limite da capacidade"
3. Sistema não efetua enturmação

**Alternativa ao passo 3 - {Passo 3}**
1. {Passo 1}
2. {Passo 2}
3. {Passo 3}

### ESTRUTURA DE DADOS
**ENTURMAÇÃO**
1. [Aluno](Cadastrar-Alunos)
2. [Turma](Cadastrar-Turmas)
3. Data/Hora
4. Usuário

### REGRA DE NEGÓCIO
1. RN1 - Validar número máximo de alunos por turma
2. RN2 - Não permitir enturmação de aluno com pendência na biblioteca
3. RN2 - Não permitir enturmação de aluno com pendência financeira

