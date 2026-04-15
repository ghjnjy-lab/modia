## Требования к контракту:
- ✅ Независимость от смежных контрактов (FieldValidator, FieldErrorRenderer)
- ✅ Чистая конфигурация (без DOM, событий, рендеринга)
- ✅ Поддержка 5-уровневой иерархии сообщений
- ✅ Расширяемость (новые правила без изменения ядра)
- ✅ Логирование уровней ошибок

---

# 📜 Контракт: Validation Rules Configuration

**Файл:** `contracts/actual/260220-config-validation-rules.md`  
**Версия:** 1.0.0  
**Дата:** 2026-02-20  
**Статус:** Требует утверждения → Реализация → contracts/done/

---

## 🎯 Назначение

`validation-rules.js` — **единственный источник истины** для всех правил валидации.

**Ключевые принципы:**
| Принцип | Описание |
|---------|----------|
| ✅ Чистая конфигурация | Нет импортов DOM-сервисов, нет логики рендеринга |
| ✅ Интерфейс > Реализация | FieldValidator зависит от интерфейса `ValidationRule`, не от файла |
| ✅ Самодостаточность | Каждое правило содержит всё для своей работы |
| ✅ Расширяемость | Новое правило = добавить объект в массив |
| ✅ Обратная совместимость | Поддержка legacy-шаблонов через `templateId` |

---

## 🔑 Интерфейс правила

```javascript
/**
 * @typedef {Object} ValidationRule
 * @property {string} name - Уникальное имя (kebab-case)
 * @property {string} selector - CSS-селектор для отбора полей
 * @property {Function} validate - Функция валидации: ($field, validator) → boolean|{valid, params}
 * @property {string} [templateId] - ID legacy-шаблона (уровень 3 иерархии)
 * @property {string|Function} [defaultMessage] - Сообщение по умолчанию (уровень 4)
 * @property {number} [messageLevel] - Приоритет сообщения (3-5, для логирования)
 * @property {Object} [params] - Параметры для подстановки в сообщение
 */
```

---

## 📦 Структура файла

```
modia/configurations/validation-rules.js
├── Helper functions (чистые, без зависимостей)
│   └── isEmpty(value)
│   └── formatMessage(template, params)
│
├── Rule definitions (массив объектов)
│   ├── required
│   ├── maxLength
│   ├── format
│   ├── ajax
│   └── custom...
│
└── Export (named + default)
```

---

## 🧩 Требования к каждому правилу

| Поле | Тип | Обязательное | Описание |
|------|-----|--------------|----------|
| `name` | string | ✅ Да | Уникальное имя (kebab-case), используется для `data-error-text-{name}` |
| `selector` | string | ✅ Да | CSS-селектор для отбора полей |
| `validate($field, validator)` | Function | ✅ Да | Логика проверки, возвращает `true` или `{valid: false, params: {}}` |
| `templateId` | string | ⚠️ Рекомендуется | ID legacy-шаблона для обратной совместимости |
| `defaultMessage` | string\|Function | ⚠️ Рекомендуется | Сообщение если шаблон не найден |
| `messageLevel` | number | ⚠️ Опционально | Уровень для логирования (3=warn, 4-5=error) |

---

## 🔄 Иерархия сообщений (5 уровней)

```
┌─────────────────────────────────────────────────────────────────┐
│  УРОВЕНЬ 1: Inline-атрибут на поле                              │
│  data-error-text-{ruleName}                                     │
├─────────────────────────────────────────────────────────────────┤
│  УРОВЕНЬ 2: Шаблон в контейнере                                 │
│  .error-templates [data-rule="{ruleName}"]                      │
├─────────────────────────────────────────────────────────────────┤
│  УРОВЕНЬ 3: Отдельные шаблоны (legacy) ← templateId из правила  │
│  #error_span, #max_length_error_span, etc.                      │
├─────────────────────────────────────────────────────────────────┤
│  УРОВЕНЬ 4: Сообщение по умолчанию ← defaultMessage из правила  │
│  'This field is required'                                       │
├─────────────────────────────────────────────────────────────────┤
│  УРОВЕНЬ 5: Fallback (в FieldValidator)                         │
│  'Field error'                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Логирование по уровням:**
| Уровень | Логирование | Действие |
|---------|-------------|----------|
| 1-2 | ❌ Без логов | Штатная работа |
| 3 | ⚠️ Warning | Рекомендация миграции на уровень 2 |
| 4-5 | ❌ Error | Требуется исправление конфигурации |

---

## 🛠 Helper Functions (внутри файла)

```javascript
/**
 * Проверяет, является ли значение пустым
 * @param {*} value - Значение для проверки
 * @returns {boolean}
 */
function isEmpty(value) {
  if (value === null || value === undefined) return true;
  if (typeof value === 'string' && value.trim() === '') return true;
  if (Array.isArray(value) && value.length === 0) return true;
  if (Array.isArray(value) && value.every(v => isEmpty(v))) return true;
  return false;
}

/**
 * Форматирует сообщение с подстановкой параметров
 * @param {string} template - Шаблон сообщения
 * @param {Object} params - Параметры для подстановки
 * @returns {string}
 */
function formatMessage(template, params) {
  if (!template || !params) return template;
  
  return template.replace(/__\w+__/gi, match => {
    const key = match.replace(/__/g, '').toLowerCase();
    const paramKey = Object.keys(params).find(k => k.toLowerCase() === key);
    return paramKey !== undefined ? params[paramKey] : match;
  });
}
```

**Правила для helpers:**
- ❌ Нет импортов из других модулей
- ❌ Нет DOM-манипуляций
- ❌ Нет зависимостей от FieldValidator/FieldErrorRenderer
- ✅ Чистые функции (input → output)

---

## 📋 Примеры правил

### Пример 0:  использование jQuery

```javascript
{
  name: 'required',
  selector: '[required]',
  templateId: 'error_span',
  defaultMessage: 'Обязательное поле',
  messageLevel: 4,
  
  validate($field, validator) {
    let value = validator.getFieldValue();
    
    // jQuery-методы для работы с массивами
    if (!Array.isArray(value)) {
      value = [value];
    }
    
    const hasFilledValue = value.some(val => !isEmpty(val));
    
    return hasFilledValue ? true : { valid: false, params: {} };
  }
}
```

### Правило 1: Required

```javascript
{
  name: 'required',
  selector: '[required]',
  templateId: 'error_span',
  defaultMessage: 'Обязательное поле',
  messageLevel: 4,
  
  validate($field, validator) {
    let value = validator.getFieldValue();
    
    // Преобразуем в массив для единообразной обработки
    if (!Array.isArray(value)) {
      value = [value];
    }
    
    // Проверяем, есть ли хотя бы одно непустое значение
    const hasFilledValue = value.some(val => !isEmpty(val));
    
    return hasFilledValue ? true : { valid: false, params: {} };
  }
}
```

### Правило 2: MaxLength 

```javascript
{
  name: 'max-length',
  selector: '[data-max-length]',
  templateId: 'max_length_error_span',
  defaultMessage: 'Максимальная длина: __COUNT__ символов',
  messageLevel: 4,
  
  validate($field, validator) {
    const maxLength = parseInt($field.data('max-length'), 10);
    const value = validator.getFieldValue();
    
    // Для массива — проверяем сумму длин
    const values = Array.isArray(value) ? value : [value];
    const totalLength = values.reduce((sum, v) => sum + (v?.length || 0), 0);
    
    if (totalLength > maxLength) {
      return { 
        valid: false, 
        params: { count: maxLength, current: totalLength } 
      };
    }
    
    return true;
  }
}
```

### Правило 3: Format (Regex) (задел на будущее)

```javascript
{
  name: 'format',
  selector: '[data-format]',
  templateId: 'format-error-span',
  defaultMessage: 'Неверный формат поля',
  messageLevel: 4,
  
  validate($field, validator) {
    const pattern = $field.data('format');
    if (!pattern) return true;
    
    const value = validator.getFieldValue();
    const values = Array.isArray(value) ? value : [value];
    
    const regex = new RegExp(pattern);
    const isValid = values.every(v => !v || regex.test(v));
    
    if (!isValid) {
      return { valid: false, params: { format: pattern } };
    }
    
    return true;
  }
}
```

### Правило 4: AJAX (задел на будущее)

```javascript
{
  name: 'ajax',
  selector: '[data-ajax-validate]',
  templateId: 'ajax-error-span',
  defaultMessage: 'Проверка не пройдена',
  messageLevel: 4,
  
  validate($field, validator) {
    const url = $field.data('ajax-validate');
    if (!url) return true;
    
    // ⚠️ AJAX валидация требует асинхронной поддержки
    // Пока возвращаем true, реализация в v1.3+
    return true;
  }
}
```

---

## 🔌 Зависимости

| Модуль | Тип | Назначение |
|--------|-----|------------|
| ✅ jQuery | Внешняя | DOM-методы, селекторы, утилиты |
| ❌ FieldValidator | Нет | Не импортирует |
| ❌ FieldErrorRenderer | Нет | Не импортирует |
| ❌ ValidationComponent | Нет | Не импортирует |
| ❌ logger | Нет | Не импортирует |
| ✅ (внутренние helpers) | Да | `isEmpty()`, `formatMessage()` |

**Экспорт:**
```javascript
export const validationRules = [...];
export default validationRules;
export { isEmpty, formatMessage }; // Для тестов
```

---

## ⚠️ Ограничения и правила

| Правило | Описание |
|---------|----------|
| ❌ Нет импортов из `modia/` | Кроме внутренних helpers |
| ❌ Нет DOM-манипуляций | Чистая конфигурация |
| ❌ Нет событий | Никаких `addEventListener`, `$.on()` |
| ❌ Нет состояния | Никаких глобальных переменных |
| ✅ kebab-case для `name` | Соответствует `data-error-text-{name}` |
| ✅ Уникальные `name` | Проверка при code review |
| ✅ `validate()` без побочных эффектов | Только проверка, нет мутаций |

---

## 🧪 Критерии проверки

| Проверка | Статус |
|----------|--------|
| [ ] Каждое правило имеет уникальное `name` | ⏳ |
| [ ] `selector` корректно отбирает поля | ⏳ |
| [ ] `validate()` не вызывает побочных эффектов | ⏳ |
| [ ] `templateId` соответствует legacy-шаблонам | ⏳ |
| [ ] `defaultMessage` возвращает HTML или строку | ⏳ |
| [ ] Нет импортов из `modia/services/` или `modia/components/` | ⏳ |
| [ ] Helpers — чистые функции | ⏳ |
| [ ] Поддержка массивов полей (`name='tags[]'`) | ⏳ |
| [ ] Поддержка `contenteditable` | ⏳ |
| [ ] Параметры подстановки в сообщениях (`__COUNT__`) | ⏳ |

---

## 📁 Структура примеров (для тестов)

```
examples/configurations/validation-rules/
├── test-01-required.html      ← Правило required
├── test-02-max-length.html    ← Правило maxLength
├── test-03-format.html        ← Правило format
├── test-04-arrays.html        ← Массивы полей
└── test-05-custom.html        ← Кастомные правила
```

---

## 🔄 План расширения

| Версия | Правила | Примечание |
|--------|---------|------------|
| v1.2 | `required` | Базовая реализация |
| v1.3 | `required`, `max-length`, `format` | Расширенный набор |
| v1.4 | + `ajax`, `min-length`, `pattern` | Полная поддержка |
| v2.0 | + кастомные правила через API | Динамическая регистрация |

---

## 📚 Связанная документация

| Файл | Назначение |
|------|------------|
| `contracts/actual/260220-services-field-validator.md` | Интерфейс ValidationRule |
| `contracts/actual/260220-services-field-error-renderer.md` | Рендеринг ошибок |
| `contracts/actual/components-validation.md` | ValidationComponent |
| `docs/service/field-validator.md` | User Guide |
| `api/service/field-validator.md` | API Reference |

---

**Последнее обновление:** 2026-02-20  
**Версия контракта:** 1.0.0  
**Следующий шаг:** Утверждение → Рефакторинг `validation-rules.js` → Тесты → Документация

---

## 🤔 Вопросы для обсуждения перед утверждением

1. **Нужен ли `messageLevel` в правиле?** Или определять уровень по наличию `templateId`/`defaultMessage`?
2. **Должен ли `defaultMessage` возвращать HTML** или чистый текст (обёртка в `FieldValidator`)?
3. **Нужны ли helpers экспортироваться** для внешнего использования в кастомных правилах?
4. **Поддержка асинхронных правил** (ajax) — отложить на v1.3 или заложить интерфейс сейчас?

