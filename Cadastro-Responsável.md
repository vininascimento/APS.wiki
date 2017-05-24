### DESCRIÇÃO
Efetuar cadastro de Responsáveis no sistema

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Ter executado CDU [Cadastrar Cursos](Cadastrar-Curso)
2. Ter executado CDU [Cadastrar Disciplina](Cadastrar-Disciplina)
2. Ter executado CDU [Cadastrar Aluno](Cadastro-alunos)

### FLUXO PRINCIPAL
1. Usuário acessa o link "Cadastro de responsavel"
2. Sistema mostra consulta de responsaveis já cadastrados (Nome, aluno)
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

**Alternativa ao passo 6**
1. Preencher o CPF do responsável com um CPF inválido
2. Deve validar RDN 1

**Alternativa ao passo 6**
1. Preencher o CPF do responsável com um CPF já existente
2. Deve validar RDN 2

### ESTRUTURA DE DADOS
**TURMA**
1. NOME
2. ALUNO
5. CURSO

### REGRAS DE NEGÓCIO
1. RN1 - Validar nome do responsavel (tamanho mínimo, não permitir duplicado)