<h1 align="center">🧱 SOLID принципи</h1>

<p align="center"><em>Основополагащи принципи в обектно-ориентираното програмиране, които правят кода по-гъвкав, поддържаем и мащабируем.</em></p>

---

## 📘 Какво е SOLID?

**SOLID** е акроним, съставен от пет принципа за писане на добре структуриран и устойчив код. Те помагат за избягване на чупливи зависимости и подобряват четимостта и повторната използваемост на кода.

---

### 🟠 **S – Single Responsibility Principle**

> **„Един клас трябва да има само една причина да бъде променян.“**

✔️ Всеки клас или модул трябва да изпълнява **само една отговорност**.

#### ✅ Пример:
```csharp
public class ReportGenerator
{
    public void Generate() { ... }
}

public class ReportPrinter
{
    public void Print() { ... }
}
```

### 🔵 **O – Open/Closed Principle**
> **„Софтуерните елементи трябва да са отворени за разширяване, но затворени за промяна.“**

✔️ Позволи добавяне на нова функционалност, **без да се променя съществуващия код.**

#### ✅ Пример:
```csharp
public interface IShape
{
    double Area();
}

public class Circle : IShape { ... }
public class Square : IShape { ... }
```


### 🟣 **L – Liskov Substitution Principle**
> **„Обектите от подкласовете трябва да могат да заместят обектите от базовия клас без проблеми.“**

✔️ Наследниците не трябва да **нарушават очакваното поведение.**

❌ Лош пример:
```csharp
class Bird { public virtual void Fly() { } }
class Ostrich : Bird { public override void Fly() => throw new Exception(); }
```



### 🟢 **I – Interface Segregation Principle**
> **„По-добре е да имаш много малки интерфейси, отколкото един голям.“**

✔️ Клиентите не трябва да бъдат принудени да имплементират ненужни методи.

✅ Пример:
```csharp
interface IReadable { void Read(); }
interface IWritable { void Write(); }
```

### 🔴 **D – Dependency Inversion Principle**
> **„Модулите от високо ниво не трябва да зависят от тези от ниско ниво.“**

✔️ Използвай абстракции, а не конкретни реализации. Използвай **dependency injection.**

✅ Пример:
```csharp
public interface IMessageSender
{
    void Send(string message);
}

public class EmailSender : IMessageSender { ... }

public class NotificationService
{
    private readonly IMessageSender sender;

    public NotificationService(IMessageSender sender)
    {
        this.sender = sender;
    }

    public void Notify(string message)
    {
        sender.Send(message);
    }
}
```

<p align="center"> 🧠 <em>Следването на SOLID принципите води до по-гъвкав, устойчив и професионален код.</em> </p>

---

<p align="center">
  Изготвено с ❤️ от <strong>Беатрис Крумова</strong><br>
  📚 ЮЗУ "Неофит Рилски" &nbsp;·&nbsp; 2025<br>
  🔗 <a href="https://github.com/beatriskr/dotnet-portfolio">Виж моите проекти в GitHub</a>
</p>
