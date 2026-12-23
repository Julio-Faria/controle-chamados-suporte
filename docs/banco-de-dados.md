# Banco de dados

## Tecnologia escolhida

O projeto utiliza SQLite, um banco relacional embutido que armazena os dados em um arquivo local chamado `chamados.db`.

A escolha reduz a complexidade de implantação durante o desenvolvimento e permite que o aplicativo funcione sem manter um servidor de banco separado.

## Estruturas principais

### chamados

Armazena os dados principais de cada chamado, incluindo seu identificador interno, número legível, categoria e status atual, além dos demais campos do registro.

O número legível é gerado por categoria. O identificador interno continua sendo utilizado para relacionamentos no banco.

### usuarios

Armazena as contas utilizadas para autenticação e identificação dos operadores. Entre os campos implementados estão nome, login, hash da senha, salt, perfil, situação da conta e data de criação.

### atividades

Armazena os eventos associados aos chamados. A estrutura implementada contempla:

- Identificador da atividade.
- Identificador do chamado relacionado.
- Data e hora.
- Identificador do usuário, quando disponível.
- Nome do operador registrado no evento.
- Tipo de atividade.
- Descrição.
- Campos de apoio para registrar valor anterior e novo em alterações, incluindo mudanças de status.

A ordem de inserção dos eventos é utilizada para reconstruir a sequência cronológica.

## Relacionamentos

- Um chamado pode possuir várias atividades.
- Uma atividade pertence a um chamado.
- Uma atividade pode referenciar o usuário que a registrou.
- Um operador pode registrar atividades em vários chamados.

## Migração e preservação

A evolução do esquema incluiu a adição do número do chamado e a padronização dos status. A inicialização da aplicação executa a migração necessária para os chamados existentes.

A migração deve ser não destrutiva: não apagar tabelas, recriar o banco ou remover chamados antigos.

Chamados antigos podem não possuir atividades históricas completas. A aplicação não deve inventar eventos, horários ou operadores para preencher lacunas do passado.

## Integridade e histórico

A aplicação utiliza relacionamentos entre chamados e atividades e adicionou triggers para bloquear operações de atualização e exclusão da tabela de atividades realizadas pelo banco enquanto os triggers estiverem ativos.

Essa proteção é uma defesa adicional, não uma garantia absoluta de imutabilidade. Um usuário com controle do arquivo e do ambiente pode alterar o banco fora da aplicação.

## Backup

Antes de atualizar o aplicativo ou a estrutura do banco:

1. Encerrar o Streamlit.
2. Copiar `chamados.db` para um arquivo de backup fora do repositório.
3. Atualizar o código.
4. Iniciar o aplicativo e validar os registros existentes.

Os arquivos de banco e backup não devem ser versionados no GitHub público.
