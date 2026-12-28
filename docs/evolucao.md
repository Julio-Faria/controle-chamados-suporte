# Evolução do desenvolvimento

Este documento registra a evolução funcional e técnica do Controle de Chamados de Suporte. As etapas foram realizadas incrementalmente, com validações manuais dos principais fluxos.

## Etapas iniciais — aplicação e operação

O projeto começou como uma aplicação local em Python e Streamlit, com persistência SQLite. Foram implementados abertura, consulta e atualização de chamados, autenticação, perfis Administrador e Usuário, administração de contas, histórico de atividades, continuidade do atendimento entre operadores e exportação para Excel.

## Numeração e padronização dos chamados

A aplicação passou a gerar números sequenciais por categoria, utilizando prefixos para Hardware (H), Software (SO), Sistema (SI), Rede/Conectividade (R), Acesso/Permissões (AP), Impressora (I) e Outros (O).

Os status foram padronizados para Aberto, Em atendimento e Finalizado. As alterações foram realizadas preservando os registros existentes.

## Histórico e consulta detalhada

O histórico foi evoluído para registrar as atividades em ordem cronológica, com operador, data/hora, tipo e descrição. A aplicação permite que operadores diferentes continuem o mesmo chamado.

Foi implementada uma consulta detalhada: clicar diretamente no número do chamado na listagem abre a janela com os dados e a linha do tempo daquele registro. A identificação do finalizador depende da existência do evento correspondente no histórico; não são atribuídos operadores retroativamente.

## Migração para PostgreSQL

A persistência foi migrada de SQLite para PostgreSQL 17.12. A estrutura PostgreSQL foi criada com as tabelas `chamados`, `usuarios` e `atividades`, índices e triggers para bloquear UPDATE e DELETE das atividades.

A migração foi concluída e validada com:
- 12 chamados;
- 2 usuários;
- 26 atividades;
- 40 registros no total.

As sequências dos identificadores foram ajustadas após a transferência. A integridade do banco SQLite e as chaves estrangeiras foram verificadas antes da migração. O banco SQLite original foi mantido localmente.

## Validação funcional após a migração

Foram testados os seguintes fluxos:
- Login dos dois perfis.
- Consulta de chamados abertos e finalizados.
- Bloqueio de cadastro em branco.
- Abertura de chamado.
- Registro de diagnóstico e atividade por um operador.
- Continuidade do atendimento por outro operador.
- Alteração de status e finalização.
- Consulta do histórico por diferentes operadores.
- Desativação de usuário e bloqueio de novo login.
- Preservação do histórico após desativar uma conta.

Os testes foram concluídos sem erros visíveis na interface.

## Empacotamento para Windows — versão 1.0.0

Foi criado um iniciador para carregar a configuração local e iniciar o Streamlit. O PyInstaller foi utilizado no modo `onedir`, incluindo as dependências e a aplicação. Foi adicionado um ícone próprio ao executável.

O Inno Setup foi utilizado para criar o instalador Windows, com diretório de instalação por usuário, atalhos e desinstalador. O instalador foi compilado com sucesso, instalado e testado no mesmo computador de desenvolvimento. A abertura pelo atalho e o login foram confirmados.

**Limite do teste:** a instalação validada utiliza o PostgreSQL já instalado e ativo no computador. O instalador não instala nem configura o servidor PostgreSQL. O pacote de teste local também contém configuração `.env` específica do ambiente e não é apropriado para distribuição pública.

## Situação da versão 1.0.0

- [x] Aplicação PostgreSQL funcional no Windows.
- [x] Migração inicial dos dados validada.
- [x] Testes manuais dos principais fluxos.
- [x] Executável criado com PyInstaller.
- [x] Instalador criado com Inno Setup.
- [x] Instalação e abertura pelo atalho testadas.
- [ ] Configuração segura e individual para outras máquinas.
- [ ] Testes automatizados abrangentes.
- [ ] Processo documentado de backup e restauração testado.
- [ ] Implantação em servidor centralizado.

## Princípios adotados

- Preservar os dados existentes durante atualizações.
- Não executar migrações repetidamente sem necessidade.
- Não apagar nem reconstruir o banco para contornar erros.
- Não inventar atividades, operadores ou horários ausentes no histórico.
- Distinguir teste local de prontidão para distribuição.
- Não publicar credenciais, bancos, backups ou dados privados.
