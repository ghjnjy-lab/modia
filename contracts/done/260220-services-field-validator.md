2026-02-20 10:35 (МСК) | Контекст: ~55% | Задача: ~25% | Стадия: проектирование

Принято. Создаю полный контракт для FieldValidator Service с учётом всех согласованных решений.

---

# 📄 Контракт: FieldValidator Service

**Файл:** `contracts/actual/260220-services-field-validator.md`  
**Версия:** 1.2.0  
**Дата:** 2026-02-20  
**Статус:** Требует утверждения → Реализация → Тесты → Документация → contracts/done/

---

## 🎯 Назначение

**FieldValidator** — сервис валидации одного поля или группы полей на основе набора правил.

**Ключевые принципы:**
- ✅ Полная изоляция от формы, компонентов и событий
- ✅ Работа только с полем, правилами и рендерером ошибок
- ✅ Идемпотентность (можно вызывать `validate()` многократно)
- ✅ Поддержка скрытых полей с внешним экраном ошибки
- ✅ 5-уровневая иерархия сообщений об ошибках

---

## 🔑 Публичный интерфейс

```javascript
/**
 * FieldValidator
 * @class
 * @param {jQuery} $valueSource - источник значения (поле или скрытый инпут)
 * @param {jQuery} $errorScreen - элемент для отображения ошибки (визуальный)
 * @param {jQuery} $root - корень формы/контейнера (для поиска шаблонов)
 * @param {Array} validationRules - массив правил валидации
 * @param {FieldErrorRenderer} errorRenderer - рендерер ошибок (обязательно)
 */
export class FieldValidator {
  constructor($valueSource, $errorScreen, $root, validationRules, errorRenderer)
  validate() → boolean
  getFieldValue() → string | Array<string>
  isVisibleForValidation() → boolean
  loadRules() → void
  clearError() → void
}
```

---

## 📦 Конструктор

### Параметры

| № | Параметр | Тип | Обязательный | Описание |
|---|----------|-----|--------------|----------|
| 1 | `$valueSource` | jQuery | ✅ Да | Источник значения (поле ввода, скрытый инпут, группа полей) |
| 2 | `$errorScreen` | jQuery | ✅ Да | Элемент для отображения ошибки (визуальный элемент) |
| 3 | `$root` | jQuery | ✅ Да | Корневой элемент формы/контейнера (для поиска шаблонов ошибок) |
| 4 | `validationRules` | Array | ✅ Да | Массив правил валидации (из `validation-rules.js`) |
| 5 | `errorRenderer` | FieldErrorRenderer | ✅ Да | Экземпляр рендерера ошибок (инъекция зависимости) |

### Поведение конструктора

```javascript
constructor($valueSource, $errorScreen, $root, validationRules, errorRenderer) {
  // ✅ Проверка обязательного $valueSource
  if (!$valueSource || $valueSource.length === 0) {
    throw new Error('[FieldValidator] $valueSource is required');
  }
  
  // ✅ Проверка обязательного errorRenderer (без fallback!)
  if (!errorRenderer) {
    throw new Error('[FieldValidator] errorRenderer is required');
  }
  
  // ✅ $errorScreen может быть опциональным (fallback на $valueSource.first())
  this.$errorScreen = $errorScreen || $valueSource.first();
  
  this.$valueSource = $valueSource;
  this.$root = $root;
  this.validationRules = validationRules;
  this.errorRenderer = errorRenderer;
  
  // ✅ Кэширование правил при инициализации
  this.loadRules();
}
```

### Ошибки инициализации

| Ситуация | Поведение |
|----------|-----------|
| `$valueSource` не передан | `throw Error('$valueSource is required')` |
| `$valueSource.length === 0` | `throw Error('$valueSource is required')` |
| `errorRenderer` не передан | `throw Error('errorRenderer is required')` |
| `$errorScreen` не передан | Fallback: `$valueSource.first()` |

---

## ✅ Ответственность

### Делает

| № | Функция | Описание |
|---|---------|----------|
| 1 | Валидация по правилам | Применяет все подходящие правила к полю |
| 2 | Получение значения | Извлекает значение из поля (поддержка разных типов) |
| 3 | Работа с группами полей | Поддержка массивов (`name='tags[]'`) |
| 4 | Иерархия сообщений | 5 уровней приоритета для сообщений об ошибках |
| 5 | Проверка видимости | Пропускает скрытые и отключённые поля |
| 6 | Кэширование правил | Фильтрует правила один раз при инициализации |
| 7 | Идемпотентность | Можно вызывать `validate()` многократно |

### Не делает

| № | Функция | Причина |
|---|---------|---------|
| 1 | ❌ Управление событиями | Ответственность `ValidationComponent` |
| 2 | ❌ Рендеринг ошибок в DOM | Делегирует `FieldErrorRenderer` |
| 3 | ❌ Знание о форме/компонентах | Полная изоляция |
| 4 | ❌ Генерация текста сообщений | Использует шаблоны и правила |
| 5 | ❌ Подписка на `submit`, `blur` | Ответственность `ValidationComponent` |
| 6 | ❌ Глобальное состояние | Не зависит от порядка импорта |

---

## 🔄 Публичные методы

### 1. `validate()`

**Назначение:** Валидирует поле по всем применимым правилам.

**Возвращает:** `boolean` (`true` = валидно, `false` = есть ошибка)

**Поведение:**
```javascript
validate() {
  // 1. Пропускаем скрытые/отключённые поля
  if (!this.isVisibleForValidation()) {
    return true;
  }
  
  // 2. Очищаем старые ошибки (идемпотентность)
  this.errorRenderer.clearError();
  
  // 3. Применяем правила по порядку
  for (const rule of this.applicableRules) {
    const result = rule.validate(this.$valueSource, this);
    
    // 4. На первой ошибке — рендерим и останавливаемся
    if (result === false || (result && !result.valid)) {
      const params = result && result.params ? result.params : {};
      const errorMessage = this._getErrorMessage(rule, params);
      this.errorRenderer.renderError(errorMessage);
      return false;
    }
  }
  
  // 5. Все правила пройдены
  return true;
}
```

**Критерии проверки:**
- [ ] Вызывает `errorRenderer.clearError()` перед валидацией
- [ ] Пропускает скрытые поля (`isVisibleForValidation()`)
- [ ] Останавливается на первой ошибке
- [ ] Возвращает `false` при ошибке, `true` при успехе
- [ ] Можно вызывать многократно (идемпотентность)

---

### 2. `getFieldValue()`

**Назначение:** Получает значение поля (или группы полей).

**Возвращает:** `string | Array<string>`

**Логика:**
```javascript
getFieldValue() {
  // Сценарий 1: Массив полей (name='tags[]' или мультиселект)
  if (this.$valueSource.length > 1) {
    return this.$valueSource.toArray().map(element => {
      const $el = $(element);
      const tagName = $el[0].tagName.toLowerCase();
      if (tagName === 'input' || tagName === 'select') {
        return $el.val() || '';
      }
      return '';
    });
  }
  
  // Сценарий 2: Одиночное поле
  const tagName = this.$valueSource[0].tagName.toLowerCase();
  
  // Стандартные поля формы
  if (tagName === 'input' || tagName === 'textarea' || tagName === 'select') {
    return this.$valueSource.val() || '';
  }
  
  // Contenteditable элементы
  if (this.$valueSource.is('[contenteditable]')) {
    return this.$valueSource.text().trim();
  }
  
  // Fallback
  return '';
}
```

**Типы полей:**

| Тип поля | Метод получения | Возвращает |
|----------|-----------------|------------|
| `<input>` | `.val()` | `string` |
| `<textarea>` | `.val()` | `string` |
| `<select>` | `.val()` | `string` |
| `<select multiple>` | `.val()` | `Array<string>` |
| `[contenteditable]` | `.text()` | `string` |
| Группа полей (`name='tags[]'`) | `.map().get()` | `Array<string>` |

**Критерии проверки:**
- [ ] Возвращает `string` для одиночного поля
- [ ] Возвращает `Array<string>` для группы полей
- [ ] Использует `.text()` для `contenteditable` (без HTML)
- [ ] Возвращает пустую строку `''` вместо `null`/`undefined`
- [ ] Не оборачивает одиночное значение в массив

---

### 3. `isVisibleForValidation()`

**Назначение:** Проверяет, видимо ли поле для валидации.

**Возвращает:** `boolean`

**Логика:**
```javascript
isVisibleForValidation() {
  // Валидируем только если экран ошибки видим и не отключён
  return this.$errorScreen.is(':visible') && 
         !this.$errorScreen.is(':disabled');
}
```

**Критерии проверки:**
- [ ] Проверяет `:visible` через jQuery
- [ ] Проверяет `:disabled` через jQuery
- [ ] Использует `$errorScreen` (не `$valueSource`)
- [ ] Возвращает `false` для скрытых полей
- [ ] Возвращает `false` для отключённых полей

---

### 4. `loadRules()`

**Назначение:** Загружает и кэширует применимые правила для поля.

**Возвращает:** `void` (побочный эффект: `this.applicableRules`)

**Логика:**
```javascript
loadRules() {
  this.applicableRules = this.validationRules.filter(rule => {
    return this.$valueSource.is(rule.selector);
  });
}
```

**Критерии проверки:**
- [ ] Фильтрует правила по `rule.selector`
- [ ] Кэширует результат в `this.applicableRules`
- [ ] Вызывается автоматически в конструкторе
- [ ] Публичный метод (для обновления после динамических изменений)
- [ ] Можно вызывать повторно для обновления правил

---

### 5. `clearError()`

**Назначение:** Очищает ошибку поля (делегирует рендереру).

**Возвращает:** `void`

**Логика:**
```javascript
clearError() {
  this.errorRenderer.clearError();
}
```

**Критерии проверки:**
- [ ] Делегирует вызов `errorRenderer.clearError()`
- [ ] Идемпотентен (можно вызывать многократно)
- [ ] Не удаляет шаблоны ошибок (`.error-template`)

---

## 📊 Иерархия сообщений об ошибках (5 уровней)

**Приоритет (от высшего к низшему):**

```
┌─────────────────────────────────────────────────────────────────┐
│  УРОВЕНЬ 1: Inline-атрибут на поле                              │
│  data-error-text-{ruleName}                                     │
├─────────────────────────────────────────────────────────────────┤
│  УРОВЕНЬ 2: Шаблон в контейнере (.error-templates)              │
│  .error-templates [data-rule="{ruleName}"]                      │
├─────────────────────────────────────────────────────────────────┤
│  УРОВЕНЬ 3: Отдельные шаблоны (separate)                          │
│  #error_span, #format-error-span, и т.д.                        │
├─────────────────────────────────────────────────────────────────┤
│  УРОВЕНЬ 4: Сообщение по умолчанию из правила                   │
│  rule.defaultMessage (строка или функция)                       │
├─────────────────────────────────────────────────────────────────┤
│  УРОВЕНЬ 5: Fallback                                            │
│  "Field error"                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Логирование уровня ошибки для поля
- 1-2 уровень, без логирования
- 3 - логирование уровня Warning - предупреждение исправить
- 4-5 - логирование Error/Danger уровня - просьба указать шаблон в контейнере

### Уровень 1: Inline-атрибут

```html
<input type="text" name="email" required 
       data-error-text-required="Пожалуйста, введите email">
```

```javascript
_getInlineErrorMessage(ruleName) {
  const attrName = `data-error-text-${ruleName}`;
  const message = this.$valueSource.attr(attrName);
  if (!message) return null;
  return this._formatErrorMessage(message);
}
```

### Уровень 2: Шаблон в контейнере

```html
<form data-component="validation">
  <input type="text" name="email" required>
  
  <div class="error-templates">
    <span class="text-danger" data-rule="required">Обязательное поле</span>
  </div>
</form>
```

```javascript
_getContainerTemplateMessage(ruleName, params) {
  const $template = this.$root.find(
    `${FieldErrorRenderer.DEFAULT_CONFIG.errorTemplateClass} [data-rule="${ruleName}"]`
  );
  if ($template.length === 0) return null;
  
  let html = $template.html();
  return this._formatMessage(html, params);
}
```

### Уровень 3: Отдельные шаблоны (separate)

```html
<input type="text" name="email" required>

<!-- Старый формат (обратная совместимость) -->
<div class="invisible" id="error_span">
  <span class="text-danger">Обязательное поле</span>
</div>
```

```javascript
_getSeparateTemplateMessage(ruleName, params) {
  const templateSelector = FieldErrorRenderer.DEFAULT_CONFIG.separateTemplates[ruleName];
  if (!templateSelector) return null;
  
  const $template = this.$root.find(templateSelector);
  if ($template.length === 0) return null;
  
  let html = $template.html();
  return this._formatMessage(html, params);
}
```

### Уровень 4: Сообщение по умолчанию

```javascript
// В правиле валидации
{
  name: 'required',
  selector: '[required]',
  defaultMessage: 'This field is required'
  // или функция:
  // defaultMessage: (params) => `Поле обязательно для заполнения`
}
```

```javascript
_resolveDefaultMessage(defaultMessage, params) {
  if (!defaultMessage) return null;
  
  let message;
  if (typeof defaultMessage === 'function') {
    message = defaultMessage(params);
  } else {
    message = defaultMessage;
    // Подстановка параметров
    Object.entries(params).forEach(([key, value]) => {
      const regex = new RegExp(`__${key.toUpperCase()}__`, 'g');
      message = message.replace(regex, value);
    });
  }
  
  return this._formatErrorMessage(message);
}
```

### Уровень 5: Fallback

```javascript
_getFallbackMessage(ruleName, params) {
  return this._formatErrorMessage('Field error');
}
```

---

## 🔌 Зависимости

| Модуль | Тип | Назначение |
|--------|-----|------------|
| `FieldErrorRenderer` | Внешний сервис | Отображение/очистка ошибок в DOM |
| `validationRules` | Конфигурация | Массив правил валидации |
| `jQuery` | Внешняя библиотека | DOM-манипуляции, селекторы |
| `logger` | Внешний сервис | Логирование (через renderer) |

### ❌ Не зависит от

| Модуль | Причина |
|--------|---------|
| `ValidationComponent` | Полная изоляция |
| `BaseComponent` | Не является компонентом |
| `Container` | Не управляет состоянием |
| `EventBus` | Не подписывается на события |
| DOM-события (`submit`, `blur`) | Ответственность компонента |

---

## ⚠️ Крайние случаи

| Сценарий | Поведение | Пример |
|----------|-----------|--------|
| **Массив полей** (`name='tags[]'`) | `getFieldValue()` → `Array<string>`, валидация «хотя бы одно заполнено» | `<input name="tags[]">` × 3 |
| **Скрытое поле + внешний экран** | `$valueSource` скрыт, `$errorScreen` видим | `<input type="hidden" data-input-error-screen=".visible">` |
| **Contenteditable** | `.text()` для получения значения (без HTML) | `<div contenteditable="true" required>` |
| **Отключённое поле** | `isVisibleForValidation()` → `false`, пропускается | `<input disabled>` |
| **Мультиселект** | `getFieldValue()` → `Array<string>` | `<select multiple>` |
| **Группа radio/checkbox** | Группа полей с одинаковым `name` | `<input type="checkbox" name="interests[]">` |
| **Пустое значение** | Возвращает `''` (не `null`/`undefined`) | — |
| **Повторный `validate()`** | Очищает предыдущую ошибку (идемпотентность) | — |

---

## 🔄 Обратная совместимость

### Поддержка старых атрибутов

| Старый атрибут | Новое поведение | Статус |
|----------------|-----------------|--------|
| `data-input-field` | Алиас для `data-input-value-source` | ✅ Поддержка |
| `#error_span` | Отдельный шаблон (уровень 3) | ✅ Поддержка |
| `#format-error-span` | Отдельный шаблон (уровень 3) | ✅ Поддержка |
| `#ajax-error-span` | Отдельный шаблон (уровень 3) | ✅ Поддержка |
| `#max_length_error_span` | Отдельный шаблон (уровень 3) | ✅ Поддержка |
| `.html-tags-error-message` | Отдельный шаблон (уровень 3) | ✅ Поддержка |

### Правила миграции

```
┌─────────────────────────────────────────────────────────────────┐
│  ПРИ МИГРАЦИИ СОХРАНЯЕМ:                                        │
├─────────────────────────────────────────────────────────────────┤
│  ✅ Старые шаблоны не удаляются при clearError()                │
│  ✅ Старые атрибуты работают как алиасы                         │
│  ✅ Новый формат имеет приоритет над старым                     │
│  ✅ Логирование предупреждений при использовании separate       │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🧪 Критерии проверки

### Конструктор

- [ ] Принимает 5 параметров
- [ ] Выбрасывает ошибку при отсутствии `$valueSource`
- [ ] Выбрасывает ошибку при отсутствии `errorRenderer`
- [ ] Использует fallback для `$errorScreen` (на `$valueSource.first()`)
- [ ] Вызывает `loadRules()` при инициализации

### Методы

- [ ] `validate()` возвращает `boolean`
- [ ] `validate()` вызывает `clearError()` перед проверкой
- [ ] `validate()` останавливается на первой ошибке
- [ ] `getFieldValue()` возвращает `string` для одиночного поля
- [ ] `getFieldValue()` возвращает `Array<string>` для группы
- [ ] `getFieldValue()` использует `.text()` для `contenteditable` (только то, что видит пользователь)
- [ ] `isVisibleForValidation()` проверяет `:visible` и `:disabled`
- [ ] `loadRules()` кэширует правила в `this.applicableRules`
- [ ] `clearError()` делегирует рендереру

### Иерархия сообщений

- [ ] Уровень 1: `data-error-text-{ruleName}` имеет наивысший приоритет
- [ ] Уровень 2: `.error-templates [data-rule]` работает
- [ ] Уровень 3: separate-шаблоны (`#error_span`) работают
- [ ] Уровень 4: `rule.defaultMessage` используется
- [ ] Уровень 5: Fallback "Field error" всегда доступен
- [ ] Параметры подставляются (`__COUNT__`, `__FIELD_NAME__`)
- [ ] Регистр параметров не важен (`__count__` = `__COUNT__`)

### Логирование уровня ошибки для поля
- 1-2 уровень, без логирования
- 3 - логирование уровня Warning - предупреждение исправить
- 4-5 - логирование Error/Danger уровня - просьба указать шаблон в контейнере

### Крайние случаи

- [ ] Скрытые поля с внешним экраном ошибки работают
- [ ] Массивы полей (`name='tags[]'`) валидируются корректно
- [ ] Contenteditable элементы поддерживаются
- [ ] Отключённые поля пропускаются
- [ ] Повторный `validate()` не создаёт дубликатов ошибок

---

## 💡 Примеры использования

### Пример 1: Базовое использование

```javascript
import { FieldValidator } from '../services/field-validator.js';
import { FieldErrorRenderer } from '../services/field-error-renderer.js';
import { validationRules } from '../configurations/validation-rules.js';

const $field = $('#email');
const $root = $('form');
const renderer = new FieldErrorRenderer($field);
const validator = new FieldValidator($field, $field, $root, validationRules, renderer);

const isValid = validator.validate();
console.log(isValid); // true/false

const value = validator.getFieldValue();
console.log(value); // string
```

### Пример 2: Скрытое поле с внешним экраном ошибки

```html
<form id="my-form">
  <div class="character-selector" id="character-selector">
    <button type="button" data-select="cheburashka">Чебурашка</button>
    <button type="button" data-select="crocodile">Крокодил Гена</button>
  </div>
  
  <input type="hidden" 
         id="character_id" 
         name="character_id" 
         required
         data-input-error-screen="#character-selector">
  
  <div class="error-templates">
    <span class="text-danger" data-rule="required">Выберите персонажа</span>
  </div>
</form>
```

```javascript
const $valueSource = $('#character_id');
const $errorScreen = $('#character-selector');
const $root = $('#my-form');
const renderer = new FieldErrorRenderer($errorScreen);
const validator = new FieldValidator($valueSource, $errorScreen, $root, validationRules, renderer);

validator.validate();
// Ошибка отобразится на #character-selector, а не на скрытом инпуте
```

### Пример 3: Массив полей

```html
<form id="tags-form">
  <div id="tags-container">
    <input type="text" name="tags[]" class="form-control" required>
    <input type="text" name="tags[]" class="form-control" required>
    <input type="text" name="tags[]" class="form-control" required>
  </div>
  
  <div class="error-templates">
    <span class="text-danger" data-rule="required">Заполните хотя бы одно поле</span>
  </div>
</form>
```

```javascript
const $fields = $('input[name="tags[]"]');
const $root = $('#tags-form');
const renderer = new FieldErrorRenderer($fields.first());
const validator = new FieldValidator($fields, $fields.first(), $root, validationRules, renderer);

const values = validator.getFieldValue();
console.log(values); // Array<string> ['tag1', 'tag2', 'tag3']

const isValid = validator.validate();
console.log(isValid); // true/false
```

### Пример 4: Contenteditable элемент

```html
<form id="editor-form">
  <div class="sql-editor" 
       contenteditable="true" 
       required 
       id="sql-editor">SELECT * FROM characters;</div>
  
  <textarea class="d-none" name="description"></textarea>
  
  <div class="error-templates">
    <span class="text-danger" data-rule="required">Заполните описание</span>
  </div>
</form>
```

```javascript
const $field = $('#sql-editor');
const $root = $('#editor-form');
const renderer = new FieldErrorRenderer($field);
const validator = new FieldValidator($field, $field, $root, validationRules, renderer);

const value = validator.getFieldValue();
console.log(value); // 'SELECT * FROM characters;' (текст без HTML)
```

### Пример 5: Обновление правил после динамических изменений

```javascript
// После добавления нового поля динамически
$('#add-field').on('click', function() {
  $('#fields-container').append(`
    <input type="text" name="tags[]" required class="form-control">
  `);
  
  // Обновляем правила валидатора
  validator.loadRules();
});
```

---

## 📋 Чек-лист реализации

| Этап | Действие | Статус |
|------|----------|--------|
| 1 | Сверка кода с контрактом | ⏳ |
| 2 | Исправление расхождений | ⏳ |
| 3 | Создание тестов (`examples/service/field-validator/`) | ⏳ |
| 4 | Создание документации (`docs/service/`, `api/service/`) | ⏳ |
| 5 | Перемещение контракта в `contracts/done/` | ⏳ |

---

## 📁 Структура примеров

```
examples/service/field-validator/
├── test-01-basic.html           ← Базовая валидация
├── test-02-message-hierarchy.html ← 5 уровней сообщений
├── test-03-edge-cases.html      ← Крайние случаи
├── test-04-hidden-fields.html   ← Скрытые поля
└── test-05-arrays.html          ← Массивы полей
```

---

## 📚 Связанная документация

| Файл | Назначение |
|------|------------|
| `docs/service/field-validator.md` | User Guide для пользователей |
| `api/service/field-validator.md` | API Reference для разработчиков |
| `contracts/actual/services-field-error-renderer.md` | Смежный сервис |
| `contracts/actual/components-validation.md` | ValidationComponent |
| `contracts/actual/configurations-validation-rules.md` | Правила валидации |

---

## ⚠️ Примечания для разработчиков

1. **Никакого fallback для `errorRenderer`** — только инъекция зависимости
2. **`getFieldValue()` не оборачивает одиночные значения в массив** — возвращает `string` или `Array<string>` в зависимости от типа поля
3. **Кэширование правил** — `loadRules()` вызывается в конструкторе и кэширует `this.applicableRules`
4. **Идемпотентность** — `validate()` всегда очищает предыдущую ошибку перед новой проверкой
5. **5 уровней сообщений** — приоритет от inline-атрибута до fallback

---

**Последнее обновление:** 2026-02-20  
**Версия контракта:** 1.2.0  
**Следующий шаг:** Утверждение → Реализация → Тесты → Документация

---

2026-02-20 10:35 (МСК) | Контекст: ~55% | Задача: ~30% | Стадия: проектирование

**Контракт готов.** 

**Вопрос перед переходом к этапу 2 (реализация):**

1. ✅ Утверждаете ли вы данный контракт в текущем виде?
2. ✅ Готовы ли перейти к **этапу 2 (рефакторинг кода)**?
3. ✅ Или нужны дополнительные правки/уточнения?

**Ожидаю подтверждения → приступаю к рефакторингу `field-validator.js`.**


# UPD.1

## _getFieldIdentifier
 - если id элемента отсутствует - нужно отправить в logger - warning


# UPD.2

## 🔌 Зависимости и интерфейс

### Зависимость от интерфейса, не от конфига

**FieldValidator** зависит от **интерфейса правила** (`ValidationRule`), а не от конкретного файла конфигурации.

Это позволяет:
- ✅ Передавать правила из любого источника (конфиг, mock, динамическая генерация)
- ✅ Тестировать без импорта `validationRules.js`
- ✅ Изменять структуру конфига без изменения сервиса
- ✅ Добавлять кастомные правила на лету

### Интерфейс правила валидации

```javascript
/**
 * @typedef {Object} ValidationRule
 * @property {string} name - Уникальное имя правила (для логов и атрибутов)
 * @property {string} selector - CSS-селектор для отбора полей
 * @property {Function} validate - Функция валидации: ($field, validator) → boolean|{valid, params}
 * @property {string|Function} [defaultMessage] - Сообщение по умолчанию (опционально)
 * @property {string} [templateId] - ID legacy-шаблона (опционально, для обратной совместимости)
 */
```

### Guards (проверки на runtime)

| Проверка | Место | Поведение |
|----------|-------|-----------|
| `rule.selector` | `loadRules()` | `logger.warn()`, правило пропускается |
| `rule.validate` | `validate()` | `logger.warn()`, правило пропускается |
| `rule.name` | `_getErrorMessage()` | Используется `'unknown'` если отсутствует |

### Кто зависит от этого интерфейса

| Модуль | Тип зависимости | При изменении интерфейса |
|--------|-----------------|-------------------------|
| `ValidationComponent` | Передаёт `validationRules` из конфига | Нужно обновить передачу |
| `validation-rules.js` | Экспортирует массив правил | Нужно обновить структуру правил |
| Тесты FieldValidator | Создают mock rules | Нужно обновить mock объекты |
| Примеры (examples/) | Передают правила напрямую | Нужно обновить примеры |

### Пример использования

```javascript
// ✅ Правильно — передача любого массива правил
const customRules = [
  {
    name: 'required',
    selector: '[required]',
    validate($field, validator) { /* ... */ }
  }
];

const validator = new FieldValidator($field, $errorScreen, $root, customRules, renderer);

// ✅ Тесты — mock rules
const mockRules = [
  {
    name: 'test',
    selector: '.test',
    validate: () => true
  }
];

// ✅ Динамическая генерация
const dynamicRules = generateRulesFromConfig(config);

