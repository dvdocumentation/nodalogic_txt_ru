Quant Ledger
============

``quant_ledger`` — дополнительный серверный модуль NodaLogic для хранения количественных остатков и движений. Он подходит для складских остатков, денег, резервов, загрузки ячеек и других задач, где значения изменяются движениями ``+/-``, а текущее состояние должно вычисляться надежно и атомарно.

Модуль не имеет отдельного интерфейса в Designer и используется только из серверных Python-обработчиков. На текущий момент модуль построен на SQLite.

Подключение
-----------

Обычно достаточно импортировать только используемые функции:

.. code-block:: Python

 from quant_ledger.api import (
     quant, move, transaction,
     balance, balances, movements, statement,
     NegativeBalanceError,
 )

Основные понятия
----------------

**space** — логическое пространство учета. Например, детальные складские остатки можно хранить в ``"stock.detail"``, а загрузку ячеек — в отдельном ``"location.load"``.

**quant** — полный аналитический ключ остатка. Именно сочетание ``space + quant`` определяет одну строку остатка.

Например, для склада полный ключ можно построить из склада, товара, партии и ячейки:

.. code-block:: Python

 full_quant = quant(warehouse_id, product_id, lot_id, location_id)

**selector_quant** — дополнительный, более грубый ключ для быстрого отбора группы остатков. Например, все партии и ячейки одного товара на одном складе:

.. code-block:: Python

 selector = quant(warehouse_id, product_id)

``selector_quant`` не является частью уникального ключа остатка, а используется как отдельный индекс для выборок. Для уже существующего полного ``quant`` его менять нельзя.

**resources** — список числовых ресурсов движения. Поддерживается до 16 ресурсов. В складском примере ресурс ``0`` обычно означает количество, ресурс ``1`` — сумму:

.. code-block:: Python

 [quantity, amount]

Значения возвращаются как ``Decimal``. Внутри SQL они хранятся как fixed-point с точностью 6 знаков после запятой.

Простое движение
----------------

Функция ``move()`` одновременно записывает движение и изменяет остаток. Операция атомарна: движение и остаток либо сохраняются вместе, либо не сохраняются вовсе.

Пример прихода:

.. code-block:: Python

 result = move(
     "stock.detail",
     quant(warehouse_id, product_id, lot_id, location_id),
     document_date,
     f"{document_id}:receipt",
     {
         "doc_id": document_id,
         "employee": employee_id,
         "comment": "Приход товара",
     },
     [quantity, amount],
     selector_quant=quant(warehouse_id, product_id),
     allow_negative=False,
 )

Параметры:

 * **space** — пространство учета;
 * **quant** — полный аналитический ключ;
 * **period** — дата/время движения;
 * **operation_id** — стабильный идентификатор логического движения;
 * **details** — произвольные данные движения для истории и фильтрации;
 * **resources** — дельты ресурсов;
 * **selector_quant** — ключ быстрого группового отбора;
 * **allow_negative** — разрешать ли отрицательный ресурс ``0``.

Для расхода достаточно передать отрицательную дельту:

.. code-block:: Python

 move(
     "stock.detail",
     full_quant,
     document_date,
     f"{document_id}:expense",
     {"doc_id": document_id},
     [-quantity, -amount],
     selector_quant=selector,
     allow_negative=False,
 )

По умолчанию отрицательный ресурс ``0`` запрещен. При нехватке остатка возникает ``NegativeBalanceError``:

.. code-block:: Python

 try:
     move(...)
 except NegativeBalanceError as exc:
     Message("Недостаточно остатка: " + str(exc.attempted))

Если нужно запретить отрицательные значения сразу для нескольких ресурсов, можно указать их индексы явно:

.. code-block:: Python

 move(..., nonnegative_resources=[0, 1])

Повторное проведение
--------------------

``operation_id`` должен быть стабильным для одного логического движения. Если ``move()`` вызывается повторно с тем же ``operation_id``, старое движение не дублируется и не игнорируется — оно заменяется новым в одной транзакции.

.. code-block:: Python

 result = move(
     "stock.detail",
     full_quant,
     document_date,
     f"{document_id}:receipt",
     {"doc_id": document_id},
     [new_quantity, new_amount],
     selector_quant=selector,
 )

 if result.reposted:
     Message("Документ перепроведен")

При перепроведении могут измениться период, полный ``quant``, ``details`` и ресурсы. Другой ``selector_quant`` допустим только при переходе к другому полному кванту, для которого он не нарушает уже заданный селектор; селектор существующего полного кванта неизменяем. Если новый вариант приводит к ошибке, например к отрицательному остатку, операция откатывается и прежнее движение остается без изменений.

Несколько движений одной операцией
----------------------------------

Если бизнес-операция состоит из нескольких движений, их следует объединять через ``transaction()``. Типичный пример — перемещение между ячейками: расход с одной ячейки и приход на другую должны пройти только вместе.

.. code-block:: Python

 source_quant = quant(warehouse_id, product_id, lot_id, source_location_id)
 target_quant = quant(warehouse_id, product_id, lot_id, target_location_id)
 selector = quant(warehouse_id, product_id)

 with transaction() as tx:
     tx.move(
         "stock.detail",
         source_quant,
         document_date,
         f"{document_id}:source",
         {"doc_id": document_id},
         [-quantity],
         selector_quant=selector,
         allow_negative=False,
     )

     tx.move(
         "stock.detail",
         target_quant,
         document_date,
         f"{document_id}:target",
         {"doc_id": document_id},
         [quantity],
         selector_quant=selector,
         allow_negative=False,
     )

Если первое или второе движение не может быть выполнено, откатывается вся транзакция. Для разных движений одной операции используются разные ``operation_id``, например ``:source`` и ``:target``.

Чтение текущих остатков
-----------------------

**balance(space, quant)** — получить точный остаток по полному ключу:

.. code-block:: Python

 row = balance("stock.detail", full_quant)
 qty = row.resources[0]
 amount = row.resources[1]

Если остатка еще нет, возвращается строка с нулевыми ресурсами.

**balances(...)** — выбрать несколько остатков. Наиболее эффективный вариант — отбор по ``selector_quant``:

.. code-block:: Python

 rows = balances(
     "stock.detail",
     selector_quant=quant(warehouse_id, product_id),
     positive_resource=0,
 )

 for row in rows:
     warehouse, product, lot, location = row.parts
     qty = row.resources[0]

Полезные параметры ``balances()``:

 * **selector_quant** — быстрый отбор по селектору;
 * **quants** — набор точных полных квантов;
 * **nonzero_resource** — оставить строки, где указанный ресурс не равен нулю;
 * **positive_resource** — оставить строки с положительным ресурсом;
 * **limit** — ограничить количество строк.

История движений
----------------

**movements()** возвращает историю движений и позволяет фильтровать ее по периоду, ``quant``, ``selector_quant``, ``operation_id`` и полям ``details``.

.. code-block:: Python

 rows = movements(
     "stock.detail",
     period_from=date_from,
     period_to=date_to,
     details={"doc_id": document_id},
 )

 for row in rows:
     print(row.period, row.resources, row.details)

``details`` предназначен для аудита и точной фильтрации движений. Например, в нем удобно хранить UID документа, сотрудника, тип операции или комментарий.

Ведомость за период
-------------------

Для отчетов вида «Начальный остаток / Приход / Расход / Конечный остаток» используется ``statement()``. Нет необходимости загружать все движения и пересчитывать итоги вручную.

.. code-block:: Python

 rows = statement(
     "stock.detail",
     period_from=date_from,
     period_to=date_to,
     selector_quant=quant(warehouse_id, product_id),
 )

 for row in rows:
     opening = row.opening[0]
     income = row.income[0]
     expense = row.expense[0]
     closing = row.closing[0]

Каждая строка ``StatementRow`` относится к одному полному ``quant``. Если отчету нужен более высокий уровень, например только склад + товар, строки следует агрегировать в Python после SQL-выборки.

FEFO и другие бизнес-сортировки
-------------------------------

В ``quant`` находятся только ключи, а не поля связанных узлов. Поэтому SQL не может, например, сортировать партии по ``Lot.expire_date``, если в кванте хранится только UID партии.

Правильный подход для FEFO:

.. code-block:: Python

 rows = balances(
     "stock.detail",
     selector_quant=quant(warehouse_id, product_id),
     positive_resource=0,
 )

 lot_ids = {str(row.parts[2]) for row in rows}
 lots = Lot.get_many_data(lot_ids)

 rows.sort(
     key=lambda row: str(
         (lots.get(str(row.parts[2])) or {}).get("expire_date") or "9999-12-31"
     )
 )

Сначала SQL быстро отбирает кандидатов по ``selector_quant``, затем связанные узлы загружаются пакетно и бизнес-сортировка выполняется в Python.

Работа с quant
--------------

``quant()`` создает канонический обратимый ключ. Разбирать его вручную по символу ``|`` не нужно.

.. code-block:: Python

 q = quant(warehouse_id, product_id, lot_id, location_id)
 parts = parse_quant(q)
 lot_id = quant_part(q, 2)

Для этого при необходимости импортируются ``parse_quant`` и ``quant_part``.

Если в вашей модели используется специальное значение ``"~"`` для пустого измерения, оно является обычным точным значением, а не wildcard:

.. code-block:: Python

 q = quant(warehouse_id, product_id, "~", location_id)

Проверка и восстановление
-------------------------

**verify_space(space)** сравнивает сохраненные остатки с суммой движений:

.. code-block:: Python

 from quant_ledger.api import verify_space

 result = verify_space("stock.detail")
 if not result.valid:
     print(result.errors)

**rebuild_balances(space)** полностью перестраивает остатки пространства по истории движений и затем выполняет проверку:

.. code-block:: Python

 from quant_ledger.api import rebuild_balances

 result = rebuild_balances("stock.detail")

Эти функции предназначены для диагностики и восстановления, а не для обычного проведения документов.

Scope конфигурации
------------------

В серверном обработчике NodaLogic ``scope`` текущей конфигурации определяется автоматически, поэтому обычно передавать его не требуется.

При использовании модуля вне серверного обработчика ``scope`` нужно задать явно:

.. code-block:: Python

 row = balance("stock.detail", full_quant, scope=config_uid)

Данные разных конфигураций с одинаковыми ``space`` и ``quant`` остаются изолированными друг от друга.

Готовые обороты и выбор метода чтения
-------------------------------------

QL хранит текущие остатки и накопленные приход/расход отдельно от журнала. Готовые обороты ведутся по ``scope + space + quant`` для всех 16 ресурсов и обновляются SQL-триггерами в той же транзакции, что и движения. Перепроведение заменяет вклад старого движения в итогах; удаление исключает его, rollback откатывает и движение, и итоги.

``statement()`` без ``period_from`` использует накопленные обороты, если ``period_to`` не задан либо охватывает все движения выбранной аналитики. Начальный остаток в таком случае равен нулю. Приход и расход возвращаются как положительные величины; для каждого ресурса выполняется ``closing = opening + income - expense``.

.. code-block:: Python

 from quant_ledger.api import statement

 totals = statement(
     "stock.detail",
     selector_quant=quant(warehouse_id, product_id),
 )
 for row in totals:
     print(row.parts, row.income[0], row.expense[0], row.closing[0])

Для настоящего исторического интервала, в том числе при наличии ``period_from``, QL выполняет SQL-агрегацию подходящего среза движений. Это не означает загрузку всего журнала в Python. Накопленные обороты не являются отдельной готовой таблицей итогов для каждого возможного периода.

Выбор API зависит от задачи:

* точный текущий остаток — ``balance()``;
* текущие партии/ячейки выбранной аналитики — ``balances()``;
* сводные текущие итоги по селектору — ``balance_totals()``;
* положительные остатки ресурса 0 на дату — ``balances_as_of()``;
* начальный остаток, приход, расход и конечный остаток — ``statement()``;
* конкретные записи для аудита, трассировки или объяснения — ``movements()``.

Не вычисляйте обычный остаток перебором ``movements()``. Сначала задайте аналитику полного кванта и селектора, затем используйте подходящую выборку итогов. Построение готовых оборотов для старой базы выполняется автоматически при инициализации схемы; это однократная миграция, а не работа каждого сохранения.

Сводные остатки: balance_totals()
---------------------------------

.. code-block:: text

 balance_totals(space, *, selector_quant=None, quant_prefix=None, scope=None)

Функция агрегирует таблицу готовых остатков по сохраненному ``selector_quant`` и не читает историю движений. Возвращается список ``BalanceRow``: ``resources`` содержит суммы ресурсов группы, а ``quant`` и ``selector_quant`` в такой строке равны ключу селектора, а не полному ключу отдельной партии.

Например, все движения используют полный ключ склад + товар + партия + ячейка и селектор склад + товар:

.. code-block:: Python

 from quant_ledger.api import balance_totals

 rows = balance_totals(
     "stock.detail",
     quant_prefix=quant(warehouse_id),
 )
 for row in rows:
     warehouse, product = row.parts  # Измерения селектора в этой модели.
     print(product, row.resources[0], row.resources[1])

``quant_prefix`` строится функцией ``quant()`` и обозначает начальные измерения полного ключа. Здесь отбираются более детальные ключи заданного склада. Это не произвольный текстовый поиск, не wildcard и не сам полный ключ без дополнительных измерений. Для одной конкретной группы можно передать ``selector_quant=quant(warehouse_id, product_id)``. Оба ограничения при совместном задании действуют одновременно.

Группировка фиксирована: по имеющемуся селектору. Функция не принимает произвольный ``group_by`` и не вычисляет исторические обороты. Если в одной выборке используются селекторы разной структуры, их ``parts`` также будут различаться. Для содержательной группировки задавайте селектор при записи движений; пустой селектор не создает нужную бизнес-аналитику автоматически.

Положительные остатки на дату: balances_as_of()
-----------------------------------------------

.. code-block:: text

 balances_as_of(
     space, *, period_to, selector_quant=None, quant=None, scope=None,
 )

.. code-block:: Python

 from quant_ledger.api import balances_as_of

 candidates = balances_as_of(
     "stock.detail",
     period_to="2026-12-11",
     selector_quant=quant(warehouse_id, product_id),
 )
 for row in candidates:
     print(row.parts, row.resources[0])

Возвращаются только строки с положительным ресурсом ``0``. Нулевые и отрицательные остатки не входят в результат; это не универсальный отчет по всем остаткам денег или задолженности. Для одного полного кванта применяется параметр ``quant``, а не ``quants``.

Если в выбранном срезе нет движений позднее границы, используются текущие готовые остатки. Иначе функция получает историческое закрытие через ``statement()``. Дата без времени включает весь указанный день; граница применяется по тем же правилам нормализации периода, что и в ``statement()``.

Функция только читает данные. Она не выбирает FIFO/FEFO и не гарантирует, что новое движение задним числом допустимо для всех последующих документов. Такой план и проверки временных зависимостей относятся к логике решения.

Снятие движения и перепроведение документа
------------------------------------------

.. code-block:: Python

 from quant_ledger.api import remove

 result = remove(
     f"{document_id}:receipt",
     nonnegative_resources=[0, 1],
 )
 print(result.removed_movements)

``remove(operation_id, *, nonnegative_resources=None, scope=None, tx=None)`` удаляет записи логического движения и атомарно обращает их вклад в остатки и обороты. В транзакции используется ``tx.remove(operation_id, nonnegative_resources=[0, 1])``. По умолчанию контролируется неотрицательность ресурса ``0``. Если контроль не проходит, прежние записи сохраняются.

При изменении количества строк документа одного вызова ``move()`` на каждую новую строку недостаточно: нужно также удалить старые ``operation_id``, которых больше нет в новом плане. Связанные изменения объединяются в транзакцию. Стандартный ``transaction()`` сам по себе не откладывает все проверки неотрицательности до конца: обычные ``move()``/``remove()`` проверяют результат своего шага.

В QL нет универсального статуса «Проведен» и автоматического перепроведения документа целиком. События сохранения, статусы, новый подбор партий и согласование с другими модулями реализуются в решении. Замена одного логического движения по ``operation_id`` не запускает FIFO, CostGraph или обработчики документа автоматически.

Индексы аналитики и детали движения
-----------------------------------

``details`` — метаданные, а не замена правильно спроектированному ``quant``/``selector_quant``. Для быстрых выборок движений документа предусмотрен индекс по ``details["doc_id"]``:

.. code-block:: Python

 rows = movements("stock.detail", details={"doc_id": document_id})

Произвольные поля ``details`` также допускаются в отборе, но это не означает автоматическое создание индекса для каждого такого поля. В частности, имя ``"document"`` не является псевдонимом ``"doc_id"``. Ограничивайте выборки пространством, аналитикой и периодом; не подменяйте запрос нужного среза чтением всей истории.

Практические правила
--------------------

 * Не изменяйте SQL-таблицы остатков напрямую — проводите только дельты через ``move()``.
 * Не вычисляйте новый остаток в приложении по схеме «прочитать + изменить + сохранить».
 * Используйте стабильный ``operation_id`` для перепроведения документа.
 * Используйте ``transaction()`` для операций, которые должны проводиться целиком.
 * Для быстрых групповых выборок заранее продумайте ``selector_quant``.
 * Не меняйте ``selector_quant`` для уже существующего полного ``quant``.
 * Для текущего остатка используйте ``balance()``/``balances()``, для истории — ``movements()``, для периодической ведомости — ``statement()``.
 * Не вызывайте ``quant_ledger`` из Android-обработчиков — модуль предназначен только для сервера.
