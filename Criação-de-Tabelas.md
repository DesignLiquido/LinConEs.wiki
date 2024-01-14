O comando CRIAR TABELA no LinConEs é utilizado para criar uma nova tabela em um banco de dados. Abaixo está a sintaxe básica:

```
CRIAR TABELA nome_tabela (
    coluna1 tipo_dado restricao,
    coluna2 tipo_dado,
    coluna3 tipo_dado
);
```
Os parâmetros `coluna` especificam os nomes das colunas da tabela, enquanto `tipo_dado` especifica o tipo de dado que a coluna pode armazenar (ex: texto, inteiro, data, etc...).

O parâmetro `restricao` é opcional e pode ser introduzido quantas vezes for necessario para cada coluna, é utilizado para introduzir [restrições](https://github.com/DesignLiquido/LinConEs/wiki/Restrições) como chave primaria, chave estrangeira, auto incremento, etc...


## Exemplo do Comando Criar Tabela

Vamos criar uma tabela chamada "Pessoas" com cinco colunas: IDPessoa, Sobrenome, Nome, Endereço e Cidade.
```
CRIAR TABELA Pessoas (
    IDPessoa INTEIRO,
    Sobrenome TEXTO(255),
    Nome TEXTO(255),
    Endereco TEXTO(255),
    Cidade TEXTO(255)
);
```
No exemplo acima, a coluna IDPessoa é do tipo `INTEIRO`, enquanto Sobrenome, Nome, Endereco e Cidade são do tipo `TEXTO` com um comprimento máximo de 255 caracteres.

A tabela "Pessoas" recém-criada deve estar assim:

| IDPessoa | Sobrenome | Nome | Endereco | Cidade |
|----------|-----------|------|----------|--------|
|          |           |      |          |        |

## Criar Tabela Usando Outra Tabela

É possível criar uma cópia de uma tabela existente usando o CRIAR TABELA. A nova tabela terá as mesmas definições de colunas, e você pode escolher todas ou apenas algumas colunas específicas.

Se você criar uma nova tabela usando uma tabela existente, a nova tabela será preenchida com os valores existentes da tabela antiga. A sintaxe para se fazer isso é:

```
CRIAR TABELA nova_tabela_nome COMO
    SELECIONAR coluna1, coluna2,...
    DE tabela_existente_nome
    ONDE ...;
```
Um exemplo prático seria criar uma nova tabela chamada "TabelaTeste" como uma cópia da tabela "Clientes":
```
CRIAR TABELA TabelaTeste COMO
SELECIONAR nomedocliente, nomecontato
DE clientes;
```
Esta nova tabela vai conter as mesmas colunas e valores da tabela original.
