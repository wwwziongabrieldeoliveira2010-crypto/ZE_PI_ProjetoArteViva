# ZE_PI_ProjetoArteViva
Projeto para ser apresentado para o PI, com objetivo de se um sistema de Eventos Culturais.
Instalar Dependecias:dotnet add package Microsoft.EntityFrameworkCore --version 10.0.12
dotnet add package Microsoft.EntityFrameworkCore.Design --version 10.0.12
dotnet add package MySql.EntityFrameworkCore --version 10.0.12 Depois colocar a Ferramenta Global do EF:dotnet tool install --global dotnet-ef --version 10.0.12, caso ja estiver instalado, atualiza:dotnet tool update --global dotnet-ef --version 10.0.12. pacotes que não podem estar instalado e devem ser removidos:dotnet remove package Microsoft.EntityFrameworkCore.SqlServer
dotnet remove package System.Security.Cryptography.Pkcs
dotnet remove package System.Security.Cryptography.Xml
por fim:dotnet restore
dotnet build
dotnet ef database update
dotnet run

Nome da porta para entrar:http://localhost:5000
(para parar o servidor, pressione ctrl + c no terminal)

# Tecnologias
C# / .NET 10 (ASP.NET Core)
Entity Framework Core 10.0.12 (ORM)
MySQL (banco de dados) com o provedor MySql.EntityFrameworkCore
HTML, CSS (interface)

# Como usar o site
1. Página inicial
Ao acessar http://localhost:5000, você verá a página inicial do Arte Viva com a lista dos eventos culturais cadastrados.

2. Cadastrar um novo evento
Clique na opção de cadastrar / novo evento.
Preencha as informações do evento (nome, descrição, data, horário, local, categoria etc.).
Clique em Salvar.
O evento passa a aparecer na lista principal.

3. Consultar eventos
Na lista principal, veja todos os eventos cadastrados.
Clique em um evento para ver os detalhes completos.

4. Editar um evento
Localize o evento na lista.
Clique em Editar.
Altere os campos desejados.
Clique em Salvar para confirmar.

5. Excluir um evento
Localize o evento na lista.
Clique em Excluir.
Confirme a exclusão. ⚠️ Essa ação não pode ser desfeita.

# Autores: Zion Gabriel Cavalcante de Oliveira e Emanoel dos Santos Cardoso