# Evolução do desenvolvimento

Este documento registra as etapas realizadas durante a construção do aplicativo. O projeto foi desenvolvido incrementalmente, com testes manuais entre as principais alterações.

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

## Etapa 6 — Status por atividade (versão 6)

A versão 6 alterou a apresentação do histórico para utilizar uma coluna denominada **Status**, em vez de exibir separadamente valor anterior e valor novo na interface.

Os campos de valor anterior e valor novo foram preservados internamente no banco. A consulta apresenta o status associado à atividade; registros anteriores à inclusão desse campo permanecem identificados como informação não registrada, sem reconstrução artificial.

**Situação:** versão 6 testada e confirmada pelo usuário.

## Etapa 7 — Consulta detalhada do chamado (versão 7)

A versão 7 introduziu uma apresentação mais compacta na listagem do histórico e uma janela de detalhes do chamado.

A janela reúne os dados do chamado e sua linha do tempo. Também foi incluída a identificação de quem finalizou o chamado quando existe no histórico um evento de alteração para o status “Finalizado”.

Chamados antigos sem esse evento não recebem um operador presumido.

## Etapa 8 — Interação na listagem (versão 8)

A versão 8 tentou permitir a abertura da janela de detalhes por meio da seleção de uma linha da tabela do histórico.

Durante a avaliação do comportamento, foi identificado que essa interação permite selecionar a linha/tabela, mas não corresponde ao requisito final: o usuário deseja clicar diretamente no número do chamado (por exemplo, **SI02**) para abrir os detalhes.

**Situação:** a abordagem da versão 8 não atende integralmente à interação solicitada. A correção para tornar apenas o número do chamado clicável está pendente e deverá ser implementada em uma próxima versão, seguida de teste na interface.

## Princípios adotados durante a evolução

- Fazer alterações incrementais.
- Preservar o banco existente.
- Manter os eventos anteriores.
- Não atribuir retroativamente operadores ou atividades que não foram registrados.
- Distinguir recursos implementados de recursos ainda em validação.
- Fazer backup antes de substituir versões do aplicativo.
- Não considerar uma alteração concluída antes de testar seu comportamento na interface.
