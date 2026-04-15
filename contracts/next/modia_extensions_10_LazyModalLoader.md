## 📘 Техническая спецификация: **LazyModalLoader** (режим `RemoteModalComponent`)

> **Фаза**: v1.1  
> **Цель**: отложить рендеринг модального окна до первого открытия и кэшировать его HTML на время сессии, чтобы избежать предварительной загрузки десятков модалок при открытии страницы.

### 🔧 Требования

1. **Автоматическое поведение** при наличии `data-component-url` в `RemoteModalComponent`.
2. **Первый клик**:
   - делает `fetch(url)`,
   - вставляет HTML,
   - вызывает `Modia.scan(modal)`,
   - **кэширует** HTML.
3. **Последующие клики**:
   - берёт HTML из кэша,
   - вызывает `Modia.scan(modal)` (если нужно),
   - показывает модалку.
4. **Сброс кэша** при:
   - `turbolinks:before-cache`,
   - ручном вызове `Modia.ModalCache.clear()`.
5. Поддержка **множества модалок** на одной странице.

### ⚙️ Интерфейс

```js
// Внутри RemoteModalComponent
class RemoteModalComponent extends BaseComponent {
  handleClick(e) {
    e.preventDefault();
    const cached = ModalCache.get(this.config.url);
    if (cached) {
      this.showFromCache(cached);
    } else {
      this.fetchAndCache();
    }
  }

  async fetchAndCache() {
    const html = await fetch(this.config.url).then(r => r.text());
    ModalCache.set(this.config.url, html);
    this.showFromCache(html);
  }
}

// Глобальный кэш
class ModalCache {
  static store = new Map();

  static get(key) { return this.store.get(key); }
  static set(key, value) { this.store.set(key, value); }
  static clear() { this.store.clear(); }
}
```

### ✅ Критерии проверки

- [ ] Модалка с `data-component-url` **не загружается** при инициализации страницы.
- [ ] Первое открытие → `fetch`, последующие → из кэша.
- [ ] Кэш сбрасывается при Turbolinks.
- [ ] Можно открыть разные модалки с разными URL — кэш не пересекается.

---

## 📌 Заключение

Эти три компонента **напрямую решают проблемы из лога**:

- **LazyModalLoader** → ускоряет загрузку страницы на **5–10 секунд** за счёт отложенной загрузки модалок.

Все три уровня **совместимы с текущей архитектурой Modia** и могут быть внедрены в **v1.1** без breaking changes.
