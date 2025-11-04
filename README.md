# ScreenSound API

API REST desenvolvida em C# (.NET 8) para gerenciamento de artistas, músicas e gêneros musicais.

## 📋 Sobre o Projeto

Esta API permite gerenciar um catálogo musical com três entidades principais:
- **Artistas**: Informações sobre artistas musicais
- **Músicas**: Músicas associadas a artistas e gêneros
- **Gêneros**: Gêneros musicais que podem ser associados às músicas

## 🛠️ Tecnologias Utilizadas

- **.NET 8.0**
- **ASP.NET Core** (Minimal APIs)
- **Entity Framework Core 9.0**
- **SQL Server** (LocalDB)
- **Swagger/OpenAPI** (Documentação da API)

## 📁 Estrutura do Projeto

O projeto está organizado em três camadas:

```
ScreenSound.API/              # API principal com endpoints
├── Endpoints/                # Endpoints da API
├── Requests/                 # Modelos de requisição
├── Response/                 # Modelos de resposta
└── Properties/               # Configurações de inicialização

ScreenSound.Shared.Dados/     # Camada de acesso a dados
├── Banco/                    # Contexto do Entity Framework
└── Migrations/               # Migrações do banco de dados

ScreenSound.Shared.Modelos/   # Modelos de domínio
└── Modelos/                  # Entidades do sistema
```

## 🚀 Como Executar

### Pré-requisitos

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server LocalDB (incluído no Visual Studio)

### Configuração

1. Clone o repositório:
```bash
git clone <url-do-repositorio>
cd 3506-csharpWeb-screensound-curso1-main
```

2. Configure a string de conexão:
   - Copie o arquivo `appsettings.Development.example.json` para `appsettings.Development.json`
   - Ajuste a string de conexão conforme necessário:
```json
{
  "ConnectionStrings": {
    "ScreenSoundDB": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=ScreenSoundV0;Integrated Security=True;..."
  }
}
```

3. Execute as migrações do banco de dados:
```bash
cd ScreenSound.API
dotnet ef database update --project ../ScreenSound.Shared.Dados
```

4. Execute a aplicação:
```bash
dotnet run
```

5. Acesse a documentação Swagger em:
   - HTTP: `http://localhost:5056/swagger`
   - HTTPS: `https://localhost:7213/swagger`

## 📡 Endpoints da API

### Artistas

- `GET /Artistas` - Lista todos os artistas
- `GET /Artistas/{nome}` - Busca artista por nome
- `POST /Artistas` - Cria um novo artista
- `PUT /Artistas` - Atualiza um artista existente
- `DELETE /Artistas/{id}` - Remove um artista

### Músicas

- `GET /Musicas` - Lista todas as músicas
- `GET /Musicas/{nome}` - Busca música por nome
- `POST /Musicas` - Cria uma nova música
- `PUT /Musicas` - Atualiza uma música existente
- `DELETE /Musicas/{id}` - Remove uma música

### Gêneros

- `GET /Generos` - Lista todos os gêneros
- `GET /Generos/{nome}` - Busca gênero por nome
- `POST /Generos` - Cria um novo gênero
- `DELETE /Generos/{id}` - Remove um gênero

## 🔒 Segurança

- O arquivo `appsettings.Development.json` está configurado no `.gitignore` para evitar o commit de informações sensíveis
- Use o arquivo `appsettings.Development.example.json` como referência para configurar seu ambiente local

## 📝 Licença

Este projeto foi desenvolvido como parte de um curso de C#.

## 👤 Autor - Gabriel Antonio Lopes de Souza

Desenvolvido como projeto de estudo.

