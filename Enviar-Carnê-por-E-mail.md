# DESCRIÇÃO

Efetuar impressão de carnês do aluno

# ATORES

1.Secretária

#PRÉ-CONDIÇÕES

1.Ter executado CDU Enturmar Aluno

# FLUXO PRINCIPAL

1.Usuário acessa o link "Alunos"
2.Sistema mostra alunos já enturmados (Matrícula, Nome)
3.Usuário clica no aluno que deseja enviar carnê por e-mail
4.Sistema abre a tela com dados do Aluno
5.Usuário clica no botão "Enviar carnê por e-mail"
6.Usuário seleciona o período que deseja das mensalidades
7.Sistema valida as regras de negócio (RN1)
8.Sistema exibe mensagem "Carnê enviado sucesso"

# FLUXOS ALTERNATIVOS

## Alternativa ao passo 8 (RN1)

1.Usuário não seleciona data
2.Sistema valida RN1
3.Sistema exibe mensagem "Selecione uma data"
4.{Passo 5}

## Alternativa ao passo 8 (RN1)

1.Usuário seleciona data fora do permitido
2.Sistema valida RN1
3.Sistema exibe mensagem "Selecione uma data em que o aluno possui mensalidades"
4.{Passo 5}

## Alternativa ao passo 3 - {Passo 3}

1.{Passo 1}
2.{Passo 2}
3.{Passo 3}

# ESTRUTURA DE DADOS

## TRANSFERIR ALUNO

1.Selecionar Aluno
2.Informar data para qual quer imprimir os carnês

# REGRAS DE NEGÓCIO

1. RN1 - Validar data escolhida