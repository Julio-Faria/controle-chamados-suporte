# Roadmap

O roadmap separa o que foi implementado e validado no ambiente local das atividades ainda necessárias para distribuição e operação em outros ambientes.

## Concluído e validado localmente

- [x] Aplicação em Python e Streamlit.
- [x] Persistência inicial em SQLite.
- [x] Autenticação e perfis Administrador e Usuário.
- [x] Administração de usuários, incluindo ativação e desativação.
- [x] Abertura e consulta de chamados.
- [x] Numeração automática por categoria.
- [x] Registro cronológico de atividades com operador e data/hora.
- [x] Continuidade do chamado por diferentes operadores.
- [x] Exportação do histórico para Excel.
- [x] Consulta detalhada pelo clique no número do chamado.
- [x] Migração inicial de SQLite para PostgreSQL.
- [x] Validação de 12 chamados, 2 usuários e 26 atividades migrados.
- [x] Triggers PostgreSQL para bloquear UPDATE e DELETE das atividades.
- [x] Testes manuais dos principais fluxos após a migração.
- [x] Empacotamento do aplicativo Windows com PyInstaller.
- [x] Criação do instalador e dos atalhos com Inno Setup.
- [x] Instalação e abertura do aplicativo testadas no computador de desenvolvimento.

## Prioridades antes de distribuir para outras máquinas

1. **Configuração segura**
   - Remover credenciais do pacote de instalação.
   - Criar fluxo de configuração individual por ambiente.
   - Não distribuir uma senha compartilhada do PostgreSQL.

2. **Privilégios do banco**
   - Separar usuário proprietário/migrador do usuário de execução.
   - Aplicar privilégio mínimo à conta utilizada pela aplicação.
   - Documentar criação e atualização do esquema.

3. **Operação e recuperação**
   - Automatizar backup do PostgreSQL.
   - Documentar e testar restauração.
   - Definir retenção e armazenamento protegido dos backups.

4. **Qualidade**
   - Criar testes automatizados para autenticação, permissões e ciclo de vida dos chamados.
   - Testar concorrência e falhas de conexão.
   - Validar atualização do aplicativo sem perda de configuração ou dados.

## Evolução de arquitetura

- Avaliar hospedagem centralizada em Linux e Docker.
- Permitir acesso de múltiplos operadores por rede com autenticação.
- Separar configuração, aplicação e banco de dados.
- Avaliar uma interface específica para solicitantes.
- Implementar monitoramento e logs operacionais.

## Critério de conclusão

Uma atividade só deve ser marcada como concluída depois de implementada e testada. A instalação local da versão 1.0.0 não significa que o aplicativo esteja pronto para distribuição pública ou operação em produção.
