### DESCRIÇÃO
Efetuar cadastro de Alunos no sistema

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Ter executado CDU [Cadastrar Cursos](Cadastro-Curso)
2. Ter executado CDU [Cadastrar Disciplina](Cadastro-Disciplina)
3. Ter executado CDU [Cadastrar Responsável](Cadastro-Responsável)

### FLUXO PRINCIPAL
1. Usuário acessa o link "Cadastro de turmas"
2. Sistema mostra consulta de turmas já cadastradas (Nome, Curso, Ano, Disciplina)
3. Usuário clica no botão "Cadastrar"
4. Sistema abre a tela de cadastro (conforme protótipo anexo)
5. Usuário preenche as informações
6. Usuário clica no botão "Salvar"
7. Sistema validar as regras de negócio (RN1, RN2)
8. Sistema exibe mensagem "Informação salva com sucesso"

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 7**
1. Usuário não preenche nome da turma
2. Sistema valida RN1
3. Sistema exibe mensagem "Nome da turma deve ter 5 caracteres"

**Alternativa ao passo 3**
1. Marcar que o aluno não será responsável por si
2. Deve validar RDN 1

**Alternativa ao passo 3**
1. Selecionar turma com capacidade máxima
2. Deve validar RDN 2

**Alternativa ao passo 3**
1. Marcar que o aluno será responsável por si
2. Os campos comuns entre Responsável e aluno devem ser preenchidos automaticamente

**Alternativa ao passo 6**
1. Usuário preenche nome do aluno que ja é existente
2. Sistema valida RN1

### ESTRUTURA DE DADOS
**ALUNO**
1. NOME
2. CPF 
3. Endereço **(requerido)**
4. Cidade **(requerido)**
5. Estado **(requerido)**
6. Email **(requerido)**
7. Informações adicionais
8. ANO
9. SALA
10. DISCIPLINA
11. CURSO
12. RESPONSÁVEL


### REGRAS DE NEGÓCIO
1. RDN 1 - O aluno pode ser seu próprio responsável, caso sua idade seja superior a 18 anos
2. RDN 2 - O aluno nunca poderá ser inserido em uma turma com a capacidade máxima atingida