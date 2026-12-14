# Специфікація компонентів у системі публічної бібліотеки

## Мета
Змоделювати архітектуру усієї системи публічної бібліотеки з організацією системи у вигляді горизонтальних шарів з розділом на зони відповідальності між UI, API, сервісами, доступом до даних та БД.

## Модель

### Межі процесів
У внутрішніх межах: Веб-клієнт - Web UI, Library Backend, Library DB.
За зовнішніми межами: Сервіс білінгу - Billing Service, Identity Provider.

### Порти та контракти
HTTP in: portin, lollipop REST /api <- Web UI: socket
SQL out: portout, socket SQL -> Library DB: lollipop
Webhook in: portin, lollipop webhook <- Billing Service: socket
Billing out: portout, socket Billing API -> Billing Service: lollipop
OIDC out: portout, socket OIDC -> Identity Provider: lollipop

### Внутрішні шари системи
Presentation (Web UI): WorkerAccountPage, IssuancePage, BookReturnPage, ReaderManagePage, CatalogManagePage, CatalogPage.

API (controllers): Router, AuthController, BillingWebhook­Controller, IssueController, BookReturnController, CatalogController, CatalogManageController, ReaderManageController, AuthMiddleware, LoadControlMiddleware.

Services: AuthService, BillingService, PrintFormService, LoanService, CatalogService, ReaderService, AuditLogService, CommandLogService.

Data access: CatalogRepository, ReaderRepository, LoanRepository, CommandLogRepository, AuditLogRepository

### Уточнення з'єднань
- Сторінки Web UI звертаються до Library Backend через порт HTTP in, Router -> AuthMiddleware/ LoadControlMiddleware -> контролери -> сервіси -> репозиторії -> порт SQL out -> Library DB
- Усі повідомлення від Billing Service йдуть через Webhook in напряму до BillingWebhookController -> BillingService
- Усі зв'язки між шарами йдуть виключно вниз
- До PrintFormService йде горизонтальне з'єднання LoanService -> PrintFormService
- До BillingService йде горизонтальне з'єднання ReaderService -> BillingService
- До BillingService йде горизонтальне з'єднання LoanService -> BillingService
- До ReaderRepository йде з'єднання BillingService -> ReaderRepository
- До AuditLogService йдуть горизонтальні з'єднання LoanService -> AuditLogService, ReaderService -> AuditLogService
- Від LoanService йдуть зв'язки до LoanRepository, ReaderRepository, CatalogRepository
- Від AuthService йде зв'язок до порту OIDC out
- Від BillingService йде зв'язок до порту Billing out
- До CommandLogService йде з'єднання LoadControlMiddleware -> CommandLogService

## Критерії прийняття
- Діаграма компонентів описана декларативно і має згенерований рендер
- Дотримано стабільний напрям абстракції із читабельними підписами, зв'язки ведуть до конкретних компонентів або портів.
- Усі пакети всередині бекенда організовані виключно як горизонтальні шари
- Напрям залежностей строго зверху вниз, залежності знизу вгору заборонені, залежності всередині шарів дозволені.
- Чітко виділена System boundary, а зовнішні інтеграції винесені за її межі 
- Усі зовнішні та міжпроцесні з'єднання бекенду проходять через порти
- Покриті всі прецеденти з UC-діаграми
- Враховано нефункціональні вимоги
- Враховане коректне співвідношення з моделями ER, Sequence та Activity