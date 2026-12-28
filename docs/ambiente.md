# Ambiente de desenvolvimento

## Ambiente utilizado

| Componente | Versão / informação |
|---|---|
| Sistema operacional | Windows 11 |
| Python | 3.14.11 |
| pip | 26.3 |
| Git | 2.56.1 |
| Editor | Visual Studio Code |
| Interface | Streamlit 1.69.0 |
| Banco de dados | PostgreSQL 17.12 |
| Driver PostgreSQL | psycopg 3.3.11 |
| pandas | 3.1.2 |
| openpyxl | 3.1.5 |
| Empacotamento | PyInstaller 6.22.3 |
| Instalador Windows | Inno Setup |

As versões registram o ambiente utilizado na validação da versão 1.0.0. As dependências Python são declaradas em `requirements.txt`.

## Organização local

O projeto foi desenvolvido em Windows 11. O ambiente virtual Python fica em `.venv/`, dentro da pasta de trabalho. Arquivos de configuração e dados locais não devem ser enviados ao repositório.

## Preparação do ambiente Python

No PowerShell, a partir da pasta do projeto:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

O ambiente virtual isola as bibliotecas do projeto da instalação global do Python.

## Banco de dados

A aplicação utiliza PostgreSQL 17.12, executado como serviço do Windows durante o desenvolvimento. O banco de aplicação chama-se `controle_chamados`; os parâmetros de conexão são fornecidos por variáveis de ambiente carregadas de um arquivo `.env` local.

O arquivo `.env` não deve ser versionado. Não registre senhas, tokens ou valores reais de conexão na documentação pública. Consulte [Instalação no Windows](instalacao-windows.md).

## Execução em desenvolvimento

A aplicação PostgreSQL é iniciada pelo script local `iniciar_app.py`, que carrega a configuração local e inicia o Streamlit. O arquivo `app_postgres.py` contém a aplicação.

Os nomes e caminhos acima descrevem a organização do ambiente de desenvolvimento; não implicam que esses arquivos ou credenciais estejam publicados neste repositório.

## Empacotamento

A versão Windows foi empacotada com PyInstaller no modo `onedir`. O executável depende da pasta `_internal`, que contém o runtime e os módulos necessários. O Inno Setup foi utilizado para criar o instalador, atalhos e desinstalador.

O PostgreSQL permanece como serviço externo ao pacote. A instalação do aplicativo não instala, remove nem administra o servidor ou o banco de dados.

## Cuidados operacionais

- Fazer backup do banco antes de migrações ou alterações estruturais.
- Não executar novamente uma migração já concluída sem um plano explícito de recuperação.
- Não remover o banco SQLite original enquanto ele for necessário como cópia histórica.
- Não armazenar o arquivo `.env` no Git.
- Não distribuir instaladores que contenham credenciais.
