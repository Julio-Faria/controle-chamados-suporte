# Instalação no Windows

## Escopo

Este documento descreve a instalação local validada da versão 1.0.0 no Windows 11. O procedimento foi testado no computador de desenvolvimento, onde o PostgreSQL já estava instalado e configurado.

**Atenção:** o instalador do Controle de Chamados não instala o PostgreSQL. Ele instala o aplicativo Windows e seus componentes empacotados. O serviço do banco precisa existir, estar ativo e aceitar conexões.

## Pré-requisitos

- Windows 11 compatível com arquitetura x64.
- PostgreSQL 17 instalado e em execução.
- Banco de dados e estrutura preparados conforme o script SQL de implantação mantido no ambiente de desenvolvimento.
- Configuração de conexão fornecida localmente, sem credenciais compartilhadas ou embutidas no pacote público.

A versão 1.0.0 foi validada em uma máquina que já possuía o PostgreSQL 17.12 e o banco `controle_chamados`.

## Instalação local validada

O instalador foi gerado com Inno Setup a partir da saída `onedir` do PyInstaller. O teste confirmou:

1. A compilação do instalador.
2. A instalação no diretório por usuário do Windows.
3. A criação do atalho no Menu Iniciar.
4. A abertura do aplicativo pelo atalho.
5. A apresentação da tela de login e o acesso ao sistema.
6. A consulta dos dados existentes no PostgreSQL.

O caminho de instalação sugerido pelo assistente é:

```text
%LOCALAPPDATA%\Programs\ControleChamados
```

O instalador de teste foi produzido para o ambiente local de desenvolvimento. Ele não deve ser redistribuído, pois foi configurado com arquivo `.env` específico dessa máquina.

## Configuração e credenciais

A aplicação utiliza variáveis de ambiente para conexão ao PostgreSQL. O arquivo `.env` é local e contém credenciais. Não o envie ao GitHub, não o inclua em releases públicas e não compartilhe o instalador de teste.

Para distribuir em outra máquina, ainda é necessário implementar um fluxo seguro de configuração individual, que não incorpore senha de banco no executável ou no instalador.

## Serviço PostgreSQL

O PostgreSQL é um componente separado do aplicativo. Antes de iniciar o Controle de Chamados:

- Confirme que o serviço PostgreSQL está em execução.
- Confirme que o banco e as tabelas necessários existem.
- Confirme que a configuração local aponta para a instância correta.
- Confirme que a conta de execução possui apenas os privilégios necessários.

A desinstalação do aplicativo não deve remover o PostgreSQL nem apagar o banco de dados. O banco deve ser administrado e protegido separadamente.

## Desenvolvimento e empacotamento

O fluxo utilizado no ambiente de desenvolvimento foi:

1. Preparar o ambiente virtual e instalar `requirements.txt`.
2. Validar a aplicação Streamlit conectada ao PostgreSQL.
3. Executar o iniciador local.
4. Gerar o pacote `onedir` com PyInstaller, mantendo a pasta `_internal`.
5. Criar o instalador Windows com Inno Setup.
6. Instalar e testar em ambiente controlado.

Os scripts de implantação e os arquivos com configurações locais não devem conter segredos versionados.

## Limitações conhecidas

- A instalação validada é local e depende do PostgreSQL já instalado.
- Não foi validada instalação em uma segunda máquina.
- Não há configuração automatizada do servidor PostgreSQL pelo instalador.
- O instalador de teste não é adequado à distribuição pública enquanto depender de um `.env` com credencial.
- Atualizações futuras devem preservar a configuração local e nunca substituir ou apagar o banco de dados.

## Antes de uma distribuição

- [ ] Criar configuração individual segura por instalação.
- [ ] Remover qualquer segredo do pacote.
- [ ] Separar privilégios de migração e execução no PostgreSQL.
- [ ] Testar em uma máquina limpa.
- [ ] Documentar instalação e atualização do PostgreSQL.
- [ ] Testar backup e restauração.
