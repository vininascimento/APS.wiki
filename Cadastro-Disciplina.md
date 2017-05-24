### DESCRIÇÃO
Efetuar cadastro de Disciplina no sistema

### ATORES
1. Gestor

### PRÉ-CONDIÇÕES
1. Nenhuma

### FLUXO PRINCIPAL
1. Usuário acessa o link "Cadastro de Diciplina"
2. Sistema mostra consulta de diciplinas já cadastradas
3. Usuário clica no botão "Cadastrar"
4. Sistema abre a tela de cadastro (conforme protótipo anexo)
5. Usuário preenche as informações
6. Usuário clica no botão "Salvar"
7. Sistema validar as regras de negócio (RN1, RN2)
8. Sistema exibe mensagem "Informação salva com sucesso"

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 7**
1. Usuário não preenche nome da diciplina
2. Sistema valida RN1
3. Sistema exibe mensagem "Nome da turma deve ter 5 caracteres"

**Alternativa ao passo 6**
1. Usuário preenche nome da diciplina com nome ja existente
2. Sistema valida RN1
3. Sistema exibe mensagem "Nome do diciplina deve ter 5 caracteres"

### ESTRUTURA DE DADOS
**TURMA**
1. NOME
2. CURSO
3. IDENTIFICADOR
4. OBJETIVOS

### REGRAS DE NEGÓCIO
1. RN1 - Validar nome dA diciplina (tamanho mínimo, não permitir duplicado)