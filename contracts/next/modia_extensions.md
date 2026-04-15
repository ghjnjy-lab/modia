
# 🧩 Modia Extensions Contract — `modia_extensions.md`

> **Цель**: расширить ядро Modia (v1.0) архитектурными уровнями, необходимыми для поддержки сложных форм и динамических UI-блоков **без спагетти-кода**, с возможностью **постепенного перехода от HTML-first к State-driven архитектуре**, включая будущую поддержку SPA-подобного UX **без полной переписки**.

---

## 📌 Общие принципы

- **Все расширения необязательны**: проект может использовать только нужные уровни.
- **Совместимость с Rails UJS, Turbolinks, `data-*` атрибутами — обязательна**.
- **HTML-first поддерживается на 100%**: все компоненты могут работать с сериализацией в `<input type="hidden" value='JSON'>`.
- **State-driven — опционален**, но стандартизирован: Domain Objects + `DomainBinder`.
- **Каждый уровень — отдельный модуль**, с чёткой ответственностью и публичным API.
- **Нет breaking changes**: всё расширяется, ничего не ломается.

---

## 🧱 Архитектурные уровни

| № | Уровень | Роль | Фаза |
|---|--------|------|------|
| 1 | **EventBus** | Глобальная шина событий с payload | v1.1 |
| 2 | **RemoteModalComponent** | Модальные окна с рендерингом через контроллер | v1.1 |
| 3 | **TemplateRegistry** | Централизованное управление шаблонами (встроенные + AJAX) | v1.1 |
| 4 | **AsyncWidgetComponent** | Асинхронная загрузка виджетов (счётчики, статусы) | v1.1 |
| 5 | **ErrorBoundaryComponent** | Изоляция ошибок в partials | v1.1 |
| 6 | **Domain Layer** | Чистые бизнес-объекты (без DOM) | v1.2 |
| 7 | **DataTransportLayer** | Абстракция над AJAX (чтение и запись) | v1.2 |
| 8 | **StateReducer** | Управление валидными переходами состояния формы | v1.2 |
| 9 | **Schema-Driven UI** | Генерация форм из декларативной схемы | v2.0 |
| 10 | **Render Endpoint** | Единый endpoint для рендеринга UI-блоков (batch + streaming) | v1.1 |
| 11 | **Actions Endpoint** | Единый endpoint для мутаций (сохранение, обновление) | v1.3 |

> **Примечание**:  
> - `LazyModalLoader` — не отдельный уровень, а **режим работы `RemoteModalComponent`** (кэширование + lazy-загрузка).  
> - `Render` и `Actions` — **бэкенд-уровни**, но фронтенд-интерфейсы для них стандартизированы в Modia.

---

## 🚀 Фаза 1: Foundation for Dynamic UI (v1.1)

### 1. EventBus
> **Зачем**: `Container.setState()` — строка без данных. Нужны типизированные события: `tree:selected`, `card:added`.

**Интерфейс**:
```js
Modia.EventBus = {
  on(event, callback),
  off(event, callback),
  emit(event, payload)
}
```

**Пример**:
```js
Modia.EventBus.emit('tree:selected', { nodeIds: [1,2,3] });
Modia.EventBus.on('tree:selected', (payload) => { ... });
```

**Совместимость**: опционален. Можно использовать `Container` или `EventBus`.

---

### 2. RemoteModalComponent
> **Зачем**: модалки должны рендериться через контроллер (с предзаполненными данными), а не храниться в статическом HTML.

**Конфигурация**:
```html
<button
  data-component="remote-modal"
  data-component-url="/modals/where/new?context=consistency"
  data-component-target="#modal-container">
  Открыть
</button>
```

**Поведение**:
- При клике → `fetch(url)` → `.innerHTML` → `Modia.scan(modal)`.
- Поддержка Turbolinks, UJS, отмена через `AbortController`.
- **Lazy-загрузка**: запрос делается **только при первом открытии**.
- **Кэширование**: результат сохраняется на время сессии.

---

### 3. TemplateRegistry
> **Зачем**: шаблоны карточек в DOM (`[data-template]`) — хрупки, не тестируемы, не поддерживают AJAX.

**Интерфейс**:
```js
Modia.TemplateRegistry.register('card/where', (data) => `<div>...</div>`);
Modia.TemplateRegistry.render('card/where', data);
```

**Источники**:
- Встроенные — JS-функции.
- Внешние — `data-component-template-url="/templates/where"` → кэшируются.

**Интеграция**: используется `RemoteModalComponent`, `AsyncWidgetComponent`, `CardList`.

---

### 4. AsyncWidgetComponent
> **Зачем**: partials вроде `_counter_badge.html.erb` делают HTTP-вызовы при рендеринге → блокируют страницу и ломают её при ошибках (Vault, SMЭВ).

**Конфигурация**:
```html
<div
  data-component="async-widget"
  data-component-url="/render"
  data-component-request='{"target":"data_mart:734","widgets":["counter_badge"]}'
  data-component-loading="Загрузка..."
  data-component-error="—">
</div>
```

**Поведение**:
- Показывает заглушку → делает запрос → рендерит через `TemplateRegistry`.
- Кэширует ответ (TTL = 60 сек).
- Эмитит `widget:loaded`.

---

### 5. ErrorBoundaryComponent
> **Зачем**: падение одного виджета (например, `HTTP::ConnectionError`) не должно ломать всю страницу.

**Конфигурация**:
```html
<div data-component="error-boundary" data-component-fallback="Недоступно">
  <div data-component="async-widget" ...></div>
</div>
```

**Поведение**:
- Ловит ошибки в дочерних компонентах (через `EventBus` или DOM-исключения).
- Заменяет содержимое на fallback.
- Не влияет на другие части UI.

---

### 10. **Render Endpoint** (`POST /render`)
> **Зачем**: унифицировать рендеринг всех динамических блоков — от виджетов до модалок — через **единый endpoint**, избегая дублирования partials и HTTP-вызовов в бэк-рендере.

**Формат запроса (batch-режим)**:
```json
{
  "target": "data_mart:734",
  "widgets": ["counter_badge", "availability_status"]
}
```

**Формат ответа (batch)**:
```json
{
  "counter_badge": "<span>42</span>",
  "availability_status": "<i class='ok'></i>"
}
```

**Streaming-режим (v1.2)**:
- Content-Type: `application/x-ndjson`
- Ответ: поток строк `{ "widget": "...", "html": "..." }`
- Фронт парсит через `ReadableStream` → виджеты появляются **по мере готовности**.

**Преимущества**:
- Единый контекст на бэке (`DataMart.find(734)` — один раз).
- Не блокирует рендеринг страницы.
- Поддержка параллельной обработки (опционально).
- Путь к `Render All Page` в v2.0.

---

## 🔄 Фаза 2: State-Driven Core (v1.2)

### 6. Domain Layer
> **Зачем**: бизнес-логика (`sql_check`, условия, валидация) должна быть вне DOM.

**Пример**:
```js
class SqlRule {
  addCondition(cond) { /* валидация + иммутабельность */ }
  toYaml() { /* чистая функция */ }
  export() { return this.schema; }
  static from(schema) { /* восстановление */ }
}
```

**Интеграция**:
- Компонент создаёт Domain Object из `<input value='JSON'>`.
- Все мутации — через Domain.
- Тестируется без браузера.

---

### 7. DataTransportLayer
> **Зачем**: унифицировать HTTP-запросы, избежать `$.ajax` в глобальном scope.

**Интерфейс**:
```js
Modia.DataTransport.get('/api/fields', { table: 'users' });
Modia.DataTransport.post('/api/rules', rule.export());
```

**Использование**:
- В `AsyncWidgetComponent` для рендеринга.
- В Domain Objects для валидации (например, проверка уникальности).
- В `Actions Endpoint` — для мутаций (см. ниже).

---

### 8. StateReducer
> **Зачем**: формы имеют недопустимые состояния (например, «условие без таблицы»).

**Пример**:
```js
function sqlFormReducer(state, action) {
  if (action.type === 'ADD_CONDITION' && !state.table) return state;
  return { ...state, conditions: [...state.conditions, action.payload] };
}
```

**Интеграция**:
- Компонент диспатчит действия → редьюсер обновляет Domain → UI перерисовывается.
- Гарантия: **невалидные переходы невозможны**.

---

## 🧪 Фаза 3: Declarative & Unified I/O (v1.3–v2.0)

### 11. **Actions Endpoint** (`POST /actions`)
> **Зачем**: унифицировать **все мутации** (сохранение, обновление, удаление) через единый endpoint, отделив их от рендеринга.

**Формат запроса**:
```json
{
  "target": "data_mart:734",
  "action": "update_mnemonic",
  "params": { "mnemonic": "NEW_NAME" }
}
```

**Ответ**:
```json
{ "status": "ok", "result": { "mnemonic": "NEW_NAME" } }
```

**Принципы**:
- **Только мутации** — без рендеринга.
- Использует `DataTransportLayer` на фронте.
- После успеха → `EventBus.emit('data_mart:updated')` → все виджеты обновляются автоматически.

**Преимущество**: чёткое разделение **чтение** (`/render`) ↔ **запись** (`/actions`).

---

### 9. Schema-Driven UI
> **Зачем**: новые формы — без JS. Достаточно описать схему.

**Декларация**:
```html
<script type="application/json" data-ui-schema="sql-rule">
{
  "type": "object",
  "properties": {
    "conditions": {
      "items": {
        "field": { "source": "jstree-selected-fields" }
      }
    }
  }
}
</script>
```

**Генерация**:
- `SchemaFormComponent` читает схему → рендерит форму.
- `source` → использует `DataTransportLayer` для подгрузки опций.
- Совместима с `StateReducer` и `Domain Layer`.

---

## ✅ Критерии проверки соответствия

- [ ] EventBus не ломает совместимость с `Container`.
- [ ] RemoteModalComponent работает с Turbolinks и UJS.
- [ ] TemplateRegistry поддерживает кэширование внешних шаблонов.
- [ ] AsyncWidgetComponent не блокирует рендеринг страницы.
- [ ] ErrorBoundaryComponent предотвращает падение страницы при ошибках.
- [ ] Domain Objects — чистые классы без DOM.
- [ ] DataTransport — тонкая обёртка над Rails.ajax.
- [ ] StateReducer — чистые функции без побочных эффектов.
- [ ] Render endpoint поддерживает batch и streaming.
- [ ] Actions endpoint отделён от рендеринга.
- [ ] Schema-Driven UI — опционален, не влияет на существующие компоненты.

---

## 📅 Стратегия внедрения

| Этап | Действие | Результат |
|------|--------|----------|
| **v1.1** | Реализовать EventBus, RemoteModal, TemplateRegistry, AsyncWidget, ErrorBoundary, Render endpoint | Ускорение рендеринга, защита от падений, уход от HTTP-вызовов в partials |
| **v1.2** | Добавить Domain Layer, StateReducer, DataTransport, streaming в Render | Бизнес-логика вне DOM, реактивные виджеты |
| **v1.3** | Ввести Actions endpoint | Унификация сохранения данных |
| **v2.0** | Schema-Driven UI + Render All Page | Новые формы — без JS, SPA-подобный UX без переписки |

---

> **Modia — не SPA-фреймворк, а система для поддержки сложного UI в legacy-проектах.**  
> Эти расширения дают тебе **путь от «работает» к «поддерживаемо»**, без полной переписки, с возможностью **градиентного перехода к современной архитектуре**.

---  
**Дата контракта**: 2025-12-30  
**Автор**: разработчик + AI (thoughtful pair)  
**Первый шаг**: реализация `Render endpoint` и `AsyncWidgetComponent` как MVP v1.1.