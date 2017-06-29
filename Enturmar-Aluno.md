# DESCRIÇÃO

Efetuar enturmação de alunos no sistema

# ATORES

1.Secretária

# PRÉ-CONDIÇÕES

1. Ter executado CDU Cadastrar Aluno

# FLUXO PRINCIPAL

1.Usuário acessa o link "Alunos"
2.Sistema mostra alunos já enturmados (Matrícula, Nome)
3.Usuário clica no botão "Efetuar Enturmação"
4.Sistema abre a tela de cadastro (conforme protótipo anexo)
5.Usuário preenche as informações
6.Usuário clica no botão "Salvar"
7.Sistema valida as regras de negócio (RN1)
8.Sistema exibe mensagem "Aluno enturmado com sucesso

# FLUXOS ALTERNATIVOS

## Alternativa ao passo 7 (RN1)

1.Usuário não seleciona Aluno
2.Sistema valida RN1
3.Sistema exibe mensagem "Selecione um Aluno"
4.{Passo 5}

## Alternativa ao passo 3 - {Passo 3}

1.{Passo 1}
2.{Passo 2}
3.{Passo 3}

# ESTRUTURA DE DADOS

## ENTURMAR ALUNO

1.Selecionar Aluno

# REGRAS DE NEGÓCIO

1.RN1 - Validar aluno selecionado