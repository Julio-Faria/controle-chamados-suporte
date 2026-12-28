# Banco de dados

## Tecnologia atual

A versão 1.0.0 utiliza **PostgreSQL 17.12** como banco relacional. Durante as primeiras etapas do projeto foi utilizado SQLite, adequado ao protótipo local. A evolução para PostgreSQL prepara a aplicação para acesso concorrente e futura centralização do serviço de dados.

O banco de aplicação utilizado no ambiente de desenvolvimento chama-se `controle_chamados`. O acesso é realizado por meio do driver `psycopg`.

## Estruturas principais

### chamados

Armazena os dados de cada chamado, incluindo identificador interno, número legível, categoria, solicitante, unidade, contato, prioridade, descrição, diagnóstico, resolução e status.

O número legível é sequencial por categoria. O identificador interno é utilizado nos relacionamentos.

### usuarios

Armazena as contas de acesso, informações de identificação, perfil, situação da conta e dados derivados para autenticação. O administrador pode cadastrar, editar, ativar, desativar e redefinir a senha de usuários.

A desativação impede novo acesso pela aplicação e preserva os registros históricos associados ao usuário.

### atividades

Armazena os eventos relacionados aos chamados, incluindo data/hora, operador, tipo e descrição da atividade, além das informações de mudança de status disponíveis.

Um chamado pode possuir várias atividades. Diferentes operadores podem registrar intervenções no mesmo chamado, preservando a identificação de cada ação.

## Migração SQLite → PostgreSQL

A migração inicial foi executada a partir do banco SQLite local para o banco PostgreSQL. Antes da transferência, foram verificadas a integridade do SQLite e suas chaves estrangeiras.

Resultado validado após a migração:

| Tabela | Registros transferidos |
|---|---:|
| chamados | 12 |
| usuarios | 2 |
| atividades | 26 |
| **Total** | **40** |

As contagens foram conferidas no PostgreSQL e as sequências dos identificadores foram ajustadas após a carga. A migração foi concluída com sucesso. **Não executar novamente o script de migração como se fosse uma carga inicial**, pois a migração já foi realizada.

O banco SQLite original foi preservado localmente. Nenhum arquivo de banco ou backup deve ser publicado no repositório.

## Integridade e proteção do histórico

Foram criados índices para apoiar consultas por número de chamado e relacionamento das atividades. Também foram criados triggers no PostgreSQL para impedir operações de UPDATE e DELETE na tabela de atividades pelo caminho normal de acesso ao banco.

Esses mecanismos reforçam a preservação do histórico, mas não tornam o banco inviolável. Uma conta administrativa ou um usuário com privilégios suficientes pode alterar a estrutura, desabilitar mecanismos ou modificar os dados.

## Configuração

Os parâmetros de conexão são carregados por variáveis de ambiente definidas no arquivo `.env` local. Esse arquivo contém segredo e deve permanecer fora do GitHub. A documentação não deve conter senha real, endereço privado ou credenciais.

## Backup e recuperação

Antes de mudanças de esquema, atualizações ou operações administrativas:

1. Garantir que a aplicação não esteja gravando dados.
2. Realizar backup consistente do PostgreSQL.
3. Guardar o backup fora do repositório e com acesso restrito.
4. Executar a alteração planejada.
5. Validar contagens, relacionamentos e funcionamento da aplicação.
6. Testar periodicamente a restauração em ambiente separado.

O backup do SQLite original também deve ser preservado enquanto for necessário como fonte histórica da migração.
