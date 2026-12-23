# Roadmap

O roadmap é uma lista de evolução planejada. Os itens futuros não representam funcionalidades já entregues.

## Concluído ou implementado no protótipo

- [x] Aplicação inicial em Python e Streamlit.
- [x] Persistência local com SQLite.
- [x] Cadastro e consulta de chamados.
- [x] Autenticação de usuários.
- [x] Perfis Administrador e Usuário.
- [x] Administração de contas pelo administrador.
- [x] Registro de atividades com operador e data/hora.
- [x] Continuidade do chamado por diferentes operadores.
- [x] Consulta cronológica do histórico.
- [x] Exportação do histórico para Excel.
- [x] Numeração automática por categoria.
- [x] Padronização dos status atuais.
- [ ] Validação final da apresentação do status em coluna única na versão 6.

## Próximas melhorias

1. **Concluir testes da versão 6**
   - Conferir a coluna Status no histórico.
   - Conferir a tela de atualização.
   - Conferir a exportação Excel.
   - Verificar se os eventos antigos e os dados existentes permanecem íntegros.

2. **Publicação segura do código**
   - Revisar o código antes de adicioná-lo ao repositório.
   - Confirmar que banco, backups, credenciais e dados pessoais estão excluídos.
   - Registrar instruções reproduzíveis de instalação.

3. **Qualidade e testes**
   - Criar testes automatizados para autenticação, permissões, abertura e atualização de chamados.
   - Testar migrações com cópias controladas de bancos de versões anteriores.
   - Testar concorrência e tratamento de erros.

4. **Operação e manutenção**
   - Implementar rotina de backup.
   - Documentar restauração.
   - Melhorar logs e mensagens de erro.
   - Avaliar trilha de auditoria com verificação de integridade.

5. **Evolução da arquitetura**
   - Avaliar PostgreSQL para múltiplos operadores e acesso centralizado.
   - Separar configuração e segredos do código.
   - Avaliar implantação em servidor e acesso autenticado pela rede.

6. **Melhorias funcionais**
   - Pesquisa e filtros avançados.
   - Indicadores operacionais.
   - Anexos e evidências por chamado.
   - Notificações e prazos de atendimento, se fizerem sentido para o uso.

## Critério de conclusão

Uma etapa só deve ser marcada como concluída após implementação e teste. Funcionalidades planejadas ou entregues para validação devem permanecer identificadas como pendentes.
