## Home

O LinConEs oferece uma alternativa em português para a Linguagem de Consulta Estruturada (SQL), permitindo que os usuários realizem consultas em bancos de dados sem a necessidade de aprender inglês. Inspirado na ideia de tornar a tecnologia mais acessível, o LinConEs visa facilitar a criação de consultas para aqueles que estão mais confortáveis com o português.

### **Exemplo de consulta LinConEs:**

```
SELECIONAR nome, sobrenome
DE tabela_usuarios
ONDE idade > 25
```

## Instruções de Instalação:

Para utilizar o LinConEs em seu computador, é necessário ter o Node.js instalado. Caso não tenha o Node.js, você pode baixá-lo em nodejs.org. Em seguida, deve ser instalado a versão correspondente ao banco de dados sendo utilizado.
Atualmente o LinConEs possui as suporte ao MySQL e PostgreSQL, que podem ser instaladas com os comandos abaixo

### **MySQL:**
```bash
npm install -g @designliquido/lincones-mysql
```
### **PostgreSQL:**
```bash
npm install -g @designliquido/lincones-postgresql
```
### **Execução:**

Para ambos os casos, adicione na raiz do seu projeto um arquivo com o nome .env com o seguinte conteúdo:
```
ENDERECO='localhost'
USUARIO='root'
SENHA='minhasenha#123'
NOME_BASE_DADOS='meu_banco_de_dados'
PORTA=5432 # Apenas para PostgreSQL, opcional. Se não definida, usa a porta padrão.
```
Utilize o comando correspondente (lincones-mysql ou lincones-postgresql) para iniciar.

Pressione Ctrl + c para sair do programa no console.
