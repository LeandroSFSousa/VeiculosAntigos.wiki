# **Welcome to the VeiculosAntigos wiki!**

### 1. Script criar schema banco de dados Sql Server
    "\DatabaseScript\Create Schema Database.sql"

### 2. Projetos Web a serem executados
    1. "VeiculosAntigos.WebApi"
    2. "VeiculosAntigos.WebSite"

### 3. Verificar as strings de conexão com BD no arquivo web.config do projeto WebApi.
   Ex:
   <add name="VeiculosAntigosEFModel" connectionString="Data Source=localhost;Initial Catalog=VeiculosAntigosDb;Integrated Security=True;" providerName="System.Data.SqlClient" />


### 4. Verificar no web.config do WebSite a chave BaseAddressApi. Armazena o endereço do serviço RESTFul.
    Ex:
       <add key="BaseAddressApi" value="http://localhost:7353/" />