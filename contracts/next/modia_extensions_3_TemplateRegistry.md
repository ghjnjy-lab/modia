## 📘 Техническая спецификация: **TemplateRegistry**

> **Фаза**: v1.1  
> **Цель**: заменить хранение HTML-шаблонов в DOM (`[data-template="..."]`) на централизованный, тестируемый и кэшируемый реестр шаблонов, поддерживающий как встроенные (JS), так и внешние (AJAX) источники.

---

### 🔧 Требования

1. **Поддержка двух типов шаблонов**:
   - **Встроенные**: функции или строки, регистрируемые в JS.
   - **Внешние**: HTML-фрагменты, загружаемые по URL (например, `/templates/where_card`).
2. **Автоматическое кэширование** внешних шаблонов после первого запроса.
3. **Декларативная привязка** к компонентам через `data-component-template="card/where"` **или** `data-component-template-url="/templates/where_card"`.
4. **Совместимость с HTML-first**: если шаблон не найден в реестре — fallback на `[data-template="..."]`.
5. **Безопасность**: шаблоны не исполняются как JS (только как строки → `innerHTML`).
6. **Интеграция с RemoteModalComponent**: он может использовать `TemplateRegistry.render()` для вставки контента.

---

### ⚙️ Интерфейс

```js
// Глобальный доступ
window.Modia.TemplateRegistry = {
  /**
   * Регистрирует встроенный шаблон
   * @param {string} key — например, 'card/where'
   * @param {Function|String} template — (data) => `<div>...</div>`
   */
  register(key, template),

  /**
   * Рендерит шаблон по ключу
   * @param {string} key
   * @param {Object} [data] — данные для подстановки
   * @returns {string} HTML
   */
  render(key, data = {}),

  /**
   * Получает шаблон (внутреннее API)
   * @param {string} key
   * @returns {Promise<Function>} — resolved template function
   */
  get(key)
};
```

---

### 🧩 Пример использования

#### Регистрация встроенного шаблона (в `index.js` или отдельном файле):

```js
Modia.TemplateRegistry.register('card/where', (data) => `
  <div data-element="piece" data-field="${data.field}">
    <code>${data.field} ${data.operator} ${data.value}</code>
    <a href="#" class="card_destroy_button">×</a>
  </div>
`);
```

#### Использование в компоненте:

```js
class WhereCardList extends BaseComponent {
  addCard(data) {
    const html = Modia.TemplateRegistry.render('card/where', data);
    this.$el.find('[data-container="where"]').append(html);
  }
}
```

#### Использование внешнего шаблона (AJAX):

```html
<button
  data-component="remote-modal"
  data-component-template-url="/templates/where_card_v2"
  data-component-target="#modal-container">
  Открыть
</button>
```

Внутри `RemoteModalComponent`:
```js
const html = await Modia.TemplateRegistry.renderFromUrl(url, data);
target.innerHTML = html;
```

> **Примечание**: `renderFromUrl` — внутренний метод, но можно интегрировать его в `render()` при передаче URL.

---

### 🛡 Ограничения

- **Шаблоны не могут содержать `<script>`** — при рендере выполняется `DOMPurify.sanitize()` (опционально) или простой `stripScripts`.
- **Внешние шаблоны кэшируются на время сессии** — нет механизма инвалидации (пока).
- **Нет поддержки шаблонизаторов (Handlebars, Mustache)** — только простые функции или строковые интерполяции.
- **Не заменяет Rails-паршалы** — это альтернатива для динамических фрагментов.

---

### ✅ Критерии проверки соответствия

- [ ] `register()` принимает функцию или строку.
- [ ] `render()` вызывает registered function с `data`.
- [ ] Поддержка `data-component-template` и `data-component-template-url`.
- [ ] Fallback на `[data-template]`, если шаблон не зарегистрирован.
- [ ] Внешние шаблоны кэшируются после первого запроса.
- [ ] Нет XSS: `<script>` и `on*` атрибуты удаляются.
- [ ] Совместимость: работает в `RemoteModalComponent` и `CardList`-подобных компонентах.

---

### 📁 Расположение в проекте

```
modia/
└── services/
    └── template_registry.js   ← export { TemplateRegistry }
```

Регистрация в `index.js`:
```js
import { TemplateRegistry } from './services/template_registry.js';
window.Modia.TemplateRegistry = TemplateRegistry;
```

---

### 🔄 Миграционная стратегия

1. Добавить `TemplateRegistry` в ядро.
2. В новых модулях (`v1.1+`) регистрировать шаблоны через `TemplateRegistry.register()`.
3. Постепенно рефакторить `dqf_check_constructor.js`, `sql_constructor.js`:
   - вынести `.html()` шаблоны в `TemplateRegistry`,
   - заменить `template.html()` на `TemplateRegistry.render()`.

