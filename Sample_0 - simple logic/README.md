# Sample 0 — Simple Logic

## 1. Описание проекта

Консольное приложение на C#, реализующее простого Telegram-бота с использованием библиотеки `Telegram.Bot`.

Программа демонстрирует базовые механизмы взаимодействия с Telegram Bot API:

- Подключение к Telegram Bot API с использованием токена.
- Получение информации о боте.
- Получение и обработка входящих обновлений (Updates).
- Обработка текстовых сообщений.
- Обработка команд пользователя.
- Создание и отправка Inline Keyboard.
- Создание и отправка Reply Keyboard.
- Обработка нажатий на Inline Keyboard.
- Отправка сообщений пользователю.
- Обработка ошибок Telegram API.
- Управление запуском и завершением приложения через консоль.

## 2. Технологический стек

| Технология | Назначение |
|---|---|
| C# | Язык программирования |
| .NET 9 | Платформа выполнения приложения |
| Console Application | Тип приложения |
| Telegram.Bot 22.4.3 | Взаимодействие с Telegram Bot API |
| System.Configuration.ConfigurationManager 9.0.2 | Чтение конфигурации приложения |

## 3. Структура проекта

```text
TelegramChatBot/
│
├── Program.cs
│
├── Utils/
│   ├── ConsoleHelper.cs
│   └── ConsoleCommands.cs
│
├── App.config
│
└── TelegramChatBot.csproj
```

### Program.cs

Основной класс программы. Содержит логику запуска бота, получения и обработки обновлений, обработки сообщений, команд и нажатий на кнопки.

Основные методы:

- `Main()` — запуск приложения и подключение к Telegram.
- `UpdateHandler()` — обработка входящих обновлений.
- `MessageHandler()` — обработка сообщений пользователя.
- `CallbackQueryHandler()` — обработка нажатий Inline Keyboard.
- `ErrorHandler()` — обработка ошибок.
- `CreateBotCommands()` — регистрация команд бота.
- `Exiting()` — завершение приложения.

### Utils/ConsoleHelper.cs

Вспомогательный класс для работы с консолью.

Методы:

- `EnterForContinued()` — ожидание нажатия Enter.
- `IsExit()` — проверка команды завершения приложения.

### Utils/ConsoleCommands.cs

Класс хранения и проверки консольных команд.

Содержит:

- `COMMANDS` — словарь зарегистрированных команд.
- `CheckCommand()` — проверка соответствия введённого значения зарегистрированной команде.

### App.config

Файл конфигурации приложения. Используется для хранения токена Telegram-бота.

### TelegramChatBot.csproj

Файл проекта. Содержит информацию о целевой платформе и подключённых NuGet-пакетах.

---

## 4. Реализованный функционал

### 4.1. Подключение к Telegram Bot API

Для взаимодействия с Telegram используется класс `TelegramBotClient` из библиотеки `Telegram.Bot`.

Создание клиента:

```csharp
string token = ConfigurationManager
    .ConnectionStrings["TelegramBotToken"]
    .ConnectionString;

_botClient = new(token);
```

Токен извлекается из файла `App.config`.

Пример конфигурации:

```xml
<configuration>
    <connectionStrings>
        <add name="TelegramBotToken"
             providerName="Telegram.Bot.TelegramBotClient"
             connectionString="your_token_string"/>
    </connectionStrings>
</configuration>
```

**Принцип работы:**

1. Создаётся Telegram-бот через BotFather.
2. Полученный токен добавляется в `App.config`.
3. Программа считывает токен из конфигурации.
4. Создаётся экземпляр `TelegramBotClient`.
5. Клиент используется для отправки запросов к Telegram API.

Токен предоставляет доступ к управлению ботом. Его нельзя публиковать в открытом репозитории.

### 4.2. Получение информации о боте

Для проверки подключения используется метод `GetMe()`.

```csharp
var me = await _botClient.GetMe();

Console.WriteLine($"Бот {me.Username} запущен ...");
```

Метод возвращает информацию о текущем боте, включая его имя пользователя (`Username`).

**Применение:**

- Проверка доступности Telegram API.
- Получение информации о боте.
- Вывод имени бота при запуске приложения.

### 4.3. Получение входящих обновлений

Для получения сообщений и других событий используется механизм Long Polling.

Настройка получения обновлений:

```csharp
var receiverOptions = new ReceiverOptions
{
    AllowedUpdates = new[]
    {
        UpdateType.Message,
        UpdateType.CallbackQuery
    },
    DropPendingUpdates = true
};
```

Параметры:

| Параметр | Назначение |
|---|---|
| AllowedUpdates | Типы обновлений, которые необходимо получать |
| UpdateType.Message | Входящие сообщения |
| UpdateType.CallbackQuery | Нажатия на Inline Keyboard |
| DropPendingUpdates | Игнорирование накопившихся обновлений при запуске |

Запуск получения обновлений:

```csharp
var cts = new CancellationTokenSource();

_botClient.StartReceiving(
    UpdateHandler,
    ErrorHandler,
    receiverOptions,
    cts.Token
);
```

В метод `StartReceiving()` передаются:

1. `UpdateHandler` — обработчик входящих обновлений.
2. `ErrorHandler` — обработчик ошибок.
3. `receiverOptions` — настройки получения обновлений.
4. `cts.Token` — токен отмены операции.

**Принцип работы:**

1. Бот запускает получение обновлений от Telegram.
2. Telegram передаёт новые события.
3. Полученное событие передаётся в `UpdateHandler()`.
4. В зависимости от типа события вызывается соответствующий обработчик.

### 4.4. Обработка входящих обновлений

Метод `UpdateHandler()` определяет тип полученного обновления.

```csharp
private static async Task UpdateHandler(
    ITelegramBotClient client,
    Update update,
    CancellationToken token)
{
    try
    {
        switch (update.Type)
        {
            case UpdateType.Message:
                MessageHandler(update);
                break;

            case UpdateType.CallbackQuery:
                CallbackQueryHandler(update);
                break;
        }
    }
    catch (Exception ex)
    {
        throw new Exception(
            $"UpdateHandler(Exception): {ex.Message}"
        );
    }
}
```

Используется перечисление `UpdateType`.

Основные типы:

| Тип | Назначение |
|---|---|
| Message | Получение сообщения |
| CallbackQuery | Нажатие Inline-кнопки |

Таким образом, `UpdateHandler()` выступает маршрутизатором входящих событий.

В зависимости от типа обновления программа передаёт управление специализированному обработчику.

### 4.5. Обработка текстовых сообщений

Метод `MessageHandler()` отвечает за обработку сообщений пользователя.

Получение информации:

```csharp
Message? message = update.Message;
User? user = message?.From;

if (message == null)
{
    throw new Exception("OnMessage: message is null!");
}

Console.WriteLine(
    $"{user.FirstName} ({user.Id}) написал сообщение: {message.Text}"
);

var chat = message.Chat;
```

Основные свойства:

| Свойство | Назначение |
|---|---|
| Message | Полученное сообщение |
| Message.Text | Текст сообщения |
| Message.From | Информация об отправителе |
| User.FirstName | Имя пользователя |
| User.Id | Идентификатор пользователя |
| Message.Chat | Информация о чате |
| Message.Chat.Id | Идентификатор чата |
| Message.MessageId | Идентификатор сообщения |

Обработка типа сообщения:

```csharp
switch (message.Type)
{
    case MessageType.Text:
        // Обработка текстового сообщения
        break;

    default:
        await _botClient.SendMessage(
            chat.Id,
            "Нераспознанный ввод ..."
        );
        return;
}
```

В текущей реализации обрабатываются текстовые сообщения.

Для остальных типов сообщений предусмотрен ответ о нераспознанном вводе.

### 4.6. Обработка команд пользователя

Для обработки команд используется сравнение полученного текста с заданными значениями.

Команда `/start`:

```csharp
if (message.Text == "/start")
{
    await _botClient.SendMessage(
        chat.Id,
        "Выберите тип клавиатуру: \n" +
        "/inline\n" +
        "/reply\n"
    );

    return;
}
```

При получении команды бот отправляет пользователю список доступных команд.

Реализованные команды:

| Команда | Назначение |
|---|---|
| `/start` | Вывод списка доступных действий |
| `/inline` | Создание Inline Keyboard |
| `/reply` | Создание Reply Keyboard |

Для проверки команд используется обычное сравнение строк.

После выполнения команды применяется `return`, чтобы прекратить дальнейшую обработку текущего сообщения.

### 4.7. Создание Inline Keyboard

Inline Keyboard — клавиатура, которая отображается непосредственно под сообщением бота.

Создание клавиатуры:

```csharp
var inlineKeyboard = new InlineKeyboardMarkup(
    new List<InlineKeyboardButton[]>()
    {
        new InlineKeyboardButton[]
        {
            InlineKeyboardButton.WithUrl(
                "Кнопка №1: гиперссылка на сайт",
                "https://habr.com/"
            ),

            InlineKeyboardButton.WithCallbackData(
                "Кнопка №2: некоторое действие",
                "button_2"
            ),
        },

        new InlineKeyboardButton[]
        {
            InlineKeyboardButton.WithCallbackData(
                "Кнопка №3: пример текста",
                "button_3"
            ),

            InlineKeyboardButton.WithCallbackData(
                "Кнопка №4: пример полноэкранного текста",
                "button_4"
            ),
        },
    });
```

Отправка клавиатуры:

```csharp
await _botClient.SendMessage(
    chat.Id,
    "Выбрана inline клавиатура!",
    replyMarkup: inlineKeyboard
);
```

**Особенности реализации:**

`InlineKeyboardMarkup` — объект клавиатуры.

`InlineKeyboardButton` — отдельная кнопка.

`WithUrl()` — создание кнопки для перехода по ссылке.

`WithCallbackData()` — создание кнопки, передающей данные боту при нажатии.

Массив `InlineKeyboardButton[]` представляет один ряд кнопок.

Вложенные массивы позволяют создавать несколько рядов.

**Результат:** пользователь получает сообщение с четырьмя кнопками, расположенными в два ряда.

### 4.8. Создание Reply Keyboard

Reply Keyboard — клавиатура, которая заменяет стандартную экранную клавиатуру пользователя.

Создание клавиатуры:

```csharp
var replyKeyboard = new ReplyKeyboardMarkup(
    new List<KeyboardButton[]>()
    {
        new KeyboardButton[]
        {
            new KeyboardButton("/start"),
        },

        new KeyboardButton[]
        {
            new KeyboardButton("/inline"),
            new KeyboardButton("/reply")
        },

        new KeyboardButton[]
        {
            new KeyboardButton("Привет, чат-бот!"),
            new KeyboardButton("Пока, чат-бот!")
        }
    })
{
    ResizeKeyboard = true,
};
```

Отправка клавиатуры:

```csharp
await _botClient.SendMessage(
    chat.Id,
    "Выбрана reply клавиатура!",
    replyMarkup: replyKeyboard
);
```

**Особенности реализации:**

`ReplyKeyboardMarkup` — объект клавиатуры.

`KeyboardButton` — отдельная кнопка.

`ResizeKeyboard` — настройка автоматического изменения размера клавиатуры.

При нажатии на кнопку Reply Keyboard её текст отправляется боту как обычное текстовое сообщение.

В отличие от Inline Keyboard, здесь не используется `CallbackQuery`.

### 4.9. Обработка Reply Keyboard

Для обработки нажатий на Reply Keyboard используются обычные текстовые условия.

Приветствие:

```csharp
if (message.Text == "Привет, чат-бот!")
{
    await _botClient.SendMessage(
        chat.Id,
        $"Привет, {user.FirstName}!",
        replyParameters: message.MessageId
    );

    return;
}
```

Прощание:

```csharp
if (message.Text == "Пока, чат-бот!")
{
    await _botClient.SendMessage(
        chat.Id,
        $"До встречи, {user.FirstName}!",
        replyParameters: message.MessageId
    );

    return;
}
```

**Принцип работы:**

1. Пользователь нажимает кнопку.
2. Telegram отправляет текст кнопки как сообщение.
3. Бот получает сообщение через `MessageHandler()`.
4. Программа сравнивает текст с заданными значениями.
5. Формируется ответ с использованием имени пользователя.
6. Ответ отправляется в чат.

Параметр `replyParameters` позволяет отправить ответ с привязкой к исходному сообщению.

### 4.10. Обработка Inline Keyboard

В отличие от Reply Keyboard, нажатие Inline-кнопки формирует событие `CallbackQuery`.

Метод `CallbackQueryHandler()` получает информацию о нажатой кнопке:

```csharp
var callbackQuery = update.CallbackQuery;

var user = callbackQuery.From;
var chat = callbackQuery.Message.Chat;

Console.WriteLine(
    $"{user.Username} ({user.Id}) нажал кнопку: {callbackQuery.Data}"
);
```

Основные свойства:

| Свойство | Назначение |
|---|---|
| CallbackQuery.Id | Идентификатор события |
| CallbackQuery.From | Пользователь, нажавший кнопку |
| CallbackQuery.Message | Сообщение, содержащее клавиатуру |
| CallbackQuery.Data | Данные, переданные кнопкой |

Обработка нажатий:

```csharp
switch (callbackQuery.Data)
{
    case "button_2":
        await _botClient.AnswerCallbackQuery(
            callbackQuery.Id
        );

        await _botClient.SendMessage(
            chat.Id,
            $"Вы нажали на {callbackQuery.Data}"
        );
        break;

    case "button_3":
        await _botClient.AnswerCallbackQuery(
            callbackQuery.Id,
            "Пример возможного текста!"
        );

        await _botClient.SendMessage(
            chat.Id,
            $"Вы нажали на {callbackQuery.Data}"
        );
        break;

    case "button_4":
        await _botClient.AnswerCallbackQuery(
            callbackQuery.Id,
            "Пример полноэкранного текста!",
            showAlert: true
        );

        await _botClient.SendMessage(
            chat.Id,
            $"Вы нажали на {callbackQuery.Data}"
        );
        break;
}
```

**Особенности реализации:**

`AnswerCallbackQuery()` — подтверждение обработки нажатия кнопки.

Параметр `callbackQuery.Id` идентифицирует событие.

Дополнительные параметры позволяют показать пользователю уведомление.

`showAlert: true` — отображение уведомления в виде всплывающего окна.

После обработки нажатия программа дополнительно отправляет сообщение в чат.

Кнопка №1 использует `WithUrl()`, поэтому переход по ссылке не вызывает `CallbackQuery`.

### 4.11. Регистрация команд Telegram-бота

Для регистрации команд используется метод `CreateBotCommands()`.

```csharp
private static async Task CreateBotCommands()
{
    var bot_commands = new[]
    {
        new BotCommand
        {
            Command = "start",
            Description = "Начать"
        },

        new BotCommand
        {
            Command = "stop",
            Description = "Закончить"
        }
    };

    await _botClient.SetMyCommands(bot_commands);
}
```

`BotCommand` содержит:

- `Command` — название команды.
- `Description` — описание команды.

Метод `SetMyCommands()` передаёт список команд Telegram.

После регистрации команды отображаются в интерфейсе Telegram при взаимодействии с ботом.

В текущем проекте регистрация выполняется при запуске приложения:

```csharp
await CreateBotCommands();
```

Важно: команда `/stop` регистрируется в Telegram, но отдельная обработка этой команды в `MessageHandler()` не реализована.

### 4.12. Обработка ошибок

Для обработки ошибок получения обновлений используется метод `ErrorHandler()`.

```csharp
private static async Task ErrorHandler(
    ITelegramBotClient client,
    Exception exception,
    HandleErrorSource source,
    CancellationToken token)
{
    try
    {
        var errorMessage = exception switch
        {
            ApiRequestException apiRequestException
                => $"Telegram API Error:\n" +
                   $"[{apiRequestException.ErrorCode}]\n" +
                   $"{apiRequestException.Message}",

            _ => exception.ToString()
        };

        Console.WriteLine($"ErrorHandler: {errorMessage}");
    }
    catch (Exception ex)
    {
        throw new Exception(
            $"ErrorHandler(Exception): {ex.Message}"
        );
    }
}
```

Используется `switch expression` для определения типа исключения.

Если возникла ошибка Telegram API (`ApiRequestException`), выводятся:

- Код ошибки.
- Текст ошибки.

Для остальных исключений выводится полная информация через `ToString()`.

### 4.13. Завершение приложения через консоль

Для управления завершением приложения используются вспомогательные классы `ConsoleHelper` и `ConsoleCommands`.

Регистрация команды:

```csharp
public static Dictionary<int, string> COMMANDS =
    new Dictionary<int, string>()
    {
        [-1] = "stop",
    };
```

Проверка команды:

```csharp
public static bool CheckCommand(int key, string input)
{
    return COMMANDS[key] == input;
}
```

Получение пользовательского ввода:

```csharp
public static bool IsExit()
{
    string command = ConsoleCommands.COMMANDS[-1];

    Console.WriteLine($"Для выхода введите: {command}");

    string input = Console.ReadLine();

    return ConsoleCommands.CheckCommand(-1, input);
}
```

В `Main()` используется цикл:

```csharp
while (!ConsoleHelper.IsExit()) ;

Exiting();
```

**Принцип работы:**

1. Программа выводит команду `stop`.
2. Ожидает ввод пользователя в консоли.
3. Сравнивает введённую строку с зарегистрированной командой.
4. При вводе `stop` цикл завершается.
5. Вызывается метод `Exiting()`.

Метод `Exiting()` выводит сообщения о завершении приложения.

---

## 5. Основные классы и методы Telegram.Bot

| Класс / метод | Назначение |
|---|---|
| TelegramBotClient | Клиент для работы с Telegram API |
| GetMe() | Получение информации о боте |
| StartReceiving() | Запуск получения обновлений |
| ReceiverOptions | Настройка получения обновлений |
| Update | Объект входящего обновления |
| Message | Объект сообщения |
| User | Информация о пользователе |
| InlineKeyboardMarkup | Inline-клавиатура |
| InlineKeyboardButton | Кнопка Inline-клавиатуры |
| ReplyKeyboardMarkup | Reply-клавиатура |
| KeyboardButton | Кнопка Reply-клавиатуры |
| AnswerCallbackQuery() | Подтверждение нажатия Inline-кнопки |
| SendMessage() | Отправка сообщения |
| SetMyCommands() | Регистрация команд бота |
| ApiRequestException | Исключение Telegram API |

## 6. Последовательность работы программы

1. Чтение токена из `App.config`.
2. Создание экземпляра `TelegramBotClient`.
3. Получение информации о боте через `GetMe()`.
4. Настройка параметров получения обновлений.
5. Регистрация команд Telegram-бота.
6. Запуск механизма Long Polling через `StartReceiving()`.
7. Получение сообщений и нажатий кнопок.
8. Определение типа обновления в `UpdateHandler()`.
9. Передача события соответствующему обработчику.
10. Выполнение необходимой логики и отправка ответа пользователю.
11. Ожидание команды `stop` в консоли.
12. Завершение приложения.

## 7. Практическое повторение

Для самостоятельного повторения проекта рекомендуется придерживаться следующей последовательности.

**Этап 1. Создание проекта**

- Создать Console Application на .NET 9.
- Подключить NuGet-пакет `Telegram.Bot` версии 22.4.3.
- Подключить `System.Configuration.ConfigurationManager`.
- Создать файл `App.config`.
- Добавить токен Telegram-бота.

**Этап 2. Подключение к Telegram**

- Создать экземпляр `TelegramBotClient`.
- Получить информацию о боте через `GetMe()`.
- Вывести имя бота в консоль.

**Этап 3. Получение обновлений**

- Создать `ReceiverOptions`.
- Разрешить получение `Message` и `CallbackQuery`.
- Реализовать `UpdateHandler()`.
- Запустить `StartReceiving()`.

**Этап 4. Обработка сообщений**

- Реализовать `MessageHandler()`.
- Получить текст сообщения.
- Получить информацию о пользователе.
- Получить идентификатор чата.
- Реализовать обработку команды `/start`.

**Этап 5. Работа с клавиатурами**

- Создать Inline Keyboard.
- Добавить кнопку с URL.
- Добавить кнопки с CallbackData.
- Создать Reply Keyboard.
- Добавить кнопки с текстовыми командами.
- Реализовать обработку нажатий.

**Этап 6. Обработка ошибок и завершение**

- Реализовать `ErrorHandler()`.
- Зарегистрировать команды через `SetMyCommands()`.
- Создать вспомогательные классы для работы с консолью.
- Реализовать завершение приложения через команду `stop`.

---

## 8. Результат

В результате реализации проекта изучаются базовые принципы создания Telegram-ботов на C#:

- Подключение к Telegram Bot API.
- Получение и маршрутизация обновлений.
- Работа с сообщениями и информацией о пользователях.
- Обработка текстовых команд.
- Создание Inline Keyboard и Reply Keyboard.
- Обработка CallbackQuery.
- Отправка сообщений и уведомлений.
- Регистрация команд бота.
- Асинхронное взаимодействие с Telegram API.
- Обработка исключений.

Полученные знания можно использовать при разработке Telegram-ботов для автоматизации бизнес-процессов, обработки заявок, взаимодействия с пользователями и создания игровых сервисов.