# Descrição

Efetuar cancelamento de enturmação do aluno

# PRÉ-CONDIÇÕES

1. Ter executado CDU Enturmar Aluno

# FLUXO PRINCIPAL

1. Usuário acessa o link "Alunos"
2. Sistema mostra alunos já enturmados (Matrícula, Nome)
3. Usuário clica no aluno que deseja o cancelamento da enturmação
4. Sistema abre a tela com dados do Aluno
5. Usuário clica no botão "Cancelar Enturmação"
6. Sistema exibe mensagem de confirmação
7. Usuário clica em "Confirmar"
8. Sistema exibe mensagem "Enturmação cancelada com sucesso"

# FLUXOS ALTERNATIVOS

## Alternativa ao passo 8 (RN1)

1.Usuário Clica em "Não confirmar"
2.Sistema exibe mensagem "Enturmação não cancelada"
3.{Passo 4}

# ESTRUTURA DE DADOS

## TRANSFERIR ALUNO

1.Selecionar Aluno

# REGRAS DE NEGÓCIO

1.RN1 - Confirmar cancelamento