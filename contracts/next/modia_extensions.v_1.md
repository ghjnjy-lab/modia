**единый контракт расширений фреймворка Modia**.  
Он включает **7 архитектурных уровней**, распределённых по **фазам внедрения**, с учётом текущего стека (HTML-first → State-driven), требований к разделению ответственности и совместимости с Rails.

---

# 🧩 Modia Extensions Contract — `modia_extensions.md`

> **Цель**: расширить ядро Modia (v1.0) архитектурными уровнями, необходимыми для поддержки сложных форм (например, `sql_check`, `sql_constructor`) без спагетти-кода, с возможностью постепенного перехода от HTML-first к State-driven архитектуре.

---

## 📌 Общие принципы

- Все расширения **необязательны**: проект может использовать только нужные уровни.
- Совместимость с **Rails UJS, Turbolinks, `data-*` атрибутами** — обязательна.
- **HTML-first поддерживается на 100%**: все компоненты могут работать с сериализацией в `<input type="hidden" value='JSON'>`.
- **State-driven — опционален**, но стандартизирован: Domain Objects + `DomainBinder`.
- Каждый уровень — **отдельный модуль**, с чёткой ответственностью и публичным API.

---

## 🧱 Архитектурные уровни

| Уровень | Роль | Состояние |
|--------|------|----------|
| **1. EventBus** | Глобальная шина событий (типизированные события с payload) | v1.1 |
| **2. RemoteModalComponent** | Модальные окна с рендерингом через контроллер | v1.1 |
| **3. TemplateRegistry** | Централизованное управление шаблонами (встроенные + AJAX) | v1.1 |
| **4. Domain Layer** | Чистые бизнес-объекты (без DOM) | v1.2 |
| **5. DataTransportLayer** | Абстракция над AJAX (чтение и запись) | v1.2 |
| **6. StateReducer** | Управление валидными переходами состояния формы | v1.2 |
| **7. Schema-Driven UI** | Генерация форм из декларативной схемы | v2.0 |

---

## 🚀 Фаза 1: Foundation for Dynamic UI (v1.1)

### 1. **EventBus**
> **Почему**: `Container.setState()` — строка без данных. Нужны события вроде `tree:selected`, `card:added`.

**Интерфейс**:
```js
// Глобальный singleton
window.Modia.EventBus = {
  on(event, callback),
  off(event, callback),
  emit(event, payload)
}
```

**Пример**:
```js
// В jstree-адаптере 
Modia.EventBus.emit('tree:selected', { nodeIds: [1,2,3] });

// В компоненте
Modia.EventBus.on('tree:selected', (payload) => {
  this.domain.updateSelection(payload.nodeIds);
});
```

**Совместимость**: опционален. Компоненты могут использовать `Container` **или** `EventBus`.

---

### 2. **RemoteModalComponent**
> **Почему**: иногда модалка должна рендериться через контроллер (например, с предзаполненными данными).

**Конфигурация**:
```html
<button
  data-component="remote-modal"
  data-component-url="/modals/where/new?context=consistency"
  data-component-target="#modal-container">
  Открыть
</button>

<div id="modal-container"></div>
```

**Поведение**:
- При клике: `fetch(url) → .then(html => target.innerHTML = html)`.
- Автоматически вызывает `Modia.scan(modal)` после вставки.
- Поддерживает Turbolinks и UJS.

**Ограничения**:
- Не смешивать с `data-remote="true"` — это альтернатива.
- Отмена запроса при быстром закрытии — через `AbortController`.

---

### 3. **TemplateRegistry**
> **Почему**: шаблоны карточек сейчас хранятся в DOM → хрупко и не тестируемо.

**Интерфейс**:
```js
Modia.TemplateRegistry.register('card/where', (data) => `
  <div data-element="piece" data-field="${data.field}">...</div>
`);

Modia.TemplateRegistry.render('card/where', data);
```

**Источники**:
- **Встроенный**: функция/строка (регистрируется в JS).
- **Внешний**: `data-component-template-url="/templates/card/where"` → кэшируется после первого запроса.

**Интеграция**:
- `RemoteModalComponent` может использовать внешние шаблоны.
- Все компоненты обращаются к `TemplateRegistry`, а не к DOM.

---

## 🔄 Фаза 2: State-Driven Core (v1.2)

### 4. **Domain Layer**
> **Почему**: бизнес-логика (`sql_check`) должна жить отдельно от DOM.

**Структура**:
```js
// domain/sql_check.js
export class SqlCheck {
  constructor(schema) { /* валидация входных данных */ }
  addCondition(cond) { /* бизнес-правила */ }
  toYaml() { /* чистая функция */ }
  export() { return this.schema; }
}
```

**Интеграция**:
- Компонент создаёт Domain Object при инициализации.
- `DomainBinder` (опциональный сервис) синхронизирует `<input>` ↔ Domain.

**Преимущество**: тестирование `SqlCheck` без браузера.

---

### 5. **DataTransportLayer**
> **Почему**: сейчас AJAX размазан по `$.ajax`. Нужна абстракция.

**Интерфейс**:
```js
class DataTransport {
  static get(url, params) { return Rails.ajax({ url, type: 'GET', data: params }); }
  static post(url, data)  { return Rails.ajax({ url, type: 'POST', data }); }
}
```

**Использование**:
- `DynamicSelectComponent` использует `DataTransport.get()`.
- Domain Objects могут вызывать транспорт для валидации (например, проверка уникальности).

**Будущее**: легко заменить `Rails.ajax` на `fetch` в v2.0.

---

### 6. **StateReducer**
> **Почему**: формы имеют недопустимые состояния (например, `CheckValueConsistency` без дерева).

**Принцип**:
- Состояние формы — объект (`{ template: 'X', cards: [...] }`).
- Действия (`ADD_CARD`, `SET_TEMPLATE`) → редьюсер проверяет валидность.

**Интеграция**:
- Компонент диспатчит действия через `EventBus`.
- Редьюсер обновляет Domain Object.

**Выгода**: запрет невалидных переходов на уровне архитектуры.

---

## 🧪 Фаза 3: Declarative UI (v2.0)

### 7. **Schema-Driven UI**
> **Почему**: новые формы требуют меньше кода.

**Декларация**:
```html
<script type="application/json" data-ui-schema="sql-check">
{
  "type": "object",
  "properties": {
    "cards": { "items": { "field": { "source": "jstree-selected-fields" } } }
  }
}
</script>
```

**Компонент**:
```js
class SchemaFormComponent extends BaseComponent {
  onStateChange() {
    const schema = JSON.parse(this.$el.find('[data-ui-schema]').text());
    this.renderForm(schema);
  }
}
```

**Требования**:
- Поддержка источников (`source: "jstree-selected-fields"` → через `DataTransport`).
- Валидация через JSON Schema (опционально).

---

## ✅ Критерии проверки соответствия

- [ ] EventBus не ломает совместимость с `Container`.
- [ ] RemoteModalComponent работает с Turbolinks и UJS.
- [ ] TemplateRegistry поддерживает кэширование внешних шаблонов.
- [ ] Domain Objects — чистые классы без DOM.
- [ ] DataTransport — тонкая обёртка над Rails.ajax.
- [ ] StateReducer — чистые функции без побочных эффектов.
- [ ] Schema-Driven UI — опционален, не влияет на существующие компоненты.

---

## 📅 Стратегия внедрения

| Этап | Действие | Результат |
|------|---------|----------|
| **Сейчас** | Реализовать EventBus, RemoteModal, TemplateRegistry (v1.1) | Чистый рендер, события, изоляция шаблонов |
| **Следующий модуль** | Вынести `sql_check` в Domain Object + компонент | Бизнес-логика вне DOM, покрыта тестами |
| **Позже** | Добавить StateReducer и DataTransport | Защита от invalid state, унификация AJAX |
| **v2.0** | Schema-Driven UI | Новые формы — без JS |

---

> **Modia — не SPA-фреймворк, а система для поддержки сложного UI в legacy-проектах.**  
> Эти расширения дают тебе путь от «работает» к «поддерживаемо», без полной переписки.

---  
**Дата контракта**: 2025-12-30  
**Автор**: разработчик




## 🧠 Что нужно добавить в Modia поверх существующих 7 уровней?

На основе этого лога я вижу **три новых архитектурных потребности**, которые **ещё не описаны** в контрактах:

---

### 8. **AsyncWidgetComponent** — управление асинхронными виджетами

> **Почему**: счётчики (`_counter_badge.html.erb`), статусы, иконки безопасности — не должны блокировать рендеринг. Их данные зависят от внешних сервисов (Vault, SMЭВ и т.п.).

**Решение**:
- Компонент, который:
  - при инициализации показывает **заглушку** («загрузка...»),
  - делает `DataTransport.get(widgetUrl)`,
  - рендерит результат через `TemplateRegistry`,
  - кэширует ответ на N секунд.

**Пример**:
```html
<div
  data-component="async-widget"
  data-component-url="/data_marts/734/widgets/counter_badge">
  <span class="loading">Загрузка...</span>
</div>
```

**Преимущество**:
- Убирает HTTP-вызовы из бэк-рендера.
- Страница грузится мгновенно.
- Ошибки обрабатываются локально («сервис недоступен»).

> ✅ **Добавить как `async_widget_component.md`**

---

### 9. **LazyModalLoader** — отложенная инициализация модалок

> **Почему**: сейчас все модалки рендерятся сразу → 11 секунд на страницу. Но пользователь открывает **1–2 из 10**.

**Решение**:
- Расширение `RemoteModalComponent`:
  - не делает `fetch` сразу,
  - делает это **только при первом открытии**,
  - кэширует HTML на время сессии.

**Пример**:
```html
<!-- Модалка рендерится только при клике -->
<button
  data-component="lazy-modal"
  data-component-url="/modals/data_mart/new_version"
  data-component-target="#modal-container">
  Создать версию
</button>
```

> Уже есть в RemoteModalComponent, но нужно **явно выделить как паттерн «ленивой загрузки»** и добавить кэширование.

> ✅ Усиливаем `RemoteModalComponent` → **LazyModalLoader** как best practice.

---

### 10. **ErrorBoundaryComponent** — изоляция ошибок в partials

> **Почему**: если один `_counter_badge.html.erb` падает с ошибкой Vault — он **не должен ломать всю страницу**.

**Решение**:
- Обёртка на фронте:
  ```html
  <div data-component="error-boundary" data-component-fallback="Счётчик недоступен">
    <div data-component="async-widget" ...></div>
  </div>
  ```
- Если внутри возникает ошибка (например, `fetch` → 500), показывается `fallback`.

**Преимущество**:
- Гарантия: **падение одного виджета ≠ падение страницы**.
- Улучшает UX и отладку.

> ✅ **Добавить как `error_boundary_component.md`**

---

## 📌 Обновлённый список уровней Modia

| Уровень | Название | Фаза |
|--------|--------|------|
| 1 | EventBus | v1.1 |
| 2 | RemoteModalComponent / LazyModalLoader | v1.1 |
| 3 | TemplateRegistry | v1.1 |
| 4 | Domain Layer | v1.2 |
| 5 | DataTransportLayer | v1.2 |
| 6 | StateReducer | v1.2 |
| 7 | Schema-Driven UI | v2.0 |
| **8** | **AsyncWidgetComponent** | **v1.1** |
| **9** | **ErrorBoundaryComponent** | **v1.1** |

> LazyModalLoader — не отдельный уровень, а **режим работы RemoteModalComponent**.

---

## ✅ Что делать прямо сейчас

1. **Реализовать `AsyncWidgetComponent`** — это даст мгновенный прирост производительности.
2. **Убедиться, что `RemoteModalComponent` поддерживает кэширование** — чтобы модалка не грузилась дважды.
3. **Добавить `ErrorBoundaryComponent`** — защита от падений внешних сервисов.

Эти три компонента **напрямую решают проблемы долгой загрузки страницы с большим количеством рендеринга** и **укладываются в текущую архитектуру Modia**.

    
















правильную архитектуру сейчас, то `WidgetStreamer` (а не просто `Batcher`) станет **фундаментом для будущего перехода к SPA-подобной модели** без полного переписывания.

**масштабируемый, расширяемый и постепенно внедряемый `WidgetStreamer`**.

---

## 📘 Контракт: **WidgetStreamer**  
*(заменяет `WidgetBatcher`, но начинается с простого режима)*

> **Цель**: обеспечить постепенно улучшающуюся загрузку виджетов — от простого batch-режима до потоковой передачи (streaming) с параллельной обработкой на бэке — при сохранении единой архитектуры и совместимости с Rails.

---

### 🔧 Общие принципы

1. **Единый endpoint**: `/widgets/stream` — поддерживает **оба режима**:  
   - `mode=batch` → отдаёт JSON с `{ widget1: html, widget2: html }`  
   - `mode=stream` → отдаёт NDJSON поток

2. **Автоматическое обнаружение поддержки streaming**:  
   Фронт проверяет `response.headers['Content-Type']` → если `application/x-ndjson` → парсит поток, иначе — обычный JSON.

3. **Расширяемость**:  
   Каждый виджет — отдельный **рендерер**, зарегистрированный в хэш-таблице.

4. **Производительность**:  
   Бэк **не дублирует загрузку контекста** — `target` (например, `data_mart:734`) загружается **один раз** на весь запрос.

5. **Безопасность**:  
   Все виджеты — только **рендеринг**, без побочных эффектов (no POST, no mutations).

---

### ⚙️ Фаза 1: Простой batch-режим (v1.1)

#### Фронт:
```js
// AsyncWidgetComponent вызывает
WidgetStreamer.add('counter_badge', { target: 'data_mart:734' });

// Через 50 мс → POST /widgets/stream
{
  "mode": "batch",
  "target": "data_mart:734",
  "widgets": ["counter_badge", "vault_status"]
}
```

#### Бэк (Rails):
```ruby
def stream
  target = resolve_target(params[:target]) # DataMart.find(734)
  widgets = params[:widgets]

  result = {}
  widgets.each do |name|
    result[name] = render_widget(name, target)
  end

  render json: result
end
```

→ **Просто, быстро, работает сегодня.**

---

### ⚙️ Фаза 2: Потоковый режим (v1.2)

#### Фронт (авто-переключение):
```js
const response = await fetch('/widgets/stream', { method: 'POST', body: JSON.stringify(payload) });

if (response.headers.get('content-type')?.includes('x-ndjson')) {
  // обрабатываем поток
  parseStream(response.body);
} else {
  // обычный JSON
  const data = await response.json();
  updateWidgets(data);
}
```

#### Бэк (Rails с streaming):
```ruby
def stream
  if params[:mode] == 'stream' || request.headers['Accept'] == 'application/x-ndjson'
    stream_widgets
  else
    batch_widgets
  end
end

private

def stream_widgets
  target = resolve_target(params[:target])

  response.headers['Content-Type'] = 'application/x-ndjson'
  response.headers['Transfer-Encoding'] = 'chunked'

  # Параллельная обработка (опционально)
  threads = params[:widgets].map do |name|
    Thread.new do
      sleep rand(0.01..0.1) # имитация разной сложности
      [name, render_widget(name, target)]
    end
  end

  # Отправка по мере готовности
  threads.each do |t|
    name, html = t.value
    response.stream.write({ widget: name, html: html }.to_json + "\n")
    response.stream.flush
  end
ensure
  response.stream.close
end
```

> **Параллелизм — опционален**: можно включить только для тяжёлых виджетов.

---

### 🧩 Архитектура рендереров (расширяемость)

```ruby
# app/services/widget_renderers.rb
class WidgetRenderers
  RENDERERS = {
    'counter_badge' => ->(target) { render_to_string(partial: 'widgets/counter_badge', locals: { target: }) },
    'vault_status'  => ->(target) { VaultChecker.status(target).html },
    'availability'  => ->(target) { AvailabilityService.new(target).html }
  }

  def self.render(name, target)
    RENDERERS[name]&.call(target) || "<!-- unknown widget: #{name} -->"
  end
end
```

→ Новый виджет = **одна строка в хэше**.

---

### 📁 Расположение в проекте

```
modia/
├── services/
│   └── widget_streamer.js   ← фронт: add(), flush(), parseStream()
└── components/
    └── async_widget_component.js  ← вызывает WidgetStreamer
```

На бэке:
```
app/
├── controllers/
│   └── widgets_controller.rb
├── services/
│   └── widget_renderers.rb
└── views/
    └── widgets/
        ├── _counter_badge.html.erb
        └── _vault_status.html.erb
```

---

### 🔄 Стратегия внедрения

| Этап | Действие | Результат |
|------|--------|----------|
| **v1.1** | Реализовать `mode=batch` + `AsyncWidgetComponent` | Ускорение рендеринга, уход от HTTP-вызовов в partials |
| **v1.2** | Добавить `mode=stream` + `ReadableStream` | Виджеты появляются по мере готовности |
| **v1.3** | Добавить параллельную обработку на бэке | Масштабирование под тяжёлые вычисления |
| **v2.0** | Использовать `/widgets/stream` как основной способ загрузки всего контента страницы | Путь к SPA без полного перехода |

---

### ✅ Преимущества подхода

- **Сегодня**: решаешь проблему из лога (медленный рендер, Vault-ошибки).
- **Завтра**: получаешь **streaming-архитектуру** для любых dynamic-блоков.
- **Послезавтра**: можешь отдавать **всю страницу как поток**:
  ```ndjson
  {"block":"header","html":"..."}
  {"block":"main","html":"..."}
  {"block":"sidebar","html":"..."}
  ```
- **Код расширяется**, но **не переписывается**.

---

## 🧪 Пример будущего использования (v2.0)

```html
<!-- Полная страница через streaming -->
<body>
  <div id="header" data-placeholder="Загрузка..."></div>
  <div id="main" data-placeholder="Загрузка..."></div>
  <script>
    WidgetStreamer.loadPage('data_mart:734', ['header', 'main', 'sidebar']);
  </script>
</body>
```

→ **Zero JSSPA**, но с SPA-подобной отзывчивостью.

