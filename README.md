# CapriTech - Backend

Resumo

- Backend .NET composto por vários projetos em /src. A API principal está em [src/TCC.ProjetoCaprino.Api](src/TCC.ProjetoCaprino.Api/).
- Solução: [TCC-Backend.sln](TCC-Backend.sln)

Pré-requisitos

- .NET SDK (versão compatível com os .csproj do repositório).
- (Opcional) Visual Studio ou VS Code com C#.

Build e execução (linha de comando)

1. Restaurar pacotes:

```bash
dotnet restore
```

2. Build:

```bash
dotnet build
```

3. Rodar a API (recomendo apontar para o projeto da API):

```bash
dotnet run --project src/TCC.ProjetoCaprino.Api/TCC.ProjetoCaprino.Api.csproj
```

Executar via IDE

- Abra [TCC-Backend.sln](TCC-Backend.sln) no Visual Studio e inicie o projeto de inicialização em [src/TCC.ProjetoCaprino.Api](src/TCC.ProjetoCaprino.Api/).
- No VS Code, use o terminal para os comandos acima ou configure launch/tasks para debug.

Configuração antes de rodar

- Ajuste strings de conexão e variáveis em [src/TCC.ProjetoCaprino.Api/appsettings.Development.json](src/TCC.ProjetoCaprino.Api/appsettings.Development.json).
- Verifique portas/URLs no [`Program`](src/TCC.ProjetoCaprino.Api/Program.cs).
