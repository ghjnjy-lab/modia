
## 📘 Техническая спецификация: **Domain Layer** 

> **Фаза**: v1.2  
> **Цель**: вынести бизнес-логику (например, правила построения SQL-условий, валидацию карточек, генерацию схемы) из DOM-зависимых функций в чистые, тестируемые JavaScript-объекты, не зависящие от HTML, jQuery или глобального состояния.

---

### 🔧 Требования

1. **Чистые объекты без DOM**: Domain Object не обращается к `document`, `$`, `window`, `localStorage`.
2. **Иммутабельность предпочтительна**: методы возвращают новый объект или выбрасывают ошибку (не мутация in-place).
3. **Поддержка сериализации**:
   - `domain.export()` → plain object (POJO), совместимый с `JSON.stringify`
   - `DomainClass.from(schema)` → восстановление объекта из схемы
4. **Интеграция с компонентами**: компонент создаёт Domain Object и делегирует ему логику.
5. **Совместимость с HTML-first**: Domain Object может читать состояние из `<input value='JSON'>` и записывать обратно.
6. **Тестируемость**: объект можно `import` в unit-тест без браузера.

---

### ⚙️ Интерфейс

```js
// Базовый интерфейс (необязательный для наследования)
class DomainObject {
  export() { /* возвращает POJO */ }
  static from(schema) { /* создаёт экземпляр из схемы */ }
}
```

**Пример: `SqlCheck`**

```js
// domain/sql_check.js
export class SqlCheck {
  constructor(schema = {}) {
    this.type = schema.type || 'exact_value';
    this.params = Array.isArray(schema.params) ? schema.params : [];
    this.additionalContext = schema.additionalContext || {};
  }

  // Бизнес-логика: нельзя добавить два условия с одинаковым полем
  addCondition(cond) {
    if (this.params.some(p => p.field === cond.field)) {
      throw new Error(`Condition for field "${cond.field}" already exists`);
    }
    return new SqlCheck({
      ...this,
      params: [...this.params, cond]
    });
  }

  // Генерация схемы — чистая функция
  toYaml() {
    // ... сложная логика преобразования условий в YAML
    return yamlString;
  }

  // Сериализация
  export() {
    return {
      type: this.type,
      params: this.params,
      additionalContext: this.additionalContext
    };
  }

  // Восстановление
  static from(schema) {
    return new SqlCheck(schema);
  }
}
```

---

### 🧩 Пример интеграции с компонентом

```js
// components/sql_check_component.js
class SqlCheckComponent extends BaseComponent {
  onStateChange() {
    const input = this.$el.find('[data-schema-input]');
    const schema = JSON.parse(input.val() || '{}');
    this.domain = SqlCheck.from(schema);
  }

  addCondition(e) {
    try {
      const newDomain = this.domain.addCondition(e.detail);
      this.domain = newDomain;
      this.$el.find('[data-schema-input]').val(JSON.stringify(newDomain.export()));
      this.renderYamlPreview();
    } catch (err) {
      toastr.error(err.message);
    }
  }

  renderYamlPreview() {
    this.$el.find('.yaml-preview').text(this.domain.toYaml());
  }
}
```

> **Важно**: вся логика — в `SqlCheck`, компонент — только адаптер.

---

### 🛡 Ограничения

- **Domain Object не знает о UI**: не вызывает `toastr`, `alert`, `show/hide`.
- **Ошибка = исключение или валидный результат**: не использует `console.error`.
- **Не зависит от глобальных переменных**: все данные — через конструктор или методы.
- **Не вызывает AJAX**: если нужен HTTP — через `DataTransportLayer` (отдельный сервис).

---

### ✅ Критерии проверки соответствия

- [ ] Domain Object — чистый класс без DOM-зависимостей.
- [ ] Поддерживает `export()` и `from(schema)`.
- [ ] Бизнес-правила реализованы внутри объекта.
- [ ] Можно юнит-тестировать без браузера.
- [ ] Компонент делегирует логику Domain Object.
- [ ] Совместимость: можно читать/писать в `<input type="hidden" value='JSON'>`.

---

### 📁 Расположение в проекте

```
modia/
├── domain/                     ← новые Domain Objects
│   ├── sql_check.js
│   ├── sql_query.js
│   └── schema_rule.js
└── components/
    └── sql_check_component.js  ← использует SqlCheck
```

> **Примечание**: `domain/` — опциональный каталог. Проект может не использовать Domain Layer.

---

### 🔄 Миграционная стратегия

1. Выделить логику из текущих файлов (например, `sql_constructor.js`) в `SqlCheck`.
2. Написать unit-тесты для `SqlCheck.addCondition()`, `toYaml()`.
3. Создать `SqlCheckComponent`, который использует Domain Object.
4. Постепенно заменить глобальные функции на компонент + Domain.
5. Повторить для других модулей (например, генерация `WHERE`, `JOIN`, `ORDER BY`).

