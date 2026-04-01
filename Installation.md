# Installation

## Добавление источника GitHub Packages

```bash
dotnet nuget add source "https://nuget.pkg.github.com/YOUR_USERNAME/index.json" \
  --name github \
  --username YOUR_USERNAME \
  --password YOUR_TOKEN \
  --store-password-in-clear-text
```

## Установка пакета

```bash
dotnet add package Andrew.LogicLibrary
```

## Подключение в коде

```csharp
using LogicLibrary;
```
