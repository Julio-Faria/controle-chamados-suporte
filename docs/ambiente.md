# Ambiente de desenvolvimento

## Ambiente utilizado

| Componente | Versão / informação |
|---|---|
| Sistema operacional | Windows 11 |
| Python | 3.14.11 |
| pip | 26.3 |
| Git | 2.56.1 |
| Editor | Visual Studio Code |
| Interface web | Streamlit |
| Banco local | SQLite |
| Bibliotecas de dados e Excel | pandas e openpyxl |

As versões acima registram o ambiente de desenvolvimento observado durante a construção. As dependências Python são declaradas em `requirements.txt`; as versões não estão fixadas neste primeiro momento.

## Diretório de trabalho

O projeto foi desenvolvido localmente em:

`C:\Users\JULIO FARIA\Documents\controle-chamados`

O ambiente virtual foi criado dentro da pasta do projeto em `.venv`. Ele mantém as bibliotecas isoladas da instalação global do Python.

## Preparação do ambiente

No PowerShell, a partir da pasta do projeto:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install streamlit pandas openpyxl
```

### Para que servem os comandos

- `py -m venv .venv`: cria o ambiente virtual.
- `Activate.ps1`: ativa o ambiente virtual no terminal atual.
- `python -m pip install --upgrade pip`: atualiza o instalador dentro do ambiente ativo.
- `pip install ...`: instala as bibliotecas utilizadas pela aplicação.

## Inicialização

Com o ambiente virtual ativo:

```powershell
python -m streamlit run app.py
```

O Streamlit inicia um servidor local e disponibiliza a interface no navegador, normalmente em `http://localhost:8501`.

Para encerrar, volte ao terminal em que o servidor está executando e pressione `Ctrl+C`.

## Arquivos locais importantes

- `app.py`: código principal da aplicação.
- `chamados.db`: banco SQLite com os registros.
- `.venv/`: ambiente virtual Python.
- `requirements.txt`: dependências necessárias para instalação.

O banco e o ambiente virtual são específicos da máquina e não devem ser enviados ao repositório público.

## Cuidados antes de atualizar

1. Pare o Streamlit com `Ctrl+C`.
2. Faça uma cópia de segurança do banco SQLite.
3. Guarde uma cópia da versão anterior do código.
4. Substitua o código somente depois de conferir o arquivo recebido.
5. Inicie novamente a aplicação e teste as funções alteradas.

Nunca apague ou recrie o banco de dados para contornar um erro de atualização. As migrações devem preservar os registros existentes.
