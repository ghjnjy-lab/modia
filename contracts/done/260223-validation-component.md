<!-- Версия: 1.2 | Последнее обновление: 2026-02-24 -->
# 🧪 ValidationComponent — Контракт компонента валидации

**Файл:** `contracts/actual/260223-validation-component.md`  
**Статус:** ✅ Утверждён → Реализация → Тесты → Документация → `contracts/done/`

---

## 🎯 Назначение

`ValidationComponent` — оркестратор валидации формы или контейнера.

**Ответственность:**
- ✅ Слушает события `submit` (на форме) и `click` (на `[data-validate]`)
- ✅ Создаёт и управляет `FieldValidator` для каждого поля/группы полей
- ✅ Поддерживает live-валидацию через `blur` + `debounce`
- ✅ Обрабатывает динамическое добавление полей
- ✅ Делегирует проверку → `FieldValidator`, рендеринг → `FieldErrorRenderer`
- ✅ Триггерит кастомные события-хуки для внешней интеграции

**Не является ответственностью:**
- ❌ Логика проверки правил (это `FieldValidator`)
- ❌ Рендеринг ошибок в DOM (это `FieldErrorRenderer`)
- ❌ Определение текста ошибки (это `FieldValidator` + `validationRules`)
- ❌ Управление атрибутом `novalidate` (компонент не управляет)

---

## 🔑 Публичный интерфейс

```javascript
import { BaseComponent } from '../core.js';

export class ValidationComponent extends BaseComponent {
  // ========== Статические свойства ==========
  static componentName = 'validation';
  
  static defaultConfig = {
    live: false,              // Live-валидация при blur
    debounceDelay: 300,       // Задержка debounce (мс)
    validateOnSubmit: true,   // Валидировать при submit формы
    validateOnClick: true,    // Валидировать при клике на [data-validate]
    errorStyle: 'bootstrap'   // Стиль ошибок: rails | bootstrap | custom
  };

  // ========== Конструктор ==========
  constructor(element) {
    super(element);
    // this.$el — jQuery-обёртка элемента
    // this.config — объединённая конфигурация через $.extend()
    // this.fieldValidators — массив валидаторов полей
  }

  // ========== Публичные методы ==========
  validate() → boolean           // Валидировать все поля
  clearErrors() → void           // Очистить все ошибки
  refreshRules() → void          // Обновить правила (после динамики)
  setErrorStyle(styleName) → void // Установить стиль ошибок
  getFormData() → Object|null    // Сериализация формы в объект
  getErrors() → Array            // Получить все ошибки
  
  // ========== События (кастомные) ==========
  // Компонент триггерит на this.$el:
  // - validation:beforeValidate (можно отменить через preventDefault)
  // - validation:validated { isValid }
  // - validation:valid (если все поля валидны)
  // - validation:invalid { errors: [...] } (если есть ошибки)
}
```

---

## 📦 Конструктор и инициализация

### Параметры конструктора

| № | Параметр | Тип | Обязательный | Описание |
|---|----------|-----|--------------|----------|
| 1 | `element` | `HTMLElement` | ✅ Да | Форма или контейнер с `data-component="validation"` |

### Поведение конструктора

```javascript
constructor(element) {
  super(element);  // ✅ Вызывает BaseComponent.constructor()
  
  // ✅ Объединение конфигов через $.extend() (jQuery механизм)
  this.config = $.extend(
    {},
    ValidationComponent.defaultConfig,
    this.config
  );
  
  this.fieldValidators = [];
  
  // ✅ BaseComponent уже сохранил: this.$el.data('modia-component', this)
  
  logger.info(`ValidationComponent инициализирован на ${this._getElementIdentifier()}`, 'ValidationComponent');
  
  this._init();
}
```

### Метод `_init()`

| Шаг | Действие |
|-----|----------|
| 1 | `_findAndGroupFields()` — найти и сгруппировать поля по `name` |
| 2 | `_createValidators()` — создать `FieldValidator` для каждой группы |
| 3 | `_bindEvents()` — навесить обработчики событий |

---

## 🔄 Жизненный цикл

### 1. Инициализация

```
ComponentScanner.scan()
  → new ValidationComponent(element)
    → super(element)
    → this._init()
      → _findAndGroupFields()
      → _createValidators()
      → _bindEvents()
```

### 2. Валидация при `submit`

```
form.submit
  → _handleSubmit(event)
    → trigger('validation:beforeValidate')
    → если отменено → return true
    → validate()
    → trigger('validation:validated', { isValid })
    → если !isValid:
      → trigger('validation:invalid', { errors })
      → event.preventDefault()
      → return false
    → если isValid:
      → trigger('validation:valid')
      → return true
```

### 3. Валидация при `click` на `[data-validate]`

```
[data-validate].click
  → _handleValidateClick(event)
    → event.preventDefault()
    → validate()
    → если isValid и это форма:
      → this.$el[0].submit()
```

### 4. Live-валидация (если `config.live === true`)

```
field.blur / field.change / field.input
  → debounce(() => validator.validate(), config.debounceDelay)
```

### 5. Динамическое добавление поля

```
trigger('validation:field-added', { field: $newField })
  → _handleFieldAdded(event)
    → если есть группа с таким name:
      → добавить поле к существующему валидатору
    → иначе:
      → создать новый валидатор
```

### 6. Уничтожение

```
component.destroy()
  → this.fieldValidators = []
  → super.destroy()  // ✅ Очищает события .modia, данные, реестр
```

---

## ⚙️ Конфигурация

### `static defaultConfig`

| Ключ | Тип | По умолчанию | Описание |
|------|-----|--------------|----------|
| `live` | `boolean` | `false` | Включить live-валидацию при `blur` |
| `debounceDelay` | `number` | `300` | Задержка debounce (мс) |
| `validateOnSubmit` | `boolean` | `true` | Валидировать при `submit` формы |
| `validateOnClick` | `boolean` | `true` | Валидировать при клике на `[data-validate]` |
| `errorStyle` | `string` | `'bootstrap'` | Стиль ошибок: `rails` \| `bootstrap` \| `custom` |

### Извлечение конфигурации

Конфигурация извлекается из атрибутов `data-component-validation-*`:

```html
<form data-component="validation" 
      data-component-validation-live="true"
      data-component-validation-debounce-delay="500">
```

→ `this.config = { live: true, debounceDelay: 500, ... }`

**Конвертация типов (из `BaseComponent.extractConfig()`):**
- `'true'` → `true`
- `'false'` → `false`
- `'-?\d+'` → `parseInt(value, 10)`

---

## 🧩 Внутренняя логика

### `_findAndGroupFields()`

**Находит поля:**
- Селектор: `:input, [contenteditable]`
- Фильтр: `:visible:not(:disabled)`

**Группирует по `name`:**
- Поля с одинаковым `name` (например, `name='tags[]'`) → одна группа
- Поля без `name` → каждая отдельная группа с ключом `__no_name_{index}__`

### `_createValidatorForGroup($fields)`

**Определяет `$valueSource` и `$errorScreen`:**

| Способ | Атрибут | Поведение |
|--------|---------|-----------|
| По умолчанию | — | `$valueSource = $group`, `$errorScreen = $field.first()` |
| Внешний источник значения | `data-input-value-source` | `$valueSource = $(selector)`, `$errorScreen = $field` |
| Внешний экран ошибки | `data-input-error-screen` | `$valueSource = $group`, `$errorScreen = $(selector)` |
| Legacy-алиас | `data-input-field` | Работает как `data-input-value-source` |

**Создаёт:**
1. `FieldErrorRenderer($errorScreen, { defaultStyle: this.config.errorStyle })`
2. `FieldValidator($valueSource, $errorScreen, this.$el, validationRules, renderer)`

### `_setupLiveValidation($fields, validator)`

**Подписывает на события:**
- `blur` → `validator.validate()`
- `change` → `validator.validate()`
- `input` (только текстовые поля) → `debounce(validator.validate(), delay)`

**Текстовые поля для `input`:**
- `input:text`
- `input[type="email"]`
- `input[type="tel"]`
- `textarea`

---

## 🔔 События

### Входящие (подписывается компонент)

| Событие | Селектор | Обработчик |
|---------|----------|------------|
| `submit.modia` | `this.$el` (если `form`) | `_handleSubmit()` |
| `click.modia` | `[data-validate]` | `_handleValidateClick()` |
| `validation:field-added.modia` | `this.$el` | `_handleFieldAdded()` |

### Исходящие (триггерит компонент)

| Событие | Данные | Когда | Можно отменить |
|---------|--------|-------|----------------|
| `validation:beforeValidate` | — | Перед валидацией | ✅ `event.preventDefault()` |
| `validation:validated` | `{ isValid: boolean }` | После валидации | ❌ |
| `validation:valid` | — | Если все поля валидны | ❌ |
| `validation:invalid` | `{ errors: [...] }` | Если есть ошибки | ❌ |

**Формат ошибки в `validation:invalid`:**
```javascript
{
  errors: [
    { field: 'name', message: 'Обязательное поле' },
    { field: 'email', message: 'Некорректный email' }
  ]
}
```

---

## 📋 Критерии проверки

### Конструктор и инициализация

- [ ] Наследуется от `BaseComponent`
- [ ] `static componentName = 'validation'`
- [ ] `static defaultConfig` содержит все 5 ключей
- [ ] `constructor(element)` вызывает `super(element)`
- [ ] `constructor` объединяет конфиг через `$.extend()`
- [ ] `this.fieldValidators = []` инициализируется
- [ ] `_init()` вызывается в конструкторе
- [ ] `_init()` вызывает `_findAndGroupFields()`, `_createValidators()`, `_bindEvents()`

### Группировка полей

- [ ] `_findAndGroupFields()` находит `:input, [contenteditable]`
- [ ] `_findAndGroupFields()` фильтрует `:visible:not(:disabled)`
- [ ] Поля группируются по атрибуту `name`
- [ ] Поля без `name` получают ключ `__no_name_{index}__`
- [ ] `this.fieldGroups` сохраняется для отладки

### Создание валидаторов

- [ ] `_createValidators()` создаёт валидатор для каждой группы
- [ ] `_createValidatorForGroup()` преобразует массив в jQuery-коллекцию
- [ ] `_createValidatorForGroup()` вызывает `_determineValueSourceAndErrorScreen()`
- [ ] Создаётся `FieldErrorRenderer` с `config.errorStyle`
- [ ] Создаётся `FieldValidator` с 5 параметрами
- [ ] Если `config.live === true` → вызывается `_setupLiveValidation()`

### Определение `$valueSource` и `$errorScreen`

- [ ] По умолчанию: `$valueSource = $group`, `$errorScreen = $field.first()`
- [ ] Поддерживается `data-input-value-source`
- [ ] Поддерживается `data-input-error-screen`
- [ ] Поддерживается `data-input-field` (legacy-алиас)
- [ ] Возвращается `{ $valueSource, $errorScreen }`
- [ ] Если элементы не найдены → возвращается `null`

### Live-валидация

- [ ] `_setupLiveValidation()` подписывает на `blur`
- [ ] `_setupLiveValidation()` подписывает на `change`
- [ ] `_setupLiveValidation()` подписывает на `input` с `debounce`
- [ ] `input` применяется только к текстовым полям
- [ ] Используется `this.config.debounceDelay`

### События

- [ ] `_bindEvents()` использует `this._on()` для всех событий
- [ ] `submit` подписывается только если `this.$el.is('form')`
- [ ] `click` на `[data-validate]` работает для любых контейнеров
- [ ] `validation:field-added` обрабатывает динамические поля
- [ ] Все события имеют `.modia` namespace (через `BaseComponent._on()`)

### Обработчик `submit`

- [ ] `_handleSubmit()` триггерит `validation:beforeValidate`
- [ ] Если `beforeValidate` отменён → возвращается `true`
- [ ] Вызывается `this.validate()`
- [ ] Триггерится `validation:validated` с `{ isValid }`
- [ ] Если `!isValid`:
  - [ ] Триггерится `validation:invalid` с `{ errors }`
  - [ ] Вызывается `event.preventDefault()`
  - [ ] Вызывается `event.stopPropagation()`
  - [ ] Возвращается `false`
- [ ] Если `isValid`:
  - [ ] Триггерится `validation:valid`
  - [ ] Возвращается `true`

### Обработчик `click` на `[data-validate]`

- [ ] `_handleValidateClick()` вызывает `event.preventDefault()`
- [ ] Вызывается `this.validate()`
- [ ] Если `isValid` и `this.$el.is('form')` → `this.$el[0].submit()`

### Обработчик динамических полей

- [ ] `_handleFieldAdded()` извлекает `$newField` из `event.target` или `event.detail.field`
- [ ] Ищет существующий валидатор по `name`
- [ ] Если найден → добавляет поле к `$valueSource` и вызывает `loadRules()`
- [ ] Если не найден → создаёт новый валидатор

### Публичные методы

- [ ] `validate()` валидирует все валидаторы
- [ ] `validate()` возвращает `true` если все валидны, иначе `false`
- [ ] `clearErrors()` вызывает `clearError()` на каждом валидаторе
- [ ] `refreshRules()` вызывает `loadRules()` на каждом валидаторе
- [ ] `setErrorStyle(styleName)` устанавливает стиль на каждом рендерере
- [ ] `getFormData()` возвращает объект с поддержкой массивов (`name[]`)
- [ ] `getErrors()` возвращает массив `{ field, message }`

### Уничтожение

- [ ] `destroy()` вызывает `super.destroy()`
- [ ] `this.fieldValidators` очищается
- [ ] Все обработчики событий удалены (через `.modia` namespace)

### Логирование

- [ ] Нет `console.log()` — используется `logger` через импорт
- [ ] Ключевые точки логируются: инициализация, валидация, ошибки
- [ ] Логирование использует `logger.info()`, `logger.warn()`, `logger.error()`

### Интеграция

- [ ] Компонент регистрируется через `ComponentScanner.register()`
- [ ] Компонент доступен через `$(element).data('modia-component')` (через BaseComponent)
- [ ] Совместим с Turbolinks (повторное сканирование не создаёт дубликатов)
- [ ] Не падает при отсутствии полей или правил

---

## 🔌 Зависимости

| Модуль | Тип | Назначение |
|--------|-----|------------|
| `BaseComponent` | Наследование | Базовый класс, конфигурация, события |
| `FieldValidator` | Сервис | Валидация поля |
| `FieldErrorRenderer` | Сервис | Рендеринг ошибок |
| `validationRules` | Конфигурация | Правила валидации |
| `debounce` | Утилита | Задержка для live-валидации |
| `jQuery` | Библиотека | DOM, события, утилиты |
| `logger` | Сервис | Логирование |

---

## 🔄 Обратная совместимость

| Старый атрибут | Новое поведение | Статус |
|----------------|-----------------|--------|
| `data-input-field` | Алиас для `data-input-value-source` | ✅ Поддержка |
| `#error_span` | Шаблон ошибки (уровень 3 иерархии) | ✅ Поддержка |
| `.validate-on-click` | Заменяется на `[data-validate]` | ❌ Не поддерживается |

**Breaking changes от предыдущих версий:**
- `config.novalidate` — удалён (компонент не управляет этим атрибутом)
- `config.demoDelay` — удалён (демо-функция, не нужна в продакшене)
- `console.log()` — заменено на `logger`

---

## 💡 Примеры использования

### Пример 1: Базовая форма

```html
<form data-component="validation">
  <div class="form-group">
    <input type="text" name="name" required>
  </div>
  <div class="error-templates">
    <span class="text-danger" data-rule="required">Обязательное поле</span>
  </div>
  <button type="submit">Отправить</button>
</form>
```

### Пример 2: Live-валидация

```html
<form data-component="validation" 
      data-component-validation-live="true"
      data-component-validation-debounce-delay="500">
  <input type="email" name="email" required>
  <div class="error-templates">
    <span class="text-danger" data-rule="required">Обязательное поле</span>
  </div>
</form>
```

### Пример 3: Кнопка валидации (не форма)

```html
<div data-component="validation" class="modal-body">
  <input type="text" name="name" required>
  <div class="error-templates">
    <span class="text-danger" data-rule="required">Обязательное поле</span>
  </div>
  <button type="button" data-validate>Сохранить</button>
</div>
```

### Пример 4: Хуки через кастомные события

```javascript
$('form[data-component="validation"]').on('validation:beforeValidate', function(e) {
  console.log('Валидация начнётся...');
});

$('form[data-component="validation"]').on('validation:valid', function(e) {
  console.log('✅ Форма валидна!');
});

$('form[data-component="validation"]').on('validation:invalid', function(e, data) {
  console.log('❌ Ошибки:', data.errors);
});
```

### Пример 5: Массив полей

```html
<form data-component="validation">
  <input type="text" name="tags[]" required>
  <input type="text" name="tags[]" required>
  <input type="text" name="tags[]" required>
  <div class="error-templates">
    <span class="text-danger" data-rule="required">Заполните хотя бы одно поле</span>
  </div>
</form>
```

### Пример 6: Скрытое поле + внешний экран ошибки

```html
<form data-component="validation">
  <div class="character-selector" id="character-selector">
    <button type="button" data-select="1">Персонаж 1</button>
    <button type="button" data-select="2">Персонаж 2</button>
  </div>
  
  <input type="hidden" 
         name="character_id" 
         required
         data-input-error-screen="#character-selector">
  
  <div class="error-templates">
    <span class="text-danger" data-rule="required">Выберите персонажа</span>
  </div>
</form>
```

---

## 📁 Связанные файлы

| Файл | Назначение |
|------|------------|
| `modia/components/validation.js` | Исходный код компонента |
| `modia/core.js` | `BaseComponent`, `ComponentScanner` |
| `modia/services/field-validator.js` | Сервис валидации поля |
| `modia/services/field-error-renderer.js` | Сервис рендеринга ошибок |
| `modia/configurations/validation-rules.js` | Правила валидации |
| `modia/services/debounce.js` | Утилита debounce |
| `modia/index.js` | Регистрация компонента |

---

## 📚 Документация (после реализации)

| Уровень | Путь | Для кого |
|---------|------|----------|
| User Guide | `docs/component/validation.md` | Пользователи |
| API Reference | `api/component/validation.md` | Разработчики |
| Примеры | `examples/component/validation/` | Тестирование |

---

## ✅ Чек-лист реализации

| Этап | Действие | Статус |
|------|----------|--------|
| 1 | Утверждение контракта | ✅ |
| 2 | Рефакторинг `validation.js` | ⏳ |
| 3 | Проверка примеров | ⏳ |
| 4 | Обновление документации | ⏳ |
| 5 | Перемещение в `contracts/done/` | ⏳ |

---

**Последнее обновление:** 2026-02-24  
**Версия контракта:** 1.2

