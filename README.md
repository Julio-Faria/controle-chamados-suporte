# Controle de Chamados de Suporte

Aplicação web local para registrar, acompanhar e consultar chamados de suporte técnico. O projeto está sendo desenvolvido com **Python**, **Streamlit** e **SQLite**, com foco em histórico operacional, continuidade do atendimento e rastreabilidade das intervenções.

> **Estado do projeto:** protótipo funcional em evolução. A versão 5 teve seus principais recursos validados manualmente. A versão 6 está em fase de teste pelo usuário. Este repositório está sendo preparado para documentar o desenvolvimento; o código-fonte será publicado após revisão para remover dados e artefatos locais.

## Objetivos

- Centralizar o registro de solicitações de suporte.
- Manter o histórico cronológico de diagnósticos, procedimentos e mudanças de status.
- Permitir que qualquer operador ativo dê continuidade a um chamado, independentemente de quem o abriu.
- Identificar o operador responsável por cada atividade.
- Facilitar a consulta de soluções anteriores e a exportação do histórico.

## Tecnologias

- Python
- Streamlit
- SQLite
- pandas
- openpyxl
- Git e GitHub

## Funcionalidades implementadas

- Autenticação de usuários e perfis Administrador e Usuário.
- Cadastro, edição, ativação/desativação e redefinição de senha de usuários pelo administrador.
- Abertura e consulta de chamados.
- Registro de atividades com operador e data/hora.
- Continuidade do atendimento por diferentes operadores.
- Histórico de atividades em ordem cronológica.
- Exportação do histórico para Excel.
- Numeração automática por categoria: Hardware (H), Software (SO), Sistema (SI), Rede/Conectividade (R), Acesso/Permissões (AP), Impressora (I) e Outros (O).
- Status padronizados: Aberto, Em atendimento e Finalizado.
- Migração automática dos chamados existentes para a estrutura de numeração e padronização de status.

A apresentação do status por atividade em uma única coluna está sendo validada na versão 6.

## Ambiente de desenvolvimento

O desenvolvimento atual foi realizado em Windows 11, com Python 3.14.11, pip 26.3, Git 2.56.1 e Visual Studio Code. O banco SQLite é armazenado localmente em `chamados.db`.

### Executar localmente

1. Clone o repositório:
   ```powershell
   git clone https://github.com/Julio-Faria/controle-chamados-suporte.git
   cd controle-chamados-suporte
   ```

2. Crie e ative um ambiente virtual:
   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. Instale as dependências:
   ```powershell
   pip install -r requirements.txt
   ```

4. Execute o aplicativo:
   ```powershell
   python -m streamlit run app.py
   ```

O navegador deverá abrir a aplicação localmente. A execução depende da presença do arquivo `app.py`; o código será adicionado ao repositório após revisão.

## Estrutura da documentação

- [Objetivo e requisitos](docs/objetivo-e-requisitos.md)
- [Ambiente de desenvolvimento](docs/ambiente.md)
- [Evolução do desenvolvimento](docs/evolucao.md)
- [Banco de dados](docs/banco-de-dados.md)
- [Segurança e auditoria](docs/seguranca-e-auditoria.md)
- [Roadmap](docs/roadmap.md)

## Cuidados com dados e segurança

**Não publique** o banco `chamados.db`, cópias de segurança, dados pessoais, credenciais, hashes/salts reais, arquivos `.env` ou informações privadas do ambiente. O arquivo `.gitignore` deste projeto exclui esses artefatos.

As proteções de histórico implementadas na aplicação não equivalem a uma trilha de auditoria inviolável. Quem tiver acesso direto ao arquivo SQLite e permissões suficientes no computador poderá alterá-lo fora do aplicativo. Consulte [Segurança e auditoria](docs/seguranca-e-auditoria.md).

## Limitações conhecidas

- O SQLite local é adequado ao estágio atual, mas exige avaliação antes de uso simultâneo por muitos operadores.
- Não há, neste estágio, infraestrutura de hospedagem, alta disponibilidade ou recuperação de desastre.
- Chamados criados antes da implantação do histórico não ganham retroativamente eventos ou identificação de operadores que não foram registrados na época.
- A versão 6 ainda está em validação.

## Próximos passos

Consulte o [roadmap](docs/roadmap.md) para acompanhar as melhorias planejadas.
