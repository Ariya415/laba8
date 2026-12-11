# Лабораторная работа 8

Организация доступа к данным и транзакции. 8 академических часов.
JDK 25, IntelliJ IDEA, Maven, H2 2.3.232, JUnit 5.11.4.

## Бизнес-задача

Один и тот же товар хранится на нескольких складах. Перевод между складами:
уменьшить quantity источника, увеличить quantity назначения, добавить movements.
Все три изменения фиксируются вместе или отменяются вместе. Общий остаток сохраняется.
Начальные склады: 1 — Основной, 100; 2 — Магазин, 20; 3 — Резерв, 0.
Единица количества — одна штука, только целые int. Суммирование общего остатка — long.

## Главное отличие от ЛР 7

Service открывает одно Connection, управляет транзакцией и закрывает его.
Репозитории получают то же соединение аргументом: они закрывают только свои
PreparedStatement/ResultSet. Они не открывают Connection и не вызывают
commit/rollback/setAutoCommit/close на заимствованном Connection.
SQL находится в JDBC-репозиториях; бизнес-правила и последовательность — в Service.
WarehouseRepository и MovementRepository задают контракты доступа к данным.

## Восемь TODO

1. JdbcWarehouseRepository.findById(connection,id): SELECT id,name,quantity,
   WHERE id = ?, Optional.empty при отсутствии; использовать готовый mapRow.
2. findAll(connection): все склады ORDER BY id, пустой список допустим.
3. decrease(connection,id,quantity): один UPDATE quantity=quantity-?
   WHERE id=? AND quantity>=?; true при одной изменённой строке, иначе false.
4. increase(connection,id,quantity): один UPDATE quantity=quantity+?
   WHERE id=? AND quantity<=?; последний параметр Integer.MAX_VALUE-quantity.
   Не допускать переполнения; true при одной изменённой строке, иначе false.
5. JdbcMovementRepository.insert(connection,code,source,target,quantity): INSERT
   с параметрами и RETURN_GENERATED_KEYS; вернуть Movement с id из БД.
6. findAll(connection): история ORDER BY id, использовать готовый mapRow.
7. StockTransferService.validateTransfer(source,target,quantity): разные id;
   source.quantity>=quantity; (long)target.quantity+quantity<=Integer.MAX_VALUE.
   При нарушении — BusinessException с понятной причиной. Метод не выполняет SQL.
   Здесь модели уже найдены, количество уже положительное — это делает transfer.
8. StockTransferService.transfer(source,target,quantity,operationCode):
   - сохранить готовую Checks.transfer до TODO;
   - открыть одно Connection, setAutoCommit(false);
   - внутри try получить оба склада через репозиторий; отсутствие → BusinessException;
   - вызвать validateTransfer;
   - вызвать decrease, затем increase; false любого шага → BusinessException;
   - вызвать insert перемещения; commit только после всех шагов; вернуть Movement;
   - catch(SQLException | RuntimeException): rollback, затем повторно выбросить исходное
     исключение; если rollback тоже выбросил SQLException — добавить через addSuppressed;
   - Connection закрывается через try-with-resources в Service.

Все SQL в репозиториях выполняются через PreparedStatement; значения передаются
параметрами. SQLException не подавлять, не заменять пустым списком и false.
Метод decrease/increase возвращает false только при executeUpdate()==0.
В SQL-репозитории нет проверки всей бизнес-операции; условие UPDATE защищает один шаг.

## Контракт и схема

Готовые Checks: id>0, quantity>0, operationCode не null/blank и длиной до 40 символов.
Регистр, пробелы и апострофы корректного кода сохраняются. Ошибка аргументов —
IllegalArgumentException до открытия соединения. BusinessException — отказ правила,
SQLException — ошибка SQL, включая UNIQUE-код операции.

schema.sql содержит warehouses(id,name,quantity>=0) и movements(id IDENTITY,
operation_code UNIQUE, source_id FK, target_id FK, quantity>0, source_id<>target_id).
seed.sql добавляет только отсутствующие склады, не сбрасывает остатки и историю.
Оба скрипта уже выполняет DatabaseInitializer; вручную SQL запускать не нужно.

Код каждой успешной операции уникален. Повтор кода должен дать SQLException на INSERT
в историю и rollback обоих остатков. Это не API идемпотентного повторения: ранее
созданная Movement вместо ошибки не возвращается. Пропуски identity при rollback допустимы.
В учебной операции нет внешних сервисов, вложенных транзакций, Spring или пула.
Многопользовательская изоляция, блокировки и повтор после deadlock не входят в задание.

У соединения один владелец, и оно физически закрывается в конце transfer; возвращать
его в пул или вызывать setAutoCommit(true) в finally не требуется. Успех — только после
успешного commit. При сбое rollback сохраняйте исходное исключение, а не сообщайте успех.

## Работа в IntelliJ IDEA

1. Get from VCS / File → New → Project from Version Control, или распакуйте архив
   и откройте папку с pom.xml через File → Open. Trust Project.
2. Project Structure → JDK 25; дождитесь импорта Maven / Load Maven Changes.
3. Реализуйте только 8 TODO. Готовые классы, интерфейсы, схемы и тесты не меняются.
4. Тесты запускаются зелёным треугольником; все — правый клик src/test/java → Run.
   После реализации проходят 58 сценариев с настоящей H2.
5. Запустите Application.main. Working directory — папка с pom.xml ($PROJECT_DIR$).
   Файловая БД: jdbc:h2:./data/lab08, user sa, пустой пароль для локального учебного примера.
   На новой БД до: 100/20/0, после первого commit: 90/30/0, всего 120.
   Повтор кода вызывает реальную SQL-ошибку UNIQUE; после rollback остаётся 90/30/0.
   Перевод из пустого склада отклоняется бизнес-правилом.
   Обратный перевод возвращает 100/20/0; новых записей истории — 2.
6. Каждый Application добавляет две записи истории; старые записи не удаляет.
   При изменённых ранее остатках ориентируйтесь на изменения по 10 и общую сумму,
   а не на постоянные абсолютные значения. Для демонстрации у склада 1 нужно хотя бы 10.
7. Для сохранения между процессами запустите SaveTransfer (переводит 1 из 1 в 2),
   дождитесь завершения, затем ShowState: остатки и история должны сохраниться.
   Каждый SaveTransfer создаёт новую операцию, ShowState только читает.
8. Commit → Git Log → Git → Manage Remotes → Git → Push в свой публичный репозиторий.
   Для архива сначала Enable Version Control Integration → Git. Включите src/main/resources,
   но не локальную data/*.mv.db, target и .idea. Все mains запускаются последовательно.

Скелет и тесты компилируются, неготовые TODO завершаются UnsupportedOperationException.
Обновлять ЛР 7 или её БД не требуется: ЛР 8 — отдельный проект и отдельный файл lab08.
