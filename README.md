# Controle de Chamados de Suporte

Aplicação web local para registrar, acompanhar e consultar chamados de suporte técnico. O projeto está sendo desenvolvido com **Python**, **Streamlit** e **SQLite**, com foco em histórico operacional, continuidade do atendimento e rastreabilidade das intervenções.

> **Estado do projeto:** protótipo funcional em evolução. As versões 5 e 6 tiveram seus principais recursos validados manualmente. A versão 7 introduziu a janela de detalhes; a versão 8 experimentou seleção de linha e não atendeu ao comportamento esperado. A **versão 9 foi testada e validada na interface**: clicar diretamente no número do chamado abre a janela de detalhes correspondente.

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
- Exibição do status associado a cada atividade, preservando os dados de alteração no banco.
- Listagem compacta do histórico e janela de detalhes do chamado.
- Número do chamado como elemento clicável: clicar diretamente em identificadores como SI02 abre o popup daquele chamado.
- Identificação do operador que finalizou o chamado quando essa informação existe no histórico.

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

A execução local requer o código do aplicativo em `app.py`. O banco local é criado/gerenciado pela aplicação conforme sua inicialização.

## Estrutura da documentação

- [Objetivo e requisitos](docs/objetivo-e-requisitos.md)
- [Ambiente de desenvolvimento](docs/ambiente.md)
- [Evolução do desenvolvimento](docs/evolucao.md)
- [Banco de dados](docs/banco-de-dados.md)
- [Segurança e auditoria](docs/seguranca-e-auditoria.md)
- [Roadmap](docs/roadmap.md)

## Cuidados com dados e segurança

**Não publique** o banco `chamados.db`, cópias de segurança, dados pessoais, credenciais, hashes/salts reais, arquivos `.env` ou informações privadas do ambiente. O arquivo `.gitignore` do projeto exclui esses artefatos locais.

As proteções de histórico implementadas na aplicação não equivalem a uma trilha de auditoria inviolável. Quem tiver acesso direto ao arquivo SQLite e permissões suficientes no computador poderá alterá-lo fora do aplicativo. Consulte [Segurança e auditoria](docs/seguranca-e-auditoria.md).

## Limitações conhecidas

- O SQLite local é adequado ao estágio atual, mas exige avaliação antes de uso simultâneo por muitos operadores.
- Não há, neste estágio, infraestrutura de hospedagem, alta disponibilidade ou recuperação de desastre.
- Chamados criados antes da implantação do histórico não ganham retroativamente eventos ou identificação de operadores que não foram registrados na época.

## Próximos passos

Consulte o [roadmap](docs/roadmap.md) para acompanhar as melhorias planejadas.
