# Сопоставление с референсной моделью BIAN

BIAN (Banking Industry Architecture Network) описывает банк как набор сервисных доменов (Service Domains). У каждого домена есть одна зона ответственности и один управляемый объект: например, Current Account управляет договором текущего счёта, а Party Reference Data Directory — справочными данными о стороне. Далее домены группируются в бизнес-домены и бизнес-области. Здесь BIAN используется как ориентир для терминологии и границ, а не как обязательная к реализации спецификация.

## Маппинг сущностей

| Сущность | Сервисные домены BIAN | Бизнес-область BIAN | Зачем это нужно |
|---|---|---|---|
| Клиент | **Party Reference Data Directory** (справочные данные стороны), **Customer Profile** (профиль и сегмент), Party Lifecycle Management (онбординг, KYC) | Customers | Разделяет «кто это» (идентификация и реквизиты — мастер в MDM) и «что мы о нём знаем как о клиенте» (профиль, сегмент, предпочтения — CRM). Это снимает спор FU CRM и RB CRM о владении данными |
| Кросс-ссылка ID | Party Reference Data Directory (функция cross-reference) | Customers | Сопоставление ID закрепляется за тем же доменом, что и золотая запись, а не за CRM или АБС |
| Договор | **Customer Agreement** (рамочный договор, ДБО), **Sales Product Agreement** | Customers / Sales | Отделяет рамочный договор обслуживания от продуктовых договоров, которые ведут продуктовые домены. У RB и FU это смешано в АБС |
| Продукт и тариф | **Product Directory** (каталог продуктов), Product Design | Products | Единый каталог продуктов группы с маппингом кодов FU и RB — основа объединённой продуктовой линейки |
| Счёт | **Current Account**, **Savings Account**, Corporate Current Account (МСБ); **Position Keeping** (остатки и движения) | Operations / Products | Унифицирует модель счёта (FU и RB по-разному моделируют счета); Position Keeping задаёт единый подход к остаткам для отчётности |
| Карта | **Card Issuance / Issued Device Administration** (карта как устройство), **Credit Card** (кредитная карта как продукт), **Card Authorization**, Card Transaction Capture | Operations | Разделяет карту-устройство (статусы, выпуск) и карточный продукт (тарифы, лимит). Именно здесь расходятся статусы и тарифы FU Cards и RB Cards |
| Кредит | **Consumer Loan**, **Mortgage Loan**, **Credit Facility** (МСБ), Collateral Allocation Management, Credit Risk Models | Products / Risk | Единые границы кредитного домена и разделение «сделка» и «риск», чтобы кредитный портфель и резервы считались по одной методике |
| Транзакция | **Position Keeping**, Financial Accounting, Card Transaction Capture | Operations / Finance | Фиксирует, что проводка — это событие продуктового домена, а агрегаты для отчётности — домен Финансов |
| Платёж | **Payment Order**, **Payment Execution** | Operations | Разделяет распоряжение клиента и его исполнение — та же логика, что разделение «Платёж» / «Транзакция» в модели данных |
| Обращение клиента | **Customer Case Management**, Contact Handler, Customer Event History | Customers / Channels | Единый классификатор и владелец обращений для контактного центра объединённого банка |
| Согласие | Customer Agreement (условия и разрешения), Regulatory Compliance | Customers / Risk & Compliance | Согласия становятся частью договорных отношений с клиентом, а не флагами в CRM |
| Документ | **Document Services**, Archive Services | Cross-business | Единое хранилище документов вместо разрозненных Data Lake FU и файловых шар RB |
| Отчётность (потребитель) | **Regulatory Reporting**, Financial Statements, Management Manual | Finance / Risk | Задаёт владельца регламентированной отчётности и потребителя витрин DWH |

## Как BIAN помогает в объединении

**1. Унификация терминологии.** После слияния одни и те же слова означают разное: «договор» в RB — это одновременно ДБО и договор счёта, «счёт» в FU CRM включает карты. BIAN даёт нейтральный словарь, не принадлежащий ни одному из банков, — Customer Agreement, Current Account, Position Keeping. Этот словарь становится основой бизнес-глоссария в каталоге данных (DataHub). Каждый термин глоссария ссылается на сервисный домен, а физические таблицы FU и RB размечаются терминами глоссария. Споры «чья модель правильная» превращаются в маппинг обеих моделей на третью — каноническую.

**2. Границы владения данными.** Один сервисный домен — один управляемый объект и один владелец. Отсюда прямо следуют решения о мастер-системах (Task2):

- Party Reference Data Directory → MDM (Data Office);
- Current Account и Position Keeping → Core Banking (розница / МСБ);
- Card Issuance и Card Authorization → Cards (карточный бизнес);
- Consumer Loan → Loans (кредитование);
- Customer Case Management → CRM (контактный центр).

BIAN также показывает, чего MDM **не** должен мастерить: счета и транзакции относятся к операционным доменам.

**3. Поиск пересечений FU и RB.** Если разложить системы обоих банков по доменам, получается матрица «домен × система». В каждой ячейке, где оказалось больше одной системы, есть дублирование и нужна консолидация. Например, Party Reference Data Directory сейчас реализуют сразу четыре системы (FU CRM, RB CRM, RB Core, RB Loans); именно это и вызывает дубли клиентов. Point-to-point интеграции RB раскладываются по доменам и становятся понятными: видно, какой поток каким доменом владеет.

| Домен BIAN | FinUnion | RetailBank | Вывод |
|---|---|---|---|
| Party Reference Data Directory | FU CRM, FU Core (частично) | RB CRM, RB Core, RB Loans | 5 систем ведут данные клиента — нужен MDM |
| Customer Case Management | FU CRM | RB CRM | Консолидация в FU CRM |
| Current Account / Position Keeping | FU Core | RB Core | Две АБС — миграция портфеля RB, затем вывод RB Core |
| Card Issuance / Authorization | FU Cards | RB Cards | Консолидация на FU Cards, маппинг статусов |
| Consumer Loan | FU Loans | RB Loans | Миграция портфеля, единая методика |
| Regulatory Reporting | FU DWH | RB DWH | Единый DWH |

**4. Целевые домены данных и data products.** Бизнес-домены BIAN (Customers, Products, Operations, Risk, Finance) становятся доменами данных платформы: у каждого — владелец, набор таблиц и data products. Например, Customer 360 (Customers), Account Positions (Operations), Card Transactions (Operations), Credit Portfolio (Risk), Regulatory Reports (Finance). Подробно — в Task3 `data-products.md`.
