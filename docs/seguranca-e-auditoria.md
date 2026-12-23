# Segurança e auditoria

## Autenticação

A aplicação implementa autenticação com login e senha e diferencia os perfis Administrador e Usuário.

As senhas são processadas com PBKDF2-HMAC-SHA256, salt aleatório por usuário e 310.000 iterações. O banco armazena o resultado derivado e o salt, não a senha em texto puro.

A aplicação também verifica a situação da conta para impedir que usuários desativados continuem utilizando a sessão normalmente.

## Administração de contas

O administrador pode:

- Criar usuários.
- Alterar nome de exibição.
- Alterar login.
- Alterar perfil.
- Ativar ou desativar usuários.
- Redefinir senha.

Os usuários comuns podem atuar nos chamados, mas não administrar contas.

## Rastreabilidade operacional

Cada atividade registrada no aplicativo contém informações para identificar a ação:

- Operador.
- Data e hora.
- Tipo de atividade.
- Descrição.
- Chamado relacionado.

A mudança de status também é registrada como evento, permitindo acompanhar a evolução do atendimento.

O modelo permite que diferentes operadores trabalhem no mesmo chamado sem perder a identificação de quem realizou cada intervenção.

## Proteção do histórico

Foram criados triggers SQLite para bloquear operações de UPDATE e DELETE sobre os registros da tabela de atividades no funcionamento normal do banco.

Isso ajuda a evitar alterações acidentais ou feitas pelos fluxos comuns da aplicação. Entretanto, não torna o histórico inviolável.

## Limites importantes

Este projeto está em estágio de portfólio e desenvolvimento. Não deve ser apresentado como solução de auditoria formal ou sistema corporativo endurecido.

Quem possuir acesso suficiente ao computador e ao arquivo SQLite poderá substituir, copiar ou modificar o banco por ferramentas externas, remover triggers ou alterar o código da aplicação.

Também não há, até o momento, evidência de armazenamento externo imutável, assinatura criptográfica de eventos, segregação de privilégios no sistema operacional, monitoramento centralizado ou processo formal de retenção.

## Melhorias de segurança planejadas

- Restringir permissões de leitura e escrita do arquivo do banco.
- Criar rotina de backup automatizada e testar restauração.
- Avaliar encadeamento criptográfico dos eventos para detectar alterações.
- Registrar eventos de autenticação e administração.
- Avaliar migração para PostgreSQL quando houver necessidade de acesso simultâneo e administração centralizada.
- Definir política de retenção e proteção dos backups.

## Proteção do repositório público

Não devem ser publicados:

- `chamados.db` ou qualquer cópia de backup.
- Senhas, hashes e salts provenientes de contas reais.
- Dados pessoais de usuários ou solicitantes.
- Arquivos `.env` ou tokens.
- Logs com dados sensíveis.
- Endereços privados, credenciais ou detalhes de acesso à infraestrutura pessoal.

Os exemplos da documentação devem utilizar dados fictícios.
