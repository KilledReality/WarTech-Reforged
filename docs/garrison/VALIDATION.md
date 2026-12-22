# Validation / Проверки — 2.1.0-garrison-dev156

Tested runtime SHA-256:
`68BC545966845861B91F047825B6136D2CD5FA4BF76DB015E21238E9B18E39DD`

| Suite / Проверка | Passed / Пройдено |
| --- | ---: |
| Gradle unit tests / Модульные тесты | 714 |
| Forge server: carriers and transport, with restart / БТР и перевозка, с перезапуском | 43 |
| Forge server: recovery and repair, with restart / Эвакуация и ремонт, с перезапуском | 16 |
| Forge server: truck supply trips, with restart / Рейсы снабжения, с перезапуском | 21 |
| Two clients: IFF binding, with server restart / Два клиента: привязка IFF, с перезапуском сервера | 196 |
| Two clients: vehicles in operations / Два клиента: техника в операциях | 25 |
| World from public dev148 continued on dev156 / Мир с публичной dev148 на dev156 | 27 |
| Recovery scenario on a server with 78 loaded mods / Эвакуация на сервере с 78 модами | 16 |

The final runs produced no crash reports from the released JAR. IFF checks cover every vehicle, aircraft and UAV type, a relay, a mast, Patriot and the strategic radar. They include the owner, an enemy, a teammate, an operator, a crewed vehicle and the saved result after a restart. The upgrade check starts a construction order, a supply route and a troop transport on the public dev148 JAR, stops the server and completes them on dev156. A dev148 client is refused by a dev156 server.

В финальных прогонах выпускаемый JAR не создал отчётов о вылетах. Проверка IFF охватывает все типы машин, самолётов и БПЛА, реле, мачту, Patriot и стратегический радар. Проверены владелец, противник, союзник, оператор, машина с экипажем и сохранение привязки после перезапуска. В проверке обновления стройка, поставка и перевозка начаты на публичной dev148, а после остановки сервера завершены на dev156. Клиент dev148 на сервер dev156 не допускается.

Not tested: long Survival campaigns, heavy load with many players, migration of a user's 2.0.0 world, and the busy refusal of the IFF Configurator for launches, flights and base tasks (a crewed vehicle was tested).

Не проверялись: длительное выживание, большая нагрузка с многими игроками, миграция пользовательского мира с 2.0.0 и отказ IFF-конфигуратора «занято» для пуска, полёта и заданий базы (проверена машина с экипажем).

[Machine-readable report / Отчёт JSON](VALIDATION.json)
