# Segurança e auditoria

## Autenticação e perfis

A aplicação utiliza autenticação por usuário e senha e diferencia os perfis Administrador e Usuário. O administrador gerencia contas; ambos os perfis operacionais podem abrir, consultar, atualizar e finalizar chamados conforme as permissões implementadas.

Contas podem ser desativadas. A desativação bloqueia o acesso pela aplicação sem apagar o usuário nem os registros históricos associados.

As senhas não devem ser armazenadas em texto puro. Os dados de autenticação ficam no banco; credenciais reais e material derivado de contas reais não devem ser publicados.

## Rastreabilidade operacional

As atividades registram informações para identificar as intervenções realizadas:

- Chamado relacionado.
- Operador responsável.
- Data e hora.
- Tipo de atividade.
- Descrição.
- Alterações de status registradas como eventos.

O chamado não pertence exclusivamente ao operador que o abriu. Outro operador ativo pode dar continuidade ao atendimento, e cada intervenção permanece associada ao seu responsável.

## Proteção do histórico no PostgreSQL

A estrutura atual possui triggers que impedem UPDATE e DELETE na tabela de atividades. O objetivo é evitar que o fluxo normal da aplicação sobrescreva ou remova intervenções anteriores.

Essa proteção é uma camada de integridade, não uma trilha de auditoria inviolável. A conta proprietária do banco ou outra conta com privilégios administrativos pode modificar objetos, permissões ou dados. O ambiente atual não deve ser descrito como sistema de auditoria formal.

## Credenciais e configuração

A conexão com PostgreSQL é configurada por variáveis de ambiente carregadas de um arquivo `.env` local.

Regras para o repositório público:

- Nunca versionar `.env`.
- Nunca publicar senhas, tokens, hashes ou salts reais.
- Nunca publicar banco de dados, backups ou logs com dados pessoais.
- Nunca publicar dados de solicitantes, contatos ou informações internas.
- Não incluir no instalador público uma senha compartilhada de banco.

**Atenção ao instalador 1.0.0 do ambiente de desenvolvimento:** o pacote local foi montado incluindo o arquivo `.env` para permitir o teste no próprio computador. Esse instalador é específico do ambiente e não deve ser distribuído ou publicado. Uma versão destinada a outras máquinas precisa de um processo seguro de configuração de conexão e credenciais, sem segredo embutido no instalador.

## Melhorias de segurança necessárias antes de distribuição

- Separar a conta proprietária/migradora da conta utilizada em tempo de execução.
- Conceder à aplicação apenas os privilégios mínimos necessários.
- Definir configuração segura e individual de credenciais por instalação.
- Automatizar backups e testar restaurações.
- Registrar eventos de autenticação e administração.
- Avaliar monitoramento e centralização de logs.
- Definir política de atualização, retenção e proteção dos backups.
- Avaliar mecanismos adicionais de detecção de alteração do histórico.

## Escopo

O projeto é uma aplicação em evolução e material de portfólio. A autenticação, os perfis e os mecanismos de integridade implementados não substituem uma avaliação formal de segurança, controles de infraestrutura, gestão de segredos ou auditoria independente.
