
## 📘 Техническая спецификация: **StateReducer**

> **Фаза**: v1.2  
> **Цель**: обеспечить чёткое управление переходами состояния сложных форм (например, SQL-конструкторов), запрещая недопустимые комбинации (например, добавление условия без выбранной таблицы) и делая поведение предсказуемым и тестируемым.

---

### 🔧 Требования

1. **Чистые функции без побочных эффектов**: редьюсер принимает текущее состояние и действие — возвращает новое состояние или тот же объект (если действие игнорируется).
2. **Поддержка типизированных действий**: каждое действие — объект с полем `type`, например:  
   ```js
   { type: 'SET_TABLE', payload: { guid: '...' } }
   { type: 'ADD_CONDITION', payload: { field: '...', operator: '=', value: '...' } }
   ```
3. **Защита от недопустимых состояний**: редьюсер отклоняет действия, которые привели бы к невалидной форме.
4. **Совместимость с Domain Objects**: редьюсер может использовать Domain-логику для валидации.
5. **Интеграция с компонентами**: компонент диспатчит действия → обновляет состояние → перерендеривает UI.
6. **Тестируемость**: редьюсер можно тестировать как чистую функцию.

---

### ⚙️ Интерфейс

```js
/**
 * Редьюсер — чистая функция
 * @param {Object} state — текущее состояние формы
 * @param {Object} action — действие с type и payload
 * @returns {Object} новое состояние
 */
function sqlCheckReducer(state, action) {
  switch (action.type) {
    case 'SET_TABLE':
      return {
        ...state,
        selectedTable: action.payload,
        conditions: [] // сброс условий при смене таблицы
      };

    case 'ADD_CONDITION':
      if (!state.selectedTable) {
        // Игнорируем — нельзя добавить условие без таблицы
        return state;
      }
      // Передаём валидацию в Domain Object
      const newConditions = new SqlConditions(state.conditions).add(action.payload).export();
      return { ...state, conditions: newConditions };

    default:
      return state; // игнор неизвестных действий
  }
}
```

---

### 🧩 Пример интеграции с компонентом

```js
class SqlCheckComponent extends BaseComponent {
  onStateChange() {
    // Восстановление из <input>
    const schema = JSON.parse(this.$el.find('[data-schema-input]').val() || '{}');
    this.state = {
      selectedTable: schema.table || null,
      conditions: schema.conditions || []
    };
  }

  // Обработчик клика по "Добавить условие"
  handleAddCondition(e) {
    const action = {
      type: 'ADD_CONDITION',
      payload: e.detail
    };

    const newState = sqlCheckReducer(this.state, action);
    
    if (newState !== this.state) {
      this.state = newState;
      this.syncToInput();      // обновить <input>
      this.renderPreview();    // обновить UI
    }
    // если newState === this.state → действие проигнорировано
  }

  syncToInput() {
    this.$el.find('[data-schema-input]').val(JSON.stringify(this.state));
  }
}
```

> **Преимущество**: логика переходов **не размазана по обработчикам**, а централизована.

---

### 🛡 Ограничения

- **Не заменяет Domain Object**: редьюсер отвечает только за **структурные переходы**, а валидацию бизнес-правил делегирует Domain.
- **Не хранит состояние**: состояние живёт в компоненте или в отдельном контейнере.
- **Не вызывает побочные эффекты**: никаких `fetch`, `alert`, `EventBus.emit` внутри редьюсера.

---

### ✅ Критерии проверки соответствия

- [ ] Редьюсер — чистая функция.
- [ ] Поддерживает действия с `type` и `payload`.
- [ ] Запрещает недопустимые переходы (возвращает прежнее состояние).
- [ ] Может использовать Domain Objects для глубокой валидации.
- [ ] Тестируется как `expect(reducer(...)).toEqual(...)`.
- [ ] Совместим с существующим способом хранения состояния (`<input value='JSON'>`).

---

### 📁 Расположение в проекте

```
modia/
├── reducers/                   ← опциональный каталог
│   ├── sql_check_reducer.js
│   └── form_reducer.js
└── components/
    └── sql_check_component.js  ← использует редьюсер
```

> **Примечание**: использование редьюсеров — **опционально**. Простые формы могут обходиться без них.

---

### 🔄 Миграционная стратегия

1. Для новых сложных форм (`v1.2+`) ввести редьюсер.
2. Начать с форм, где есть **зависимые поля** (например: выбор таблицы → доступные поля → условия).
3. Постепенно вынести логику из `regulated_queries.js`, `sql_constructor.js` в редьюсер + Domain.
4. Добавить unit-тесты на недопустимые переходы.

