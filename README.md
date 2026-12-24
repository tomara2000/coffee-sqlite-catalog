# База данных каталога кофе

Демонстрационная база SQLite для каталога кофе, корзины и оформления заказа. Содержит 6 сортов, 72 варианта по весу и помолу, остатки на двух складах и промокод COFFEE10.

## Как открыть

1. Установите [DB Browser for SQLite](https://sqlitebrowser.org/).
2. Нажмите **Open Database** и выберите `coffee.sqlite`.
3. Во вкладке **Browse Data** просматривайте таблицы. Во вкладке **Execute SQL** выполняйте запросы.

В Visual Studio Code можно установить расширение SQLite Viewer и открыть файл через контекстное меню. В Visual Studio можно подключить файл к приложению через пакет Microsoft.Data.Sqlite.

## Подключение к проекту C# в Visual Studio

1. Скопируйте `coffee.sqlite` в папку проекта.
2. Установите NuGet-пакет `Microsoft.Data.Sqlite` через Manage NuGet Packages или выполните в терминале проекта:

```powershell
dotnet add package Microsoft.Data.Sqlite
```

3. В свойствах файла базы установите **Copy to Output Directory → Copy if newer**. Для SDK-проекта можно добавить в файл .csproj

```xml
<ItemGroup>
  <None Update="coffee.sqlite" CopyToOutputDirectory="PreserveNewest" />
</ItemGroup>
```

4. Пример чтения каталога

```csharp
using Microsoft.Data.Sqlite;

var path = Path.Combine(AppContext.BaseDirectory, "coffee.sqlite");
using var connection = new SqliteConnection($"Data Source={path}");
connection.Open();
using var pragma = connection.CreateCommand();
pragma.CommandText = "PRAGMA foreign_keys = ON";
pragma.ExecuteNonQuery();

using var command = connection.CreateCommand();
command.CommandText = "SELECT id, name FROM coffees ORDER BY name";
using var reader = command.ExecuteReader();
while (reader.Read())
    Console.WriteLine($"{reader.GetInt64(0)}: {reader.GetString(1)}");
```

Для веб-приложения храните рабочую копию базы в доступной серверу папке с правом записи. Не размещайте файл в публичной статической папке. Включайте внешние ключи для каждого соединения SQLite.

## Структура

- `coffees`, `countries`, `tags`, `coffee_tags` — каталог и фильтры.
- `weights`, `grinds`, `variants` — вес, помол, цена и скидка.
- `warehouses`, `inventory` — склады и остатки.
- `customers`, `carts`, `cart_items` — покупатели и корзины.
- `favorites`, `comparisons` — избранное и сравнение.
- `orders`, `order_items`, `order_shipments` — заказы, позиции и отправления.
- `promo_codes`, `gifts`, `cart_gifts` — промокоды и подарки.

Денежные суммы хранятся в рублях в полях с суффиксом _rubles (например, 535.00 или 481.50). Промокод COFFEE10 задаёт демонстрационную скидку 10%. Проверку остатков, расчёт итогов и создание заказа следует реализовать в серверной логике в транзакции. База содержит структуру и примеры данных, API и интерфейс подключаются отдельно.

## Пример SQL

```sql
SELECT c.name, w.grams, g.name AS grind,
       v.price_rubles AS price_rub,
       v.discount_percent, s.name AS warehouse, i.quantity
FROM coffees c
JOIN variants v ON v.coffee_id = c.id
JOIN weights w ON w.id = v.weight_id
JOIN grinds g ON g.id = v.grind_id
JOIN inventory i ON i.variant_id = v.id
JOIN warehouses s ON s.id = i.warehouse_id
WHERE c.id = 1;
```

