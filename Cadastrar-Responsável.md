### DESCRIÇÃO
Efetuar cadastro de responsáveis no sistema

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Ter executado CDU [Cadastrar Aluno](Cadastrar-Aluno)

### FLUXO PRINCIPAL
1. Usuário acessa o link "Cadastro de Responsáveis"
2. Sistema mostra responsáveis já cadastradas (Nome, Aluno, CPF, Grau de Parentesco)
3. Usuário clica no botão "Cadastrar"
4. Sistema abre a tela de cadastro (conforme protótipo anexo)
5. Usuário preenche as informações
6. Usuário clica no botão "Salvar"
7. Sistema validar as regras de negócio (RN1, RN2, RN3, RN4)
8. Sistema exibe mensagem "Informação salva com sucesso"

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 7 (RN1)**
1. Usuário não preenche nome da turma
2. Sistema valida RN1
3. Sistema exibe mensagem "Nome do responsável deve ter entre 3 e 70 caracteres"
4. {Passo 5}

**Alternativa ao passo 7 (RN2)**
1. Usuário não preenche CPF
2. Sistema Valida RN2
3. Sistema exibe mensagem "CPF deve conter 13 números"
4. {Passo 5}

**Alternativa ao passo 7 (RN2)**
1. Usuário não seleciona Aluno
2. Sistema Valida RN3
3. Sistema exibe mensagem "Deve escolher um aluno".
4. {Passo 5}

**Alternativa ao passo 7 (RN3)**
1. Usuário não seleciona Aluno
2. Sistema Valida RN3
3. Sistema exibe mensagem "Deve escolher um aluno".
4. {Passo 5}

**Alternativa ao passo 7 (RN4)**
1. Usuário não seleciona Grau de Parentesco
2. Sistema Valida RN4
3. Sistema exibe mensagem "Deve escolher um Grau de Parentesco".
4. {Passo 5}

**Alternativa ao passo 3 - {Passo 3}**
1. {Passo 1}
2. {Passo 2}
3. {Passo 3}

### ESTRUTURA DE DADOS
**TURMA**
1. NOME
2. CPF
3. Aluno
4. Grau de Parentesco

### REGRAS DE NEGÓCIO
1. RN1 - Validar nome do responsável (tamanho mínimo, tamanho máximo)
2. RN2 - Validar CPF (tamanho 13)
3. RN3 - Validar Aluno escolhido
3. RN4 - Validar Grau de Parentesco escolhido