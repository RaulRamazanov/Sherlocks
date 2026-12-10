# Hack The Box Sherlocks

Здесь я собираю свои разборы учебных расследований Hack The Box. В каждом райтапе показываю, какие журналы и файлы я изучал, как находил нужные события и какие выводы сделал по собранным данным.

| Расследование | Что я выяснил |
|---|---|
| [Campfire-1 — Kerberoasting](https://github.com/RaulRamazanov/Sherlocks/blob/campfire-1/Campfire-1/README.md) | Сопоставил запрос билета к MSSQLService с журналом PowerShell и данными Prefetch. Восстановил последовательность событий на рабочей станции Алонзо. |
| [Campfire-2 — AS-REP Roasting](https://github.com/RaulRamazanov/Sherlocks/blob/campfire-2/Campfire-2/README.md) | Нашёл запрос билета без предварительной аутентификации. Определил, для кого запросили билет и какая учётная запись проявляла активность с того же IP. |
| [SSHole — вход по SSH на Linux-сервер](https://github.com/RaulRamazanov/Sherlocks/blob/sshole/SSHole/README.md) | Сопоставил успешный SSH-вход с записью пользователя в `/etc/shadow`. По истории команд нашёл следы сканирования внутренней сети и адрес, на который пытались отправить файл. |

Каждая ссылка открывает разбор со скриншотами в отдельной ветке.
