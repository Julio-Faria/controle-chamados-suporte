# Evolução do desenvolvimento

Este documento registra as etapas realizadas até a preparação inicial do repositório público. O projeto foi construído incrementalmente, testando as funcionalidades antes de avançar.

## Etapa 1 — Aplicação inicial

Foi criada uma primeira versão do aplicativo em Python e Streamlit, com aproximadamente 325 linhas.

A aplicação inicial contemplava o fluxo básico de chamados, incluindo cadastro, consulta, atualização, histórico e exportação para Excel.

## Etapa 2 — Autenticação e perfis

A aplicação evoluiu para incluir autenticação e dois perfis:

- Administrador.
- Usuário comum.

Foi implementado o cadastro do primeiro administrador, login e encerramento de sessão. O administrador passou a gerenciar contas de usuários.

As senhas passaram a ser armazenadas usando PBKDF2-HMAC-SHA256, com salt aleatório individual e 310.000 iterações. A senha não é armazenada em texto puro.

## Etapa 3 — Gestão de usuários

A administração de usuários foi ampliada para permitir edição do nome de exibição, login e perfil, ativação/desativação e redefinição de senha.

Durante os testes, foram identificados e corrigidos problemas no fluxo de edição e persistência das alterações. O cadastro e o gerenciamento de um segundo operador foram testados.

## Etapa 4 — Histórico de atividades e continuidade

Foi criada uma estrutura própria para registrar atividades relacionadas a cada chamado.

Os eventos registram data/hora, operador, tipo de atividade e descrição. A aplicação passou a permitir que um operador diferente daquele que abriu o chamado continue o atendimento.

O histórico pode ser consultado em linha do tempo e exportado para Excel.

Foram adicionadas proteções na aplicação para impedir atualização e exclusão de eventos históricos por meio dos fluxos normais do aplicativo. Essas proteções não impedem alterações diretas no arquivo SQLite por alguém com acesso suficiente ao computador.

## Etapa 5 — Numeração e padronização de status (versão 5)

A versão 5 ampliou a aplicação para incluir:

- Número de chamado legível, sequencial por categoria.
- Prefixos próprios para Hardware, Software, Sistema, Rede/Conectividade, Acesso/Permissões, Impressora e Outros.
- Exibição do número nas telas de consulta e atualização.
- Filtro de chamados pelo número.
- Migração automática dos chamados já existentes, sem apagar seus registros.
- Padronização dos status atuais para Aberto, Em atendimento e Finalizado.
- Conversão dos valores legados “Em andamento” e “Concluído” para os novos rótulos.

A versão 5 tinha aproximadamente 770 linhas. O usuário confirmou o funcionamento dos principais fluxos após os testes realizados.

## Etapa 6 — Apresentação do status no histórico (versão 6)

Foi planejada uma alteração de apresentação para substituir as colunas separadas de valor anterior e valor novo por uma única coluna denominada **Status** nas consultas do histórico, tela de atualização e exportação Excel.

A intenção é que cada atividade apresente o status correspondente àquele ponto da evolução do chamado, sem repetir indevidamente o status atual em eventos antigos.

Os campos de valor anterior e valor novo devem ser preservados internamente no banco durante a transição, evitando perda dos registros existentes.

**Situação:** versão 6 entregue para teste manual pelo usuário. A validação final ainda está pendente e não deve ser considerada concluída até a confirmação dos testes.

## Princípios adotados durante a evolução

- Fazer alterações incrementais.
- Preservar o banco existente.
- Manter os eventos anteriores.
- Não atribuir retroativamente operadores ou atividades que não foram registrados.
- Distinguir recursos implementados de recursos ainda em validação.
- Fazer backup antes de substituir versões do aplicativo.
