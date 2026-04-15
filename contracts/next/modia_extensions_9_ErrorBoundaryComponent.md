## 📘 Техническая спецификация: **ErrorBoundaryComponent**

> **Фаза**: v1.1  
> **Цель**: изолировать ошибки в дочерних компонентах (включая падения AJAX, исключения в DOM), чтобы сбой одного виджета не ломал всю страницу.

### 🔧 Требования

1. **Обёртка через `data-component="error-boundary"`**.
2. **Указывает fallback-контент**: `data-component-fallback="Недоступно"`.
3. **Перехватывает**:
   - исключения в обработчиках событий дочерних элементов,
   - ошибки `fetch`/`DataTransport` внутри дочерних компонентов (через `EventBus.on('error')`),
   - ошибки при рендере (через `try/catch` в `onStateChange`).
4. При ошибке:
   - заменяет содержимое на fallback,
   - логирует ошибку в консоль (только в dev),
   - не останавливает выполнение других компонентов.

### ⚙️ Интерфейс

```html
<div data-component="error-boundary" data-component-fallback="Счётчик недоступен">
  <div data-component="async-widget" data-component-url="/widgets/badge?target=734"></div>
</div>
```

```js
class ErrorBoundaryComponent extends BaseComponent {
  static componentName = 'error-boundary';

  constructor(element) {
    super(element);
    this.originalHtml = this.$el.html();
    this.$el.on('error', this.handleError.bind(this)); // делегирование
  }

  handleError(event) {
    event.stopPropagation();
    this.renderFallback();
  }

  renderFallback() {
    this.$el.html(`<span class="error-fallback">${this.config.fallback || ''}</span>`);
  }
}
```

> **Примечание**: дочерние компоненты должны эмитить `error` через `EventBus.emit('error', err)` или бросать исключение в синхронном коде.

### ✅ Критерии проверки

- [ ] Не ломает страницу при ошибке в дочернем компоненте.
- [ ] Показывает fallback только для своей области.
- [ ] Работает как с `AsyncWidgetComponent`, так и с кастомными компонентами.
- [ ] Не влияет на производительность (нет навязчивого `try/catch` в циклах).

---

## 📌 Заключение

Эти три компонента **напрямую решают проблемы из лога**:

- **ErrorBoundaryComponent** → предотвращает падение страницы при ошибках,

Все три уровня **совместимы с текущей архитектурой Modia** и могут быть внедрены в **v1.1** без breaking changes.
