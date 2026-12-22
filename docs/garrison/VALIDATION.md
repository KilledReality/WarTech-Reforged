# Validation / Проверки — 2.1.0-garrison-dev157

Tested runtime SHA-256:
`3FF6A42E55ACD7541AF25E64F937280D0C3A0B1B4D93D33E1F9C6A9BF9B4A7A9`

| Suite / Проверка | Passed / Пройдено |
| --- | ---: |
| Gradle unit tests / Модульные тесты | 714 |
| Two clients: clicks in vehicles / Два клиента: клики в технике | 52 |
| Two clients: IFF binding, with server restart / Два клиента: привязка IFF, с перезапуском сервера | 196 |
| Two clients: IFV and carrier crews / Два клиента: экипажи БМП и БТР | 35 |
| Two clients: Bastion tank / Два клиента: танк «Бастион» | 31 |
| Two clients: vehicles in operations / Два клиента: техника в операциях | 25 |
| Forge server: carriers and transport, with restart / БТР и перевозка, с перезапуском | 43 |
| Worlds from public dev156 continued on dev157 / Миры с публичной dev156 на dev157 | 37 |

The click scenario sends mouse and keyboard events through the normal Minecraft input path. On dev156 the first left click of a truck driver ends with `Attempting to attack an invalid entity`. On dev157 the crosshair rested on the player six times and the connection held. The scenario covers the drivers of a supply truck, HIMARS, carrier and tank, the tank gunner, first and third person views, and a regular attack on foot. A dev156 client is refused by a dev157 server. The final runs produced no crash reports.

Сценарий кликов передаёт события мыши и клавиатуры обычным путём ввода Minecraft. На dev156 первый левый клик водителя грузовика заканчивается отключением `Attempting to attack an invalid entity`. На dev157 прицел шесть раз попадал на самого игрока, и связь сохранялась. Проверены водители грузовика снабжения, HIMARS, БТР и танка, наводчик танка, виды от первого и третьего лица и обычный удар пешком. Клиент dev156 на сервер dev157 не допускается. В финальных прогонах отчётов о вылетах нет.

Server code did not change since dev156. The upgrade from dev148 and a server with 78 loaded mods were checked on [dev156](https://github.com/KilledReality/WarTech-Reforged/blob/v2.1.0-garrison-dev156/docs/garrison/VALIDATION.md).

Серверный код после dev156 не менялся. Обновление с dev148 и сервер с 78 модами проверены на [dev156](https://github.com/KilledReality/WarTech-Reforged/blob/v2.1.0-garrison-dev156/docs/garrison/VALIDATION.md).

Not tested: clicks from passenger seats and through the drone camera, long Survival campaigns, heavy load with many players, and migration of a user's 2.0.0 world.

Не проверялись: клики с пассажирских мест и через камеру дрона, длительное выживание, большая нагрузка с многими игроками и миграция пользовательского мира с 2.0.0.

[Machine-readable report / Отчёт JSON](VALIDATION.json)
