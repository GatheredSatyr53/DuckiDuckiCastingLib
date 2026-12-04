# DuckiDuckiCastingLib

Два генератора исходного кода для C# на базе Roslyn. `DuckCastGenerator` создаёт адаптеры для типов, члены которых подходят под интерфейс. `PocoGenerator` создаёт семейства классов по перечислению, базовому классу и заданным значениям.

## Установка

Для работы генераторов нужен Roslyn 4.14 или новее. Подойдёт, например, .NET SDK 10. Добавьте пакет в проект, где компилируются объявления с атрибутами генераторов.

```sh
dotnet add package DuckiDuckiCastingLib --source https://api.nuget.org/v3/index.json
```

В Visual Studio выберите источник **nuget.org** в **Manage NuGet Packages** и найдите пакет по имени. Для предварительных версий включите **Include prerelease** или добавьте `--prerelease` к команде CLI.

Пакет подключается как анализатор и работает во время компиляции. Оба генератора предоставляют атрибуты в пространстве имён `DuckiDuckiCastingLib.Annotations`.

## Duck casting

Пометьте интерфейс атрибутом `[SupportsDuckCast]`, объявите его как `partial` и вызовите сгенерированный метод `Cast` с аргументом конкретного типа.

```csharp
using System;
using DuckiDuckiCastingLib.Annotations;

IDuck duck = IDuck.Cast(new Robot());
Console.WriteLine(duck.Quack()); // Beep!

[SupportsDuckCast]
public partial interface IDuck
{
    string Quack();
}

public class Robot
{
    public string Quack() => "Beep!";
}
```

Адаптер перенаправляет вызовы к исходному объекту. Поддерживаются методы, свойства, индексаторы, события и закрытые обобщённые интерфейсы, например `IReader<int>`. Если объект уже реализует интерфейс, `Cast` возвращает его напрямую.

Новые адаптеры генерируются в сборке, где объявлен интерфейс. При вызове из другой сборки можно использовать адаптер, уже сгенерированный в сборке интерфейса. Если подходящего члена нет, генератор сообщает об этом при компиляции (`DUCK002`).

## Семейства POCO

Пометьте перечисление атрибутом `[PocoFamily]` и укажите абстрактный необобщённый базовый класс. Каждый элемент перечисления задаёт публичный `partial`-класс в пространстве имён перечисления. Атрибуты `PocoVariable` и `PocoValue` связывают члены базового класса со значениями для конкретного наследника.

```csharp
using System;
using DuckiDuckiCastingLib.Annotations;

Console.WriteLine(new ThermalStage().Caption); // Термоцикл
Console.WriteLine(new CombustionStage().Caption); // Горение

[PocoFamily(typeof(Stage))]
internal enum StageFamily
{
    [PocoValue("caption", "Термоцикл")]
    ThermalStage,

    [PocoValue("caption", "Горение")]
    CombustionStage
}

public abstract class Stage
{
    [PocoVariable("caption")]
    public abstract string Caption { get; }
}
```

Значения можно привязывать к абстрактным или виртуальным свойствам только с `get` и методам без параметров. Без значения реализация остаётся за базовым классом или за написанной вручную частью `partial`-класса. Если остаются нереализованные абстрактные члены, генератор объявляет класс абстрактным.

`PocoBase` позволяет выбрать обобщённую базу и передать сгенерированный тип первым аргументом. `PocoInterface` добавляет интерфейсы семейству. Для генерации статических абстрактных свойств интерфейса нужны C# 11 и поддерживающая их целевая платформа, например .NET 7 или новее. `PocoPrototype` позволяет переносить константы и подставлять значения в строковые шаблоны. Ошибки спецификации POCO выдаются как `POCO001`.

[Исходный код и примеры на GitHub](https://github.com/GatheredSatyr53/DuckiDuckiCastingLib)
