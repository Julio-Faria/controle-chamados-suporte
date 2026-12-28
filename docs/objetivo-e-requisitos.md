# Objetivo e requisitos

## Propósito

O Controle de Chamados de Suporte é uma aplicação para registrar solicitações, diagnósticos, procedimentos e soluções de suporte técnico. A intenção é manter uma base consultável de ocorrências e conhecimento operacional, reduzindo a perda de informações entre atendimentos.

O sistema não deve tratar o chamado como propriedade exclusiva de quem o abriu. A equipe precisa conseguir dar continuidade ao atendimento e registrar cada intervenção.

## Perfis

### Administrador
- Cadastrar usuários.
- Alterar nome de exibição, login e perfil.
- Ativar ou desativar contas.
- Redefinir senhas.

### Usuário
- Abrir chamados.
- Consultar chamados e seus históricos.
- Registrar diagnósticos e procedimentos.
- Alterar o status.
- Dar continuidade a chamados abertos por outros operadores.
- Finalizar chamados.

Ambos os perfis operacionais podem atuar nos chamados. A administração de contas é restrita ao administrador.

## Requisitos funcionais

1. Cada chamado deve possuir identificador e número legível.
2. O número do chamado deve ser gerado automaticamente de acordo com a categoria.
3. O chamado deve manter um status atual padronizado.
4. A abertura deve registrar a descrição inicial e o operador autenticado.
5. Cada atividade posterior deve registrar data/hora, operador, tipo e descrição.
6. Qualquer operador ativo autorizado pode continuar um chamado.
7. As atividades anteriores devem permanecer disponíveis em ordem cronológica.
8. O histórico deve poder ser consultado e exportado para Excel.
9. O administrador deve conseguir gerenciar usuários.
10. A aplicação deve preservar os chamados já existentes durante as atualizações de estrutura.

## Categorias e numeração

| Categoria | Prefixo | Exemplo |
|---|---|---|
| Hardware | H | H01 |
| Software | SO | SO01 |
| Sistema | SI | SI01 |
| Rede / Conectividade | R | R01 |
| Acesso / Permissões | AP | AP01 |
| Impressora | I | I01 |
| Outros | O | O01 |

A numeração é sequencial dentro de cada categoria. O identificador interno do banco continua separado do número apresentado ao usuário.

## Status

- **Aberto:** chamado registrado e aguardando atendimento ou continuidade.
- **Em atendimento:** existe trabalho em andamento.
- **Finalizado:** atendimento concluído.

A mudança de status deve fazer parte do histórico, para que seja possível compreender a evolução do chamado.

## Exemplo de fluxo entre operadores

1. Operador A abre um chamado informando que o usuário não consegue acessar a internet.
2. Operador A registra que realizou um teste de ping sem resposta.
3. Operador B assume o atendimento e registra que foi ao local.
4. Operador B identifica um cabo desconectado, reconecta-o e registra o procedimento.
5. Operador B confirma o restabelecimento e finaliza o chamado.

O histórico deve preservar as duas participações, com os respectivos operadores e horários.

## Requisitos não funcionais e princípios

- Interface simples e acessível pelo navegador.
- Execução local no estágio inicial, com possibilidade de evolução para hospedagem centralizada.
- Persistência atual dos dados em PostgreSQL; SQLite foi utilizado no protótipo e na origem da migração.
- Senhas armazenadas como derivação criptográfica com salt, nunca em texto puro.
- Histórico preservado nas atualizações.
- Ausência de correções silenciosas ou exclusões de registros históricos.
- Separação entre o identificador técnico do banco e o número amigável do chamado.

## Fora do escopo inicial

Hospedagem em produção, integração com diretório corporativo, notificações, aplicação móvel, alta disponibilidade e auditoria formal inviolável não fazem parte da primeira entrega.
