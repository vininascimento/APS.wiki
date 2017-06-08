### DESCRIÇÃO
Realizar a transferência do aluno 

### ATORES
1. Secretária

### FLUXO PRINCIPAL
1. Usuário acessa o link "Transferir aluno";
2. Sistema mostra os alunos;
3. Usuário pesquisa nome dos alunos;
4. Usuário seleciona o aluno que deseja transferir;
5. Sistema mostra as turmas disponível;
6. Sistema mostra as turmas que ele esta apto a entrar;
7. Usuário clica em "Transferir aluno";
8. Sistema valida regra RN1 - Validar número máximo de alunos por turma;
9. Sistema valida regra RN2 - Não permitir a transferência do aluno com pendência na biblioteca;
10. Sistema valida regra RN3 - Não permitir a transferência do aluno com pendência financeira;
11. Sistema atualiza listagem de alunos;
12. Usuário seleciona opção "Finalizar";

### FLUXO ALTERNATIVOS
#### Alternativa ao passo 8
1. Usuário seleciona alunos demais;
2. Sistema mostra a mensagem "Turma cheia";
3. Sistema não efetua a enturmação"

### ESTRUTURA DE DADOS
#### TRANSFERÊNCIA
1. NOME DO ALUNO;
2. TURMA;
3. DATA/HORA;
4. USUÁRIO.

### REGRAS DE NEGÓCIO
1. RN1 - Validar quantidade de alunos na turma;
2. RN2 - Não enturmar alunos com pendência biblioteca;
3. RN3 - Não enturmar alunos com pendência financeira.