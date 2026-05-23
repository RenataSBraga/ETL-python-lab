# Projeto ETL com Python


## Sobre o projeto

Projeto desenvolvido para praticar os conceitos de ETL (Extract, Transform e Load)
utilizando conceitos de Ciência de Dados e manipulação de dados com Python.

O objetivo principal do projeto é simular um fluxo de processamento de dados
bancários com informações fictícias de clientes.


## Funcionalidades

- Leitura de dados de clientes em arquivo XLSX/CSV
- Geração automática de limites de cartão
- Classificação de clientes por categoria:
  - Gold
  - Platinum
  - Black
- Geração de mensagens personalizadas
- Exportação dos dados processados para um novo arquivo XLSX


## Etapas do ETL

1. EXTRACT
Leitura dos dados utilizando Pandas através de arquivos XLSX/CSV.

2. TRANSFORM
Transformação dos dados com:
- Criação de limites automáticos
- Classificação de categoria bancária
- Geração de mensagens personalizadas

3. LOAD
Salvamento dos dados processados em um novo arquivo XLSX.

## Arquivos

- dados_usuarios.xlsx
- dados_usuarios_atualizados.xlsx

## Dados utilizados 

Os dados utilizados são fictícios e estão disponíveis na pasta `dados/dados_usuarios.xlsx`


## Tecnologias e Ferramentas Utilizadas

- Python
- Pandas
- Jupyter Notebook
- Visual Studio Code (VS Code)


## Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/RenataSBraga/ETL-python-lab.git
```

2. Instale as dependências:

```bash
pip install pandas notebook
```

3. Abra o projeto no Visual Studio Code (VS Code).

4. Execute o arquivo `etl_projeto.ipynb` utilizando o Jupyter Notebook.

5. Execute as células sequencialmente para realizar o processo ETL.


## Observação

As mensagens personalizadas foram geradas automaticamente através de regras
baseadas na categoria de cada cliente.