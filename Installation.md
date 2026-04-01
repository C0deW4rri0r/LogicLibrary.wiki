# Installation

## Добавление источника GitHub Packages

```bash
dotnet nuget add source "https://nuget.pkg.github.com/C0deW4rri0r/index.json" --name github --username C0deW4rri0r --password ${{ secrets.PACKAGES_TOKEN }} --store-password-in-clear-text
```

## Установка пакета

```bash
dotnet add package Andrew.LogicLibrary
```

## Подключение в коде

```csharp
using LogicLibrary;
```
