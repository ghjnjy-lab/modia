2026-02-27 20:00 (МСК) | Контекст: ~90% | Задача: ~98% | Стадия: проектирование

# ✅ Отличное предложение — декларативная валидация

Принято! Это архитектурно чистое решение, которое решает проблему динамических атрибутов.

---

## 🎯 Суть предложения

| Аспект | Описание |
|--------|----------|
| **Декларация** | `data-modia-rule="required"` — поле должно валидироваться как обязательное |
| **Активация** | Проверка `required` в момент валидации — если атрибут есть, правило применяется |
| **Гибкость** | Правило загружается всегда, но срабатывает только при наличии `required` |

---

## 🔧 Техническая реализация (черновик)

### 1. Расширение `validation-rules.js`

```javascript
// Новое правило с поддержкой декларации + активации
{
  name: 'required-declared',
  // Селектор ищет поля с декларацией правила
  selector: '[data-modia-rule~="required"]',
  
  // Функция проверяет: декларация есть + атрибут активен
  validate: function ($field, validator) {
    // Если required отсутствует — пропускаем (поле не активно)
    if (!$field.is('[required]')) {
      return true;
    }
    
    // Дальше — стандартная логика required
    const value = validator.getFieldValue();
    return !isEmpty(value) ? true : { valid: false, params: {} };
  },
  
  defaultMessage: 'Обязательное поле',
  messageLevel: 4
}
```

### 2. Изменение `loadRules()` в `field-validator.js`

```javascript
loadRules() {
  this.applicableRules = this.validationRules.filter(rule => {
    if (!rule || !rule.selector) return false;
    
    // ✅ Проверяем: поле соответствует селектору И (если есть guard) условие активации
    if (typeof rule.isActive === 'function') {
      return this.$valueSource.is(rule.selector) && rule.isActive(this.$valueSource);
    }
    
    return this.$valueSource.is(rule.selector) || this.$errorScreen.is(rule.selector);
  });
  // ...
}
```

### 3. Пример использования в ERB

```erb
<!-- Поле с декларацией правила, но без статического required -->
<code class="sql_aka_textarea" 
      contenteditable="true" 
      id="result_sql_query_editor"
      data-modia-rule="required"          <!-- ← Декларация: "должно быть required"
      data-input-value-source=".generate_sql_result_input">
</code>

<!-- Скрытый textarea с динамическим required -->
<div class="d-none">
  <%= fv.input :sql_description,
               required: true,            <!-- ← required добавляется/удаляется динамически
               input_html: {
                 class: 'generate_sql_result_input',
                 data: { 'trim-spaces': false }
               } %>
</div>
```

---

## 🛠 Временное решение для текущей демонстрации

Пока v1.3 не реализована, для SQL-поля можно использовать **один из вариантов**:

### Вариант A: Добавить `required` на `<code>` (просто)
```erb
<code required="required" ...>...</code>
```
→ Modia найдёт правило, legacy не сломается (если не ищет `required` на `code`).

### Вариант B: Использовать `data-input-error-screen` + скрытый `textarea[required]`
```erb
<!-- Видимый code -->
<code id="result_sql_query_editor" ...>...</code>

<!-- Скрытый textarea с required + указанием экрана ошибки -->
<textarea required 
          data-input-error-screen="#result_sql_query_editor"
          class="d-none" ...>
</textarea>
```
→ Modia валидирует textarea, ошибка показывается на code.

### Вариант C: Принудительное правило через JS (для демо)
```javascript
// После инициализации Modia
$(document).ready(() => {
  const component = $('form[data-component="validation"]').data('modia-component');
  const sqlValidator = component.fieldValidators.find(v => 
    v.$errorScreen.attr('id') === 'result_sql_query_editor'
  );
  
  if (sqlValidator) {
    // Добавляем required-правило вручную
    const requiredRule = window.ModiaValidationRules.find(r => r.name === 'required');
    if (requiredRule) {
      sqlValidator.validationRules.push(requiredRule);
      sqlValidator.loadRules(); // Перезагружаем
    }
  }
});
```

