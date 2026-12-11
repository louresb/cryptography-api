# CryptographyAPI

[![.NET Build](https://github.com/louresb/cryptography-api/actions/workflows/dotnet-build.yml/badge.svg)](https://github.com/louresb/cryptography-api/actions/workflows/dotnet-build.yml)
![Selo de status de desenvolvimento](https://img.shields.io/badge/Status-Completed-green)

Esta API é uma solução concluída para um [desafio público](https://github.com/backend-br/desafios) proposto pelo [Back-End Brasil](https://github.com/backend-br), o ponto de encontro oficial da comunidade brasileira de desenvolvedores back-end.

O projeto demonstra a criptografia transparente de propriedades sensíveis de entidades entre as camadas de aplicação e banco de dados. Os clientes trabalham com valores em texto simples, enquanto o Entity Framework Core persiste texto cifrado autenticado.

## Tecnologias

- C# e .NET 10
- ASP.NET Core Web API
- Entity Framework Core
- Criptografia autenticada AES-256-GCM
- Microsoft SQL Server
- MSTest e SQLite para verificação automatizada

## Desafio

O desafio é implementar criptografia em um serviço de forma transparente tanto para a camada de API quanto para a camada de serviço. Os campos sensíveis das entidades não devem ficar diretamente visíveis nas colunas do banco de dados, pois a criptografia e a descriptografia ocorrem durante a conversão para persistência.

A entidade de exemplo contém os seguintes campos:

| Campo | Tipo | Armazenamento |
| --- | --- | --- |
| `id` | `long` | Texto simples |
| `userDocument` | `string` | Criptografado |
| `creditCardToken` | `string` | Criptografado |
| `value` | `long` | Texto simples |

## Implementação

Os conversores de valor do Entity Framework Core aplicam criptografia e descriptografia sem expor operações criptográficas aos controllers ou aos clientes.

- O AES-256-GCM fornece confidencialidade e validação de integridade.
- Cada valor criptografado recebe um nonce gerado de forma criptograficamente aleatória.
- A chave de criptografia e a connection string do banco de dados permanecem fora do controle de versão.
- O texto cifrado versionado permite que o formato persistido evolua explicitamente.

## Capturas de tela

<div align="center">

### Cadastrar novo usuário via POST

![Post](https://github.com/louresb/CryptographyAPI/assets/103293696/3706150b-543a-4f6b-a391-8568c35e2672) ![Post 200](https://github.com/louresb/CryptographyAPI/assets/103293696/cc769d26-0c25-4492-a34b-56bbe15ec291)

### Campos sensíveis criptografados no banco de dados

![Banco de dados criptografado](https://github.com/louresb/CryptographyAPI/assets/103293696/15ad45a8-d973-4d09-bffb-ee509837dc69)

### Dados descriptografados de forma transparente pela API

![Get](https://github.com/louresb/CryptographyAPI/assets/103293696/803e27b3-a0b2-4f13-94aa-5d3e493ee74a)

</div>

## Executar localmente

Requisitos:

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- Microsoft SQL Server

Clone o repositório e configure os segredos locais a partir do diretório do projeto:

```powershell
$encryptionKey = [Convert]::ToBase64String(
    [Security.Cryptography.RandomNumberGenerator]::GetBytes(32)
)

dotnet user-secrets set "Encryption:Key" $encryptionKey
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<SQL Server connection string>"
```

Crie o banco de dados e inicie a API:

```powershell
dotnet ef database update
dotnet run
```

Abra a interface do Swagger usando a URL exibida no terminal.

Também é possível usar variáveis de ambiente com os nomes `Encryption__Key` e `ConnectionStrings__DefaultConnection`.

## Testes

A suíte de testes verifica ciclos completos de criptografia e descriptografia, a unicidade dos textos cifrados, a detecção de adulterações e a conversão transparente no banco de dados.

```powershell
dotnet test --configuration Release
```

## Licença

[Licença MIT](LICENSE) © [Bruno Loures](https://github.com/louresb)
