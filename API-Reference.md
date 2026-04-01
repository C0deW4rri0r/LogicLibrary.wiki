# API Reference

## LogicOperations

### And(bool a, bool b)

Выполняет логическую операцию AND.

**Параметры:**

* a — первый операнд
* b — второй операнд

**Возвращает:**

* true, если оба значения true

**Пример:**

```csharp
LogicOperations.And(true, false); // false
```

---

### Evaluate(string expression)

Вычисляет логическое выражение в формате строки.

**Формат:**

```
"true AND false"
```

**Параметры:**

* expression — строка выражения

**Исключения:**

* ArgumentException — если строка пустая или имеет неверный формат

**Пример:**

```csharp
LogicOperations.Evaluate("true OR false"); // true
```
