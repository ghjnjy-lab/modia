modia_extensions_8_AsyncWidgetComponent.md


## 📘 Техническая спецификация: **AsyncWidgetComponent**

> **Фаза**: v1.1  
> **Цель**: обеспечить асинхронную загрузку динамических виджетов (счётчиков, статусов, иконок), которые зависят от внешних HTTP-сервисов, чтобы не блокировать рендеринг страницы и изолировать сбои.

### 🔧 Требования

1. **Декларативная инициализация** через `data-component="async-widget"`.
2. **Поддержка URL-источника**: `data-component-url="/widgets/count"`.
3. При инициализации:
   - показывает **заглушку** (`data-component-loading="Загрузка..."`),
   - делает `DataTransport.get(url)`,
   - при успехе — рендерит результат через `TemplateRegistry.render('widget', data)`,
   - при ошибке — показывает `data-component-error="Недоступно"`.
4. **Кэширование ответа** на 60 секунд (настраиваемо через `data-component-cache="30"`).
5. **Интеграция с EventBus**: после загрузки эмитит `widget:loaded`.

### ⚙️ Интерфейс

```html
<div
  data-component="async-widget"
  data-component-url="/widgets/badge?target=734"
  data-component-loading="Счётчик..."
  data-component-error="—"
  data-component-cache="60">
  <!-- fallback content (optional) -->
  <span>—</span>
</div>
```

```js
class AsyncWidgetComponent extends BaseComponent {
  static componentName = 'async-widget';

  onStateChange() {
    this.renderLoading();
    this.loadContent();
  }

  async loadContent() {
    if (this.isCached()) {
      this.renderFromCache();
      return;
    }

    try {
      const data = await Modia.DataTransport.get(this.config.url);
      this.cache(data);
      this.render(data);
      Modia.EventBus.emit('widget:loaded', { key: this.config.url, data });
    } catch (err) {
      this.renderError();
    }
  }

  render(data) {
    const html = Modia.TemplateRegistry.render('widget/badge', data);
    this.$el.html(html);
  }
}
```

### ✅ Критерии проверки

- [ ] Не делает запрос при отсутствии `data-component-url`.
- [ ] Показывает загрузку → данные → ошибку в правильной последовательности.
- [ ] Кэширует ответ и не делает повторных запросов в течение TTL.
- [ ] Совместим с Turbolinks — сбрасывает кэш при `turbolinks:before-cache`.

---

- **AsyncWidgetComponent** → убирает `HTTP::ConnectionError` из рендеринга,
Все три уровня **совместимы с текущей архитектурой Modia** и могут быть внедрены в **v1.1** без breaking changes.
