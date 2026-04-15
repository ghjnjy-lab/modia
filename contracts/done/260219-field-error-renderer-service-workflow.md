# Контракт: FieldErrorRenderer Service

<!-- Версия: 1.1 | Последнее обновление: 2026-02-19 -->
<!-- Консолидировано из: services-field-error-renderer.md, components-validation.md, component-validation-arch.md, field-error-renderer.js -->

## 📦 Интерфейс

```javascript
export class FieldErrorRenderer {
  constructor($errorScreen, config = {})
  hasError() → boolean
  renderError(html, styleName = null) → void
  clearError(preserveTemplates = true) → void
  getLastErrorMessage() → string|null
  setStyle(styleName) → void
}
```

## ✅ Ответственность

| Делает | Не делает |
|--------|-----------|
| ✅ Отображение ошибок в DOM | ❌ Валидация полей |
| ✅ Очистка динамических ошибок | ❌ Получение значения поля |
| ✅ Поиск контейнера (.form-group, .input-group) | ❌ Управление событиями |
| ✅ Работа с единым контейнером .error-templates | ❌ Знание о правилах валидации |
| ✅ Поддержка стилей (rails, bootstrap, custom) | ❌ Знание о форме/компонентах |
| ✅ Обратная совместимость со старыми шаблонами | ❌ Генерация HTML сообщений |

## ⚙️ Конфигурация

```javascript
export const DEFAULT_CONFIG = {
  containerSelectors: '.form-group, .input-group, .form-field',
  errorTemplateClass: '.error-template',
  errorClasses: '.text-danger, .invalid-feedback, .form-error-message',
  errorStyles: {
    rails: {
      containerClass: 'field_with_errors',
      errorClass: 'form-error',
      messageClass: 'form-error-message'
    },
    bootstrap: {
      containerClass: '',
      errorClass: 'is-invalid',
      messageClass: 'invalid-feedback'
    },
    custom: {
      containerClass: '',
      errorClass: '',
      messageClass: ''
    }
  },
  defaultStyle: 'bootstrap',
  legacyTemplates: {
    required: '#error_span',
    format: '#format-error-span',
    ajax: '#ajax-error-span',
    'max-length': '#max_length_error_span',
    'html-tags': '.html-tags-error-message'
  }
};
```

## 🔄 Поведение

### renderError(html, styleName)

| Аспект | Описание |
|--------|----------|
| Идемпотентность | Всегда очищает предыдущую ошибку перед выводом |
| Контейнер | Вставляет в кэшированный контейнер или после элемента (fallback) |
| Классы | Добавляет класс ошибки на $errorScreen (is-invalid / form-error) |
| Rails-стиль | Оборачивает в .field_with_errors если указано |
| Стили | Поддерживает переключение через styleName параметр |

### clearError(preserveTemplates)

| Аспект | Описание |
|--------|----------|
| Шаблоны | Не удаляет .error-template (preserveTemplates = true по умолчанию) |
| Классы | Удаляет класс ошибки с $errorScreen |
| Обёртка | Удаляет .field_with_errors для Rails-стиля |
| Идемпотентность | Можно вызывать многократно без побочных эффектов |

### hasError()

| Проверка | Описание |
|----------|----------|
| Класс на поле | this.$errorScreen.hasClass(this.currentStyle.errorClass) |
| Класс на родителе | this.$errorScreen.parent().hasClass(this.currentStyle.containerClass) |
| Соседний элемент | this.$errorScreen.next('.field-error-message').length > 0 |

## 🏗 Архитектурная роль

```
┌─────────────────────────────────────────────────────────────────┐
│  ПОТОК ВЫПОЛНЕНИЯ                                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ValidationComponent (оркестратор)                              │
│    ↓                                                            │
│  FieldValidator (валидация одного поля)                         │
│    ↓                                                            │
│  FieldErrorRenderer (только DOM: render/clear)                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

| Модуль | Зависимость |
|--------|-------------|
| ValidationComponent | → FieldValidator → FieldErrorRenderer |
| FieldValidator | → FieldErrorRenderer |
| FieldErrorRenderer | → Нет зависимостей (чистый сервис) |

## 🧪 План тестирования

| № | Тест | Сценарий | Ожидаемый результат |
|---|------|----------|---------------------|
| 1 | Базовый рендер | renderError('Ошибка') | Ошибка отображается в DOM |
| 2 | Очистка ошибки | clearError() | Ошибка удалена, классы сняты |
| 3 | Идемпотентность | renderError() → renderError() | Предыдущая ошибка очищена перед новой |
| 4 | Смена стилей | setStyle('rails') → renderError() | Применяется rails-стиль |
| 5 | Bootstrap стиль | setStyle('bootstrap') → renderError() | Применяется .is-invalid + .invalid-feedback |
| 6 | Legacy шаблоны | Рендер рядом с #error_span | Шаблон не удаляется при clearError() |
| 7 | Кэширование контейнера | Многократный рендер | Контейнер найден 1 раз при инициализации |
| 8 | hasError() | Проверка до/после рендера | Возвращает true/false корректно |
| 9 | getLastErrorMessage() | После рендера | Возвращает последнее сообщение |
| 10 | Защита от пустого $errorScreen | constructor(null) | Выбрасывает ошибку |

## 📁 Структура примеров

```
examples/service/field-error-renderer/
├── test-01-basic-render.html      ← Базовый рендер + очистка
├── test-02-styles.html            ← Смена стилей (rails/bootstrap)
├── test-03-legacy-templates.html  ← Обратная совместимость
└── test-04-idempotency.html       ← Многократный рендер
```

## 🔄 План рефакторинга

| Этап | Действие | Файл | Статус |
|------|----------|------|--------|
| 1 | Сверка кода с контрактом | modia/services/field-error-renderer.js | ⏳ |
| 2 | Исправление расхождений | modia/services/field-error-renderer.js | ⏳ |
| 3 | Создание тестов | examples/service/field-error-renderer/ | ⏳ |
| 4 | Создание документации | docs/service/field-error-renderer.md | ⏳ |
| 5 | Создание API | api/service/field-error-renderer.md | ⏳ |
| 6 | Перемещение контракта | contracts/done/ | ⏳ |

## ⚠️ Критические детали реализации

### Кэширование контейнера

```javascript
// ✅ Правильно — кэшируем в конструкторе
this.$container = $errorScreen.closest(this.config.containerSelectors);

// ❌ Неправильно — искать каждый раз
renderError() {
  const $container = this.$errorScreen.closest(...);  ← медленно
}
```

### Идемпотентность

```javascript
// ✅ Правильно — очищаем перед рендером
renderError(html) {
  if (this.hasError()) {
    this.clearError(false);
  }
  // ... рендер ...
}
```

### Обработка legacy шаблонов

```javascript
// ✅ Правильно — не удаляем шаблоны
clearError(preserveTemplates = true) {
  this.$errorScreen.siblings(this.config.errorClasses)
    .filter(function() {
      return !$(this).closest(this.config.errorTemplateClass).length;
    }.bind(this))
    .remove();
}
```

## 📋 Стандарт логирования в примерах

### HTML-лог на странице

| Требование | Описание |
|------------|----------|
| Блок `.console-log` | Обязателен в каждом тесте |
| Дублирование в консоль | `console.log()` + HTML-лог |
| Формат сообщения | `[HH:MM:SS] Текст сообщения` |
| Цветовая индикация | `text-success`, `text-danger`, `text-muted` |
| Автопрокрутка | Лог прокручивается к последнему сообщению |

### Пример реализации

```javascript
function log(message, type = 'info') {
  const $log = $('#console-log');
  const timestamp = new Date().toLocaleTimeString('ru-RU');
  const color = type === 'error' ? 'text-danger' 
               : type === 'success' ? 'text-success' 
               : 'text-muted';
  $log.append(`<div class="${color}"><small>[${timestamp}] ${message}</small></div>`);
  $log.scrollTop($log[0].scrollHeight);
  console.log(`[FieldErrorRenderer Test] ${message}`);
}
```

## 📚 Источники (для удаления после консолидации)

| Файл | Статус | Причина |
|------|--------|---------|
| `services-field-error-renderer.md` | 🗑 Удалить | Интегрировано в новый контракт |
| `260210-FieldErrorRenderer.md` | 🗑 Удалить | Устаревший интерфейс |
| `components-validation.md` | ⚠️ Оставить | Содержит информацию о ValidationComponent |
| `component-validation-arch.md` | ⚠️ Оставить | Архитектура всего компонента валидации |
| `260212-validation-upd-workflow.md` | ⚠️ Оставить | Общий workflow валидации |


## 📊 Статус выполнения

| Этап | Статус | Дата |
|------|--------|------|
| Контракт консолидирован | ✅ Готово | 2026-02-19 |
| Код сверен с контрактом | ⏳ Ожидает | — |
| Тесты созданы | ⏳ Ожидает | — |
| Документация создана | ⏳ Ожидает | — |
| Контракт в done/ | ⏳ Ожидает | — |
```

---

## 📋 Что вынесено в workflow-документы

### В `x-testing-workflow.md` (добавить раздел)

```markdown
## 🧪 Тестирование сервисов рендеринга

### Чек-лист для renderer-сервисов

| Проверка | Описание |
|----------|----------|
| Идемпотентность | Повторный вызов не создаёт дубликатов |
| Кэширование | DOM-поиск выполняется 1 раз при инициализации |
| Обратная совместимость | Legacy-шаблоны не удаляются |
| Стили | Поддержка переключения между стилями |
| Ошибки | Выбрасывается при отсутствии обязательного параметра |

### Пример структуры тестов

```
examples/service/{name}/
├── test-01-basic.html      ← Базовый функционал
├── test-02-advanced.html   ← Расширенные сценарии
├── test-03-edge-cases.html ← Крайние случаи
└── test-04-compat.html     ← Обратная совместимость
```
```

### В `development-contract.md` (добавить раздел)

```markdown
## 🏗 Паттерн: Сервис рендеринга

| Принцип | Описание |
|---------|----------|
| Только DOM | Сервис не знает о бизнес-логике |
| Идемпотентность | Методы можно вызывать многократно |
| Кэширование | DOM-поиск в конструкторе, не в методах |
| Конфигурируемость | Стили и селекторы через DEFAULT_CONFIG |
| Обратная совместимость | Legacy-элементы не удаляются |

### Пример

```javascript
// ✅ Правильно — чистый рендерер
class FieldErrorRenderer {
  constructor($errorScreen, config) {
    this.$container = $errorScreen.closest(selector); // ← кэш
  }
  renderError(html) { /* только DOM */ }
  clearError() { /* только DOM */ }
}

// ❌ Неправильно — смешивает ответственности
class FieldErrorRenderer {
  renderError(html) {
    const message = this.generateMessage(); // ← бизнес-логика!
    this.validate(); // ← валидация!
  }
}
```
