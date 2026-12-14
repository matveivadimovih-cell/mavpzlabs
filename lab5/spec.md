# Специфікація компонентів у системі публічної бібліотеки

## Мета
Змоделювати архітектуру усієї системи публічної бібліотеки з організацією системи у вигляді горизонтальних шарів з розділом на зони відповідальності між UI, API, сервісами, доступом до даним та БД.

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
API (controllers): Router, AuthController, BillingWebhook­Controller, IssueController, BookReturnController, CatalogController, CatalogManageController, ReaderManageController, AuthMiddleware, CommandLogMiddleware.
Services: AuthService, BillingService, PrintFormService, LoanService, CatalogService, ReaderService, AuditLogService, CommandLogService.
Data access: CatalogRepository, ReaderRepository, LoanRepository, CommandLogRepository, AuditLogRepository


## Критерії прийняття
- Діаграма компонентів описана декларативно і має згенерований рендер
- Дотримано стабільний напрям абстракції із читабельними підписами, зв'язки ведуть до конкретних компонентів або портів.
- Усі пакети всередині бекенда організовані виключно як горизонтальні шари
- Напрям залежностей строго зверху вниз, залежності знизу вгору заборонені, залежності всередині шару сервісів дозволені.
- Чітко виділена System boundary, а зовнішні інтеграції винесені за її межі 
- Усі виходи за межі процесу проходять через порти
- Покриті всі прецеденти з UC-діаграми
- Враховано нефункціональні вимоги