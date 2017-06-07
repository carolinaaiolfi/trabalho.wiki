### DESCRIÇÃO
Efetuar cadastro de professores no sistema

### ATORES
1. Secretária

### FLUXO PRINCIPAL
1. Usuário acessa o link "Cadastro de professores"
2. Sistema mostra professores já cadastrados (Nome, Curso, CPF, Nascimento)
3. Usuário clica no botão "Cadastrar"
4. Sistema abre a tela de cadastro (conforme protótipo anexo)
5. Usuário preenche as informações
6. Usuário clica no botão "Salvar"
7. Sistema validar as regras de negócio (RN1, RN2, RN3, RN4)
8. Sistema exibe mensagem "Informação salva com sucesso"

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 7(RN1) **
1. Usuário não preenche nome do professor
2. Sistema valida RN1
3. Sistema exibe mensagem "Nome da do professor deve conter entre 3 e 70 caracteres"
4. {Passo 5}

**Alternativa ao passo 7(RN2) **
1. Usuário não escolhe o curso 
2. Sistema valida RN2
3. Sistema exibe mensagem "Deve escolher o curso"
4. {Passo 5}

**Alternativa ao passo 7(RN3) **
1. Usuário não preenche CPF
2. Sistema valida RN3
3. Sistema exibe mensagem "CPF deve conter 13 números"
4. {Passo 5}

**Alternativa ao passo 7(RN4) **
1. Usuário não preenche data de nascimento
2. Sistema valida RN4
3. Sistema exibe mensagem "Data de nascimento deve estar depois de 1970 e antes de ano_atual"
4. {Passo 5}

**Alternativa ao passo 3 - {Passo 3}**
1. {Passo 1}
2. {Passo 2}
3. {Passo 3}

### ESTRUTURA DE DADOS
**TURMA**
1. Nome
2. Curso
3. CPF
4. Nascimento

### REGRAS DE NEGÓCIO
1. RN1 - Validar nome do professor (tamanho mínimo, tamanho máximo)
2. RN2 - Validar escolha do curso
3. RN3 - Validar CPF (deve conter 13 números)
4. RN4 - Validar Nascimento (entre 1970 e ano atual)