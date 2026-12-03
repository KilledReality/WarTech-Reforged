# Validation / Проверки — 2.1.0-garrison-dev148

Tested runtime SHA-256:
`72F2B2E7E9694D70B70EB663F600F56A8166429C11E936596F80626B00CF963E`

| Suite / Проверка | Passed / Пройдено |
| --- | ---: |
| Gradle unit tests / Модульные тесты | 709 |
| Forge transport before and after restart / Перевозка и перезапуск | 37 |
| Forge base, construction, delivery, and restart / База, стройка и поставки | 37 |
| RU/EN client UI frames / Кадры интерфейса | 14 |
| Two real clients and dedicated-server restart / Два клиента и перезапуск сервера | 213 |

Final runs produced zero crash reports and zero OpenGL errors in the 14 UI captures. Tested cases include wrong-height transport stops, cancellation with unloaded passengers, driver loss across restart, a warehouse item filter and reserve, route invalidation with physical cargo retained, and construction resuming from saved supplies. Multiplayer checks cover commands, access rights, supplies, and restored garrison state over TCP.

В финальных прогонах не было отчётов о вылетах и ошибок OpenGL на 14 кадрах. Проверены остановки разной высоты, отмена рейса с выгруженными участниками, сохранение гибели водителя, фильтр и остаток на складе, сохранность груза при смене связи и продолжение оплаченной стройки. По сети проверены приказы, права, снабжение и состояние гарнизона после перезапуска.

Long Survival campaigns, full modpack load and migration of a user world from public 2.0.0 remain unverified. Длительное выживание, полная нагрузка модпака и миграция пользовательского мира с 2.0.0 остаются за пределами этих прогонов.

[Machine-readable report / Отчёт JSON](VALIDATION.json)
