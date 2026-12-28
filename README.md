# Controle de Chamados de Suporte

Aplicação local para registrar, acompanhar e consultar chamados de suporte técnico. O projeto evoluiu de um protótipo com SQLite para uma aplicação com **Python, Streamlit e PostgreSQL**, empacotada para instalação no Windows.

> **Estado atual — versão 1.0.0 instalável:** aplicação migrada para PostgreSQL, dados históricos transferidos e validados, executável gerado com PyInstaller e instalador Windows criado com Inno Setup. A instalação e os principais fluxos foram testados no ambiente de desenvolvimento Windows 11.

## Objetivos

- Centralizar solicitações de suporte técnico.
- Registrar diagnósticos, procedimentos, resoluções e mudanças de status.
- Manter histórico cronológico das intervenções.
- Permitir que operadores diferentes deem continuidade ao mesmo chamado.
- Identificar o operador responsável por cada atividade.
- Facilitar consultas e exportação de informações.

## Funcionalidades

- Autenticação com perfis Administrador e Usuário.
- Cadastro, edição, ativação e desativação de contas pelo administrador.
- Abertura, consulta e atualização de chamados.
- Numeração sequencial por categoria (H, SO, SI, R, AP, I e O).
- Registro de atividades com operador, data/hora, tipo e descrição.
- Continuidade do atendimento por diferentes operadores.
- Histórico cronológico e identificação do operador que finalizou quando há evento correspondente.
- Exportação do histórico para Excel.
- Proteção contra atualização e exclusão de atividades por meio de triggers no PostgreSQL.

## Tecnologias

- Python 3.14
- Streamlit
- PostgreSQL 17
- psycopg 3
- pandas e openpyxl
- PyInstaller
- Inno Setup
- Git e GitHub

As versões exatas das dependências Python estão registradas em `requirements.txt`.

## Arquitetura atual

A aplicação Streamlit é executada localmente no Windows e acessa um servidor PostgreSQL. Na versão instalável, o PyInstaller empacota o runtime Python e as dependências; o Inno Setup gera o instalador e os atalhos do Windows.

**O PostgreSQL é um pré-requisito separado:** ele não é incorporado ao executável nem instalado pelo instalador do aplicativo. O serviço do banco precisa estar ativo e a conexão precisa estar configurada.

A migração inicial transferiu e validou:
- 12 chamados;
- 2 usuários;
- 26 atividades.

Total: 40 registros. O banco SQLite original foi preservado como fonte histórica/backup local e não deve ser publicado.

## Instalação e execução

Consulte [Instalação no Windows](docs/instalacao-windows.md) para os pré-requisitos, configuração e fluxo de instalação da versão 1.0.0.

O arquivo `.env` contém credenciais e configurações locais. Ele **não faz parte do repositório público** e não deve ser compartilhado. O instalador produzido para o ambiente de desenvolvimento foi configurado localmente com esse arquivo; esse artefato não deve ser distribuído a terceiros sem antes remover o segredo e definir um processo seguro de configuração.

> **Disponibilidade do código:** este repositório documenta o projeto e sua evolução. O código executável da versão PostgreSQL e os artefatos de instalação não são publicados nesta atualização documental.

## Documentação

- [Objetivo e requisitos](docs/objetivo-e-requisitos.md)
- [Ambiente de desenvolvimento](docs/ambiente.md)
- [Instalação no Windows](docs/instalacao-windows.md)
- [Evolução do desenvolvimento](docs/evolucao.md)
- [Banco de dados](docs/banco-de-dados.md)
- [Segurança e auditoria](docs/seguranca-e-auditoria.md)
- [Roadmap](docs/roadmap.md)

## Segurança e dados

Não publique bancos de dados, backups, dados pessoais, credenciais, arquivos `.env`, hashes/salts reais, logs sensíveis ou informações privadas de infraestrutura.

Os triggers de proteção do histórico ajudam a impedir alterações acidentais pelo fluxo normal da aplicação, mas não constituem auditoria inviolável. Consulte [Segurança e auditoria](docs/seguranca-e-auditoria.md).

## Próximos passos

A próxima evolução deve priorizar configuração segura de credenciais, testes automatizados, rotina de backup e restauração, separação de privilégios no PostgreSQL e avaliação de hospedagem centralizada.
