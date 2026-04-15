## 📘 Техническая спецификация: **DataTransportLayer**

> **Фаза**: v1.2  
> **Цель**: обеспечить унифицированную, тестируемую и расширяемую абстракцию над HTTP-запросами (чтение и запись), чтобы компоненты и Domain Objects могли взаимодействовать с бэкендом без прямого использования `fetch`, `Rails.ajax` или глобальных обработчиков ошибок.

---

### 🔧 Требования

1. **Единая точка входа** для всех HTTP-операций: `GET`, `POST`, `PUT`, `DELETE`.
2. **Поддержка как чтения, так и записи**:
   - `get(url, params?)` → читает данные (например, список полей для селекта),
   - `post(url, data)` → отправляет данные (например, сохранение формы).
3. **Интеграция с Rails**:
   - автоматическая отправка CSRF-токена при записи,
   - поддержка `X-Requested-With: XMLHttpRequest`.
4. **Безопасность**:
   - обработка ошибок через `Promise.reject`, а не `console.error`,
   - не подавляет ошибки — делегирует их вызывающему коду.
5. **Тестируемость**:
   - можно замокать в unit-тестах (`DataTransport.get = mockFn`),
   - не зависит от `window` или `document`.
6. **Расширяемость**:
   - можно заменить реализацию (например, с `Rails.ajax` на `fetch`) без изменения вызывающего кода.

---

### ⚙️ Интерфейс

```js
// Глобальный доступ
window.Modia.DataTransport = {
  /**
   * Выполняет GET-запрос
   * @param {string} url
   * @param {Object} [params] — объект для query-строки
   * @returns {Promise<any>}
   */
  get(url, params = {}),

  /**
   * Выполняет POST-запрос с JSON-телом
   * @param {string} url
   * @param {Object} data — сериализуемый объект
   * @returns {Promise<any>}
   */
  post(url, data),

  /**
   * Выполняет PUT/PATCH/DELETE (опционально)
   * @param {string} method — 'PUT', 'PATCH', 'DELETE'
   * @param {string} url
   * @param {Object} [data]
   * @returns {Promise<any>}
   */
  request(method, url, data)
};
```

**Пример реализации (на основе Rails.ajax):**

```js
const csrfToken = document.querySelector('meta[name="csrf-token"]')?.getAttribute('content');

export const DataTransport = {
  get(url, params = {}) {
    const query = new URLSearchParams(params).toString();
    const fullUrl = query ? `${url}?${query}` : url;
    return Rails.ajax({
      url: fullUrl,
      type: 'GET',
      dataType: 'json'
    });
  },

  post(url, data) {
    return Rails.ajax({
      url: url,
      type: 'POST',
      dataType: 'json',
      contentType: 'application/json',
      headers: csrfToken ? { 'X-CSRF-Token': csrfToken } : {},
      data: JSON.stringify(data)
    });
  }
};
```

---

### 🧩 Пример использования

#### В компоненте (чтение опций для селекта):

```js
class DynamicSelectComponent extends BaseComponent {
  async onOpen() {
    try {
      const options = await Modia.DataTransport.get('/api/fields', {
        table: this.config.sourceTable
      });
      this.renderOptions(options);
    } catch (err) {
      this.showError('Не удалось загрузить список полей');
    }
  }
}
```

#### В Domain Object (валидация через бэк):

```js
class SqlCheck {
  async validateUniqueness(name) {
    const response = await Modia.DataTransport.get('/api/checks/validate', {
      mnemonic: name
    });
    if (response.exists) {
      throw new Error('Такое имя уже используется');
    }
    return true;
  }
}
```

> **Важно**: Domain Object может использовать `async`, но компонент решает, как обрабатывать ошибку (например, показать `toastr`).

---

### 🛡 Ограничения

- **Не обрабатывает UI**: не вызывает `toastr`, `alert`, не блокирует экран.
- **Не кэширует ответы**: кэширование — ответственность вызывающего кода или отдельного сервиса.
- **Не парсит HTML**: только JSON. Для HTML-рендера используется `RemoteModalComponent`.

---

### ✅ Критерии проверки соответствия

- [ ] Интерфейс включает `get`, `post`, `request`.
- [ ] Автоматически добавляет CSRF-токен при записи.
- [ ] Возвращает `Promise`, а не использует callback.
- [ ] Поддерживает query-параметры в `get`.
- [ ] Совместим с Rails UJS и Turbolinks.
- [ ] Можно замокать в тесте без DOM.

---

### 📁 Расположение в проекте

```
modia/
└── services/
    └── data_transport.js   ← export { DataTransport }
```

Регистрация в `index.js`:
```js
import { DataTransport } from './services/data_transport.js';
window.Modia.DataTransport = DataTransport;
```

---

### 🔄 Миграционная стратегия

1. Добавить `DataTransport` в ядро.
2. В новых компонентах использовать его вместо `$.ajax` или `fetch`.
3. Постепенно рефакторить старые файлы (`regulated_queries.js`, `sql_constructor.js`):
   - заменить `$.ajax({ url: ..., type: 'GET' })` → `DataTransport.get(url, params)`,
   - вынести логику валидации из обработчиков в Domain Objects.
4. Позже — ввести `DataTransport.request('POST', ...)` для единообразия.

