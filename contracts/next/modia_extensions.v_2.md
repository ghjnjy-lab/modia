# 🧩 Modia Extensions Contract — `modia_extensions.md`

> **Цель**: расширить ядро Modia (v1.0) десятью архитектурными уровнями, необходимыми для поддержки сложных форм и динамических UI-блоков без спагетти-кода, с возможностью постепенного перехода от HTML-first к State-driven архитектуре.

---

## 📌 Общие принципы

- Все расширения **необязательны**: проект может использовать только нужные уровни.
- Совместимость с **Rails UJS, Turbolinks, `data-*` атрибутами** — обязательна.
- **HTML-first поддерживается на 100%**: все компоненты могут работать с сериализацией в `<input type="hidden" value='JSON'>`.
- **State-driven — опционален**, но стандартизирован: Domain Objects + `DomainBinder`.
- Каждый уровень — **отдельный модуль**, с чёткой ответственностью и публичным API.

---

## 🧱 Архитектурные уровни

| № | Уровень | Роль | Фаза |
|---|--------|------|------|
| 1 | **EventBus** | Глобальная шина событий с payload | v1.1 |
| 2 | **RemoteModalComponent** | Модальные окна с рендерингом через контроллер | v1.1 |
| 3 | **TemplateRegistry** | Централизованное управление шаблонами (встроенные + AJAX) | v1.1 |
| 4 | **AsyncWidgetComponent** | Асинхронная загрузка виджетов (счётчики, статусы, иконки) | v1.1 |
| 5 | **ErrorBoundaryComponent** | Изоляция ошибок в partials — падение одного виджета ≠ падение страницы | v1.1 |
| 6 | **Domain Layer** | Чистые бизнес-объекты (без DOM) | v1.2 |
| 7 | **DataTransportLayer** | Абстракция над AJAX (чтение и запись) | v1.2 |
| 8 | **StateReducer** | Управление валидными переходами состояния формы | v1.2 |
| 9 | **LazyModalLoader** | Отложенная инициализация + кэширование модалок | v1.1 (режим работы RemoteModal) |
| 10 | **Schema-Driven UI** | Генерация форм из декларативной схемы | v2.0 |

> **Примечание**: LazyModalLoader — не отдельный модуль, а **режим работы `RemoteModalComponent`**, обеспечивающий кэширование и lazy-загрузку.

---

## 🚀 Фаза 1: Foundation for Dynamic UI (v1.1)

### 1. EventBus
Заменяет `Container.setState(string)` на типизированные события:  
`EventBus.emit('tree:selected', { nodeIds: [...] });`

### 2. RemoteModalComponent
Поддерживает `data-component-url` → рендеринг модалки через контроллер + `Modia.scan()`.

### 3. TemplateRegistry
Регистрация шаблонов:  
`TemplateRegistry.register('card/where', (data) => `<div>...</div>`);`

### 4. AsyncWidgetComponent
Компонент для виджетов, зависящих от внешних HTTP-сервисов:
```html
<div data-component="async-widget" data-component-url="/widgets/counter">
  <span>Загрузка...</span>
</div>
```

### 5. ErrorBoundaryComponent
Обёртка, изолирующая падения дочерних компонентов:
```html
<div data-component="error-boundary" data-component-fallback="Недоступно">
  <div data-component="async-widget" ...></div>
</div>
```

---

## 🔄 Фаза 2: State-Driven Core (v1.2)

### 6. Domain Layer
Чистые классы без DOM:
```js
class SqlRule {
  addCondition(cond) { /* валидация + иммутабельность */ }
  toYaml() { /* чистая функция */ }
}
```

### 7. DataTransportLayer
Единая точка для HTTP:
```js
DataTransport.get('/api/fields', { table: 'users' });
DataTransport.post('/api/rules', rule.export());
```

### 8. StateReducer
Чистые функции переходов:
```js
function sqlFormReducer(state, action) {
  if (action.type === 'ADD_CONDITION' && !state.table) return state;
  // ...
}
```

---

## 📐 Поддержка производительности

### 9. LazyModalLoader (встроено в RemoteModalComponent)
- Запрос делается **только при первом открытии**.
- Результат **кэшируется** на время сессии.
- Совместим с Turbolinks и UJS.

---

## 🧪 Фаза 3: Declarative UI (v2.0)

### 10. Schema-Driven UI
Формы генерируются из JSON-схемы:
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
- [ ] LazyModalLoader кэширует HTML-ответ после первого запроса.
- [ ] Schema-Driven UI — опционален, не влияет на существующие компоненты.

---

## 📅 Стратегия внедрения

| Этап | Действие | Результат |
|------|---------|----------|
| **Сейчас** | Реализовать EventBus, RemoteModal, TemplateRegistry, AsyncWidget, ErrorBoundary | Мгновенное ускорение рендеринга, защита от падений |
| **Следующий модуль** | Вынести логику в Domain Object + компонент | Бизнес-логика вне DOM, покрыта тестами |
| **Позже** | Добавить StateReducer и DataTransport | Защита от invalid state, унификация AJAX |
| **v2.0** | Schema-Driven UI | Новые формы — без JS |

---

> **Modia — не SPA-фреймворк, а система для поддержки сложного UI в legacy-проектах.**  
> Эти расширения дают тебе путь от «работает» к «поддерживаемо», без полной переписки.

---  
**Дата контракта**: 2025-12-30  
**Автор**: разработчик 
