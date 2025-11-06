# ACCOR SFTP Transfer Tool

Ferramenta para conversão de arquivos Excel para CSV e transferência de arquivos via SFTP para o servidor Accor.

## Pré-requisitos

- Python 3.x
- Bibliotecas necessárias:
  ```bash
  pip install paramiko pandas python-dotenv openpyxl
  ```
  ou baixe diretamente pelo requirements:
  ```bash
  pip install -r requirements.txt
  ```

## Configuração

1. Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis:

   ```
   SFTP_HOST=seu_host
   SFTP_PORT=22
   SFTP_USERNAME=seu_usuario
   PRIVATE_KEY_PATH=/caminho/para/sua/chave/privada
   ```

2. Certifique-se de que sua chave privada SSH está configurada corretamente.

## Estrutura de Diretórios

O projeto cria automaticamente as seguintes pastas:

- `to_convert/` - Para colocar arquivos Excel (.xlsx, .xls) que serão convertidos
- `out/` - Arquivos CSV prontos para envio ao servidor
- `in/` - Arquivos baixados do servidor Accor

## Passo a Passo de Uso

### 1. Conversão de Excel para CSV

1. Coloque o arquivo `.xlsx` ou `.xls` na pasta `to_convert/`
2. Execute o script:
   ```bash
   python main.py
   ```
3. Selecione a opção **4** (Only convert Excel files to CSV)
4. O arquivo CSV será gerado na pasta `out/` com separador de ponto e vírgula (;)

### 2. Envio do Arquivo para o Servidor Accor

1. Verifique se o arquivo CSV está na pasta `out/`
2. Execute o script novamente:
   ```bash
   python main.py
   ```
3. Selecione a opção **2** (Transfer files - upload and download)
   - Esta opção irá:
     - Enviar todos os arquivos da pasta `out/` para o diretório `IN` do servidor
     - Baixar arquivos do diretório `OUT` do servidor para a pasta `in/` local

### Opções do Menu

Ao executar o script, você terá as seguintes opções:

1. **List remote directories contents** - Lista os arquivos nos diretórios IN e OUT do servidor
2. **Transfer files (upload and download)** - Envia arquivos para o servidor e baixa arquivos dele
3. **Perform both operations** - Executa transferências e lista os diretórios
4. **Only convert Excel files to CSV** - Apenas converte arquivos Excel sem conectar ao servidor

## Logs

Todas as operações são registradas em:

- Console (saída padrão)
- Arquivo `accor_sftp_transfer.log`

## Fluxo Completo Recomendado

```
1. Colocar arquivo.xlsx em to_convert/
   ↓
2. Rodar main.py → Opção 4 (converter)
   ↓
3. Arquivo.csv gerado em out/
   ↓
4. Rodar main.py → Opção 2 (transferir)
   ↓
5. Arquivo enviado para servidor Accor
```

## Observações

- Os arquivos originais em `to_convert/` não são deletados automaticamente após conversão
- Os arquivos em `out/` não são deletados automaticamente após upload
- Os arquivos baixados ficam salvos em `in/`
- Para limpar as pastas manualmente, use os comandos apropriados do sistema operacional

## Troubleshooting

- **Erro de conexão SFTP**: Verifique as credenciais no arquivo `.env` e a conectividade com o servidor
- **Erro ao converter Excel**: Certifique-se de que o arquivo não está corrompido e está em formato válido (.xlsx ou .xls)
- **Chave privada não encontrada**: Verifique o caminho em `PRIVATE_KEY_PATH` no arquivo `.env`
