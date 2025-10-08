# Todo.Core Library

Простая библиотека для управления списком задач с поддержкой JSON-персистенции.

## Установка

### Подключение через NuGet

1. Добавьте источник пакетов в Visual Studio:
   - Tools → NuGet Package Manager → Package Manager Settings
   - Package Sources → Add
   - Name: GitHub - Attys192
   - Source: https://nuget.pkg.github.com/Attys192/index.json

2. Установите пакет:
   dotnet add package Todo.Core --version 0.1.0

## Использование

using Todo.Core;

// Создание списка задач
var todoList = new TodoList();

// Добавление задач
todoList.Add("Купить молоко");
todoList.Add("Прочитать книгу");

// Отметка выполнения
var task = todoList.Items.First();
task.MarkDone();

// Поиск задач
var found = todoList.Find("молоко");

// Сохранение в файл
todoList.Save("tasks.json");

// Загрузка из файла
var newList = new TodoList();
newList.Load("tasks.json");

## Разработка

### Требования
- .NET 8.0 SDK
- Visual Studio 2022 или VS Code

### Сборка и тестирование
dotnet build
dotnet test

## CI/CD

Библиотека автоматически собирается и публикуется в GitHub Packages при пуше в main ветку.