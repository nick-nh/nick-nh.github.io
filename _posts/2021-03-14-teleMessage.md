---
layout: post
title: "Отправка сообщений из Квик"
author: "nnh"
description: Отправка сообщений из Квик.
tags: [скрипт,lua,qlua,квик,quik,телеграм,оповещения]
---

Из терминала Квик можно отправлять оповещения на почту и в **Телеграм**. Для этого используется решение [telegramQuik](https://github.com/nick-nh/qlua/tree/master/telegramQuik).
Также можно получать сообщения из телеграм.

Частично данный скрипт был описан [скрипте transactionPocket](https://nick-nh.github.io/2021-01-10/transactionPocket-post)

Для отправки сообщений в Телеграм используется telegram bot api. Поэтому необходимо иметь зарегистрированный бот в Телеграм.

Важно: для корректной работы в Windows 7 необходимо:
- Windows 7 SP1
- [Установить дополнение](https://support.microsoft.com/en-us/topic/update-to-enable-tls-1-1-and-tls-1-2-as-default-secure-protocols-in-winhttp-in-windows-c4bd73d2-31d7-761e-0178-11268bb10392).

Допустим, файлы размещены в каталоге telegramServer. В нем размещены файлы запуска и настройки сервера отправки сообщений. Запуск сервера отправки сообщений происходит, посредством вызова файла startTeleServer.bat, расположенного в каталоге telegramServer. После запуска сервера отправки сообщений появится консольное окно, сигнализирующее о его готовности.

Одновременный запуск нескольких экземпляров сервера отправки сообщений MessagesQServer.exe с одинаковыми именами каналов (Pipes) нежелателен, т.к. они будут конфликтовать друг с другом.
Поэтому ручной старт сервера желательно производить через файл startTeleServer.bat. При этом будет проверен есть ли уже запущенный процесс MessagesQServer.exe и, если есть, то второй экземпляр уже не будет запущен.

![](/assets/images/trP/trP_10.PNG)

[Небольшое видео работы](https://youtu.be/14c4nQiDdfU)

## Настройки

Перед запуском необходимо провести настройку сервера отправки сообщений. Это производится через редактирование файла settings.ini в каталоге сервера отправки.

[Видео с описанием регистрации бота и настроек](https://youtu.be/Vy_m7qUwirY)

Содержимое данного файла:<br>
[TELEGRAM]<br>
START_TELEGRAM = ON<br>
TELEGRAM_PIPENAME = telegram_pipe<br>
TOKEN = Your TOKEN<br>
CHAT_ID = ID Чата<br>
USE_ENCODING = windows-1251<br>
PROXY_TYPE = HTTP<br>
PROXY_ADDRESS =<br>
PROXY_PORT = 8080<br>
PROXY_USERNAME =<br>
PROXY_PASSWORD =<br>

[EMAIL]<br>
START_EMAIL = ON<br>
EMAIL_PIPENAME = email_pipe<br>
SENDER = sender<br>
RECIPIENT = recipient<br>
COPY =<br>
EMAIL_SUBJECT = Message from Quik<br>
SMTPSERVER = smtp<br>
SERVERPORT = 587<br>
LOGIN = login<br>
PASSWORD = pass<br>

Раздел [TELEGRAM] - раздел настройки отправки сообщений в **Телеграм**. Если необходима отправка сообщений в **Телеграм**, то необходимо установить настройку START_TELEGRAM = ON, иначе OFF. Сообщения в **Телеграм** отправляются в зарегистрированный бот. О регистрации ботов в **Телеграм** можно найти подробную инструкцию на сайте сервиса **Телеграм** или воспользоваться поиском.<br>
- TELEGRAM_PIPENAME - это сервисная настройка имени канала передачи сообщений. Если планируется использовать только один сервер отправки сообщений, то данное поле необходимо оставить без изменения.<br>
- TOKEN - здесь вводится токен, полученный при регистрации бота в **Телеграм**. Если не введен токен, то отправка сообщений в телегам будет невозможна.<br>
- CHAT_ID - здесь вводится id чата, в который добавлен бот. Если не введен CHAT_ID, то после запуска сервера необходимо в чате написать любое сообщение боту и сервер зарегистрируется в этом чате. Также здесь можно указать несколько чатов через точку с запятой ; Тогда отправка сообщений будет в несколько чатов.<br>
- USE_ENCODING = windows-1251. Данная настройка определяет тип кодировки текста сообщений отправляемых из терминала. Т.к. Квик поддерживает только кодировку Win1251, то данную настройку необходимо оставить без изменения.
- PROXY_ - поля, определяющие адрес прокси сервера через который будет подключение к серверам Телеграм

Раздел [EMAIL] - раздел настройки отправки сообщений на электронную почту. Если необходима отправка почтовых сообщений, то необходимо установить START_EMAIL = ON, иначе OFF.<br>
- EMAIL_PIPENAME - это сервисная настройка имени канала передачи сообщений. Если планируется использовать только один сервер отправки сообщений, то данное поле необходимо оставить без изменения.<br>
- SENDER - электронный адрес отправителя
- RECIPIENT - электронный адрес получателя
- COPY - список (через ;) электронных адресов получателей копии.
- EMAIL_SUBJECT - тема письма
- SMTPSERVER - адрес сервера отправки сообщений. Например smtp.yandex.ru
- SERVERPORT - номер порта отправки сообщений. Обычно это 465. Для сервисов Яндекса также используется 587
- LOGIN - ваш логин
- PASSWORD - ваш пароль
<br>

[Файл test.lua](https://github.com/nick-nh/qlua/blob/master/telegramQuik/test.lua) - это тест для библиотеки, пример использования отправки и приема сообщений.<br>

## Методы

Пример запуска сервера отправки<br>
os.execute('start cmd /c call "'..path..'\\telegramServer\\startTeleServer.bat'..'"')

#### Отправка сообщения
Вызов

    ````
    local Sec = {NAME = 'Инструмент', SEC_CODE = 'Код'}
    local pos = 10
    local pos_avg = 123.1
    local stop_loss = 110.2
    local take_profit = 140.3
    local strin = '##9989 Внимание!\n\n'
    strin = strin..Sec.NAME..', '..Sec.SEC_CODE..'\n\n'
    strin = strin..'Открытие позиции '..(pos > 0 and 'ЛОНГ' or (pos < 0 and 'ШОРТ' or '---'))..'\n\n'
    strin = strin..'##128309 Цена открытия '..tostring(pos_avg)..'\n\n'
    strin = strin..'##128308 Уровень стоп-заявки '..tostring(stop_loss)..'\n\n'
    strin = strin..'##127919 Уровень тейк-профит '..tostring(take_profit)..'\n\n'

    --отправка сообщения:
    local function SendTeleMessage(msg, pipe_name)
    local tele_pipe = io.open("\\\\.\\PIPE\\"..pipe_name, "wb") -- открываем именованный канал
    if not tele_pipe then
        return false
    end
    tele_pipe:write(msg) -- записываем сообщение в канал
    tele_pipe:close() -- закрываем канал
    end

    SendTeleMessage(strin, 'telegram_pipe')
    ````

где
- msg - строка сообщения
- 'telegram_pipe' - имя канала отправки (TELEGRAM_PIPENAME) в телеграм, заданного в файле settings.ini
- 'email_pipe' - имя канала отправки (EMAIL_PIPENAME) на почту, заданного в файле settings.ini


Поддержка MessageThreadId в JSON формате (Сообщение в тему чата, группы).

Базовый формат - это отправить просто сообщение в виде текста. MessagesQServer его примет и отправит по заданным настройкам в файле параметров settings.ini
Этот формат отправки продолжат поддерживаться. Но теперь добавлен новый метод через JSON.

Теперь в lua скрипте может подготовить сообщение в формате JSON:

Для Телеграм:

    text = ([[{
        "Message": "strin",
        "Telegram": {
            "Token": "34535356363636"
            "ChatId": "123456789",
            "ReplyToMessageId": 123,
            "DisableNotification": true,
            "ParseMode": "Markdown"
        }
    }]]):gsub('strin', strin)

Token задавать не обязательно, но задав его отличным от базового будет отправлено сообщение другому боту.

или для Email:

    text = ([[{
        "Message": "strin",
        "Email": {
            "Sender": "from@example.com",
            "Recipient": "to@example.com",
            "ToCopy": "to1@example.com;to2@example.com",
            "Subject": "Новая тема",
            "SmtpServer": "smtp.example.com",
            "ServerPort": 587,
            "Login": "user",
            "Password": "pass"
        }
    }]]):gsub('strin', strin)

В данных примерах подготавливается таблица как многострочная строка с параметрами отправки, в которой подменяется для поля Message полный текст сообщения, который тоже может быть многострочным.

MessagesQServer его прочитает, определит что это JSON, разберет параметры и отправит уже с ними, а не с базовыми из файла settings.ini.

Т.о. можно из скрипта определять в какую группу, чат, адрес почты отправлять сообщение, переопределяя базовые параметры.
Возможно указывать только параметры отличные от базовых.


#### Получение сообщений
Вызов

    ````
    -- Получение сообщений из канала сервера отправки сообщений
    ---@param pipe_name string
    local function GetTeleMessage(pipe_name)
        assert(type(pipe_name) == 'string', 'GetTeleMessage: pipe_name is empty')

        local tele_pipe = io.open("\\\\.\\PIPE\\out_"..pipe_name, "rb")
        if not tele_pipe then
            return false,  'Can\'t open channel out_'..pipe_name
        end

        local rd = ''
        local ct = os.time()

        while os.time() - ct < 2 and rd == '' do
            rd = tele_pipe:read('*a')
        end
        tele_pipe:close()

        if type(rd) == 'string' then
            local t = assert(load('return '..rd))()
            if type(t) == 'table' then
            return t
            end
        end
        return rd
    end

    local str = GetTeleMessage('telegram_pipe')
    ````

где
- 'telegram_pipe' - имя канала отправки (TELEGRAM_PIPENAME), заданного в файле settings.ini

## Сборка

Если вы хотите сами собрать библиотеки, то чтобы собрать MessagesQServer необходимо установить через NuGet в проект пакет Telegram.Bot.<br>