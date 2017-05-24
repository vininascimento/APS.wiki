### DESCRIÇÃO
Efetuar cadastro de Responsáveis no sistema

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Ter executado CDU [Cadastrar Cursos](Cadastrar-Curso)
2. Ter executado CDU [Cadastrar Disciplina](Cadastrar-Disciplina)
2. Ter executado CDU [Cadastrar Aluno](Cadastro-alunos)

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

**Alternativa ao passo 3 - {Passo 3}**
1. {Passo 1}
2. {Passo 2}
3. {Passo 3}

### ESTRUTURA DE DADOS
**TURMA**
1. NOME
2. ANO
3. SALA
4. DISCIPLINA
5. [CURSO](Cadastrar-Curso)

### REGRAS DE NEGÓCIO
1. RN1 - Validar nome da turma (tamanho mínimo, não permitir duplicado)