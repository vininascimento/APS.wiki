### DESCRIÇÃO
Efetuar cadastro de Disciplina no sistema

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Ter executado CDU [Cadastrar Cursos](Cadastrar-Curso)
2. Ter executado CDU [Cadastrar Disciplina](Cadastrar-Disciplina)

### FLUXO PRINCIPAL
1. Usuário acessa o link "Cadastro de curso"
2. Sistema mostra consulta de cursos já cadastradas ( Curso, Ano, Disciplinas)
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

### ESTRUTURA DE DADOS
**TURMA**
1. NOME
2. ANO
3. SALA
4. DISCIPLINA
5. [CURSO](Cadastrar-Curso)

### REGRAS DE NEGÓCIO
1. RN1 - Validar nome da turma (tamanho mínimo, não permitir duplicado)