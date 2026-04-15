## 📘 Техническая спецификация: **Schema-Driven UI**

> **Фаза**: v2.0  
> **Цель**: обеспечить возможность автоматической генерации пользовательского интерфейса форм на основе декларативной схемы (JSON), чтобы новые разделы можно было создавать без написания JavaScript-кода, а только за счёт описания структуры данных и их источников.

---

### 🔧 Требования

1. **Декларативное описание UI** через JSON-схему, размещённую в HTML:
   ```html
   <script type="application/json" data-ui-schema="sql-check">
     {
       "type": "object",
       "properties": {
         "table": { "type": "select", "source": "tables" },
         "conditions": {
           "type": "array",
           "items": {
             "type": "object",
             "properties": {
               "field": { "type": "select", "source": "fields-of(table)" },
               "operator": { "type": "select", "enum": ["=", "!=", ">"] },
               "value": { "type": "string" }
             }
           }
         }
       }
     }
   </script>
   ```
2. **Поддержка источников данных**:
   - `source: "tables"` → `DataTransport.get('/api/tables')`
   - `source: "fields-of(table)"` → динамически зависит от значения поля `table`
3. **Автоматическая генерация UI**:
   - селекты, инпуты, списки карточек — рендерятся автоматически,
   - зависимости между полями — настраиваются через схему.
4. **Интеграция с существующими уровнями**:
   - использует **TemplateRegistry** для шаблонов карточек,
   - использует **DataTransportLayer** для получения опций,
   - может использовать **StateReducer** для управления состоянием.
5. **Совместимость с HTML-first**: если схема не задана — компонент не инициализируется.
6. **Валидация на лету**: поддержка валидационных правил (опционально, через JSON Schema или кастомные функции).

---

### ⚙️ Интерфейс

```js
// Компонент
class SchemaFormComponent extends BaseComponent {
  static componentName = 'schema-form';

  onStateChange() {
    const schemaEl = this.$el.find('[data-ui-schema]');
    if (!schemaEl.length) return;

    const schema = JSON.parse(schemaEl.text());
    this.formSchema = schema;
    this.renderForm(schema);
  }

  renderForm(schema) {
    // Рекурсивный рендер на основе типа:
    // - object → fieldset
    // - array → список + кнопка "Добавить"
    // - string → input
    // - select → select + загрузка источника
  }

  onFieldChange(fieldName, value) {
    // Обновить внутреннее состояние
    this.updateState(fieldName, value);
    
    // Перезагрузить зависимые поля
    this.refreshDependentFields(fieldName);
  }

  refreshDependentFields(changedField) {
    // Например: изменился "table" → перезагрузить "fields-of(table)"
    const deps = this.findDependentFields(changedField);
    deps.forEach(field => {
      const source = this.formSchema.properties[field].source;
      const resolvedUrl = this.resolveSourceUrl(source, this.state);
      Modia.DataTransport.get(resolvedUrl).then(options => {
        this.updateSelectOptions(field, options);
      });
    });
  }
}
```

---

### 🧩 Пример использования

```html
<div data-component="schema-form">
  <script type="application/json" data-ui-schema="sql-check">
    {
      "type": "object",
      "properties": {
        "table": {
          "type": "select",
          "label": "Таблица",
          "source": "/api/tables"
        },
        "conditions": {
          "type": "array",
          "label": "Условия",
          "items": {
            "type": "object",
            "properties": {
              "field": {
                "type": "select",
                "source": "/api/fields?table=${table}"
              },
              "operator": {
                "type": "select",
                "enum": ["=", "!=", ">"]
              },
              "value": {
                "type": "string"
              }
            }
          }
        }
      }
    }
  </script>

  <!-- Сгенерированный UI появится здесь -->
  <div data-form-container></div>

  <!-- Сериализация -->
  <input type="hidden" name="sql_check" data-schema-input>
</div>
```

После инициализации:
- Появляется селект «Таблица»,
- После выбора — подгружаются «Поля»,
- Кнопка «Добавить условие» → карточка с тремя полями.

---

### 🛡 Ограничения

- **Не заменяет кастомные компоненты**: если нужен специфичный UI (например, SQL-редактор) — пишется отдельный компонент.
- **Источники должны быть RESTful**: `/api/tables`, `/api/fields?table=X`.
- **Переменные в URL (`${table}`)** — минимальный шаблонизатор, только подстановка из состояния.
- **Пока без сложной валидации**: только required, enum, типы.

---

### ✅ Критерии проверки соответствия

- [ ] Компонент ищет `[data-ui-schema]` внутри себя.
- [ ] Поддерживает `type: object/array/string/select`.
- [ ] Загружает опции через `DataTransportLayer`.
- [ ] Поддерживает зависимости через параметризованные URL (`/api/fields?table=${table}`).
- [ ] Сериализует результат в `<input data-schema-input>`.
- [ ] Совместим с TemplateRegistry для рендеринга карточек.

---

### 📁 Расположение в проекте

```
modia/
├── components/
│   └── schema_form_component.js
└── services/
    └── schema_resolver.js   ← разрешение ${table} → значение
```

---

### 🔄 Стратегия внедрения

- **v2.0**: MVP — поддержка `object`, `array`, `select` с источниками.
- **v2.1**: кастомные рендереры, валидация, поддержка временных зон, дат.
- **v2.2**: генерация схемы из OpenAPI/Swagger → автоматические формы.

> **Важно**: это **долгосрочная цель**. На этапе v1.x достаточно компонентов + Domain.  
> Но архитектура Modia уже закладывает основу: `DataTransport`, `TemplateRegistry`, `EventBus` — всё это потребуется для Schema-Driven UI.

