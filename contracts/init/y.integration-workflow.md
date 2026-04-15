<!-- Версия: 1.0 | Последнее обновление: 2026-02-25 -->
# 🔌 Интеграция Modia в проект — Контракт

**Файл:** `contracts/next/z.integration-workflow.md`  
**Статус:** Требует утверждения → Реализация → Проверка → `contracts/done/`

---

## 🎯 Цель

Обеспечить бесшовную интеграцию фреймворка Modia в существующий Rails-проект без поломки текущей функциональности.

---

## 📋 Этапы интеграции

### Этап 1: Подготовка (1 день)

**Задачи:**
- [ ] Добавить `modia/` в `app/javascript/packs/libs/`
- [ ] Обновить `application.js` — импорт Modia
- [ ] Проверить jQuery CDN подключён
- [ ] Проверить Bootstrap 4 CDN подключён

**Файлы:**
```javascript
// app/javascript/packs/application.js

// ✅ Существующие импорты
import Rails from '@rails/ujs';
Rails.start();

// ✅ Новый импорт Modia (единая точка входа)
import 'packs/libs/modia';  // ← modia/index.js

// ✅ Инициализация (если нужно ручное сканирование)
$(document).ready(() => {
  if (window.Modia) {
    window.Modia.scan();
  }
});
```

**Чек-лист:**
- [ ] `modia/index.js` доступен по пути `packs/libs/modia`
- [ ] jQuery 3.5.1 подключён (CDN или webpack)
- [ ] Bootstrap 4.6.2 стили подключены
- [ ] Консоль браузера чиста от ошибок

---

### Этап 2: Тестирование на одной форме (2-3 дня)

**Задачи:**
- [ ] Выбрать одну тестовую форму в проекте
- [ ] Добавить `data-component="validation"`
- [ ] Проверить валидация работает
- [ ] Проверить старые формы не ломаются

**Пример:**
```erb
<!-- app/views/users/_form.html.erb -->
<%= form_with(model: @user, data: { component: 'validation' }) do |f| %>
  <div class="form-group">
    <%= f.label :email, 'Email *' %>
    <%= f.email_field :email, class: 'form-control', required: true %>
  </div>
  
  <div class="error-templates">
    <span class="text-danger" data-rule="required">Обязательное поле</span>
    <span class="text-danger" data-rule="email">Некорректный email</span>
  </div>
  
  <%= f.submit 'Сохранить', class: 'btn btn-primary' %>
<% end %>
```

**Чек-лист:**
- [ ] Форма валидируется при submit
- [ ] Ошибки отображаются корректно
- [ ] Старые формы с `.validate-on-click` работают
- [ ] Консоль чиста от ошибок

---

### Этап 3: Массовый переход (1-2 недели)

**Задачи:**
- [ ] Добавить `data-component="validation"` ко всем формам
- [ ] Убрать `.validate-on-click` с кнопок
- [ ] Проверить Turbolinks совместимость
- [ ] Проверить AJAX-формы работают

**Защита от двойной валидации:**
```javascript
// app/javascript/packs/modia-validation-guard.js

$('body').on('submit', 'form[data-component="validation"]', function(e) {
  // Если есть старый класс валидации — пропускаем новую
  if ($(this).find('[type="submit"].validate-on-click').length > 0) {
    console.warn('⚠️ Старый валидатор обнаружен, новый отключен');
    return;
  }
});
```

**Чек-лист:**
- [ ] Все формы валидируются через Modia
- [ ] Нет двойной валидации
- [ ] Turbolinks переходы не ломают валидацию
- [ ] AJAX-формы работают корректно

---

### Этап 4: Полный переход (1 неделя)

**Задачи:**
- [ ] Удалить старый код валидации
- [ ] Обновить документацию проекта
- [ ] Обучить команду новому API
- [ ] Закрыть контракт интеграции

**Удаление старого кода:**
```javascript
// ❌ Удалить из application.js
// $('body').on('click', '.validate-on-click', function() { ... });

// ✅ Оставить только Modia
import 'packs/libs/modia';
```

**Чек-лист:**
- [ ] Старый код валидации удалён
- [ ] Все формы работают через Modia
- [ ] Документация обновлена
- [ ] Команда обучена

---

## 🔌 Точки интеграции

### 1. `application.js` — Единая точка входа

```javascript
// app/javascript/packs/application.js

// jQuery (обязательно до Modia)
import $ from 'jquery';
window.$ = window.jQuery = $;

// Rails UJS
import Rails from '@rails/ujs';
Rails.start();

// ✅ Modia — единая точка входа
import 'packs/libs/modia';

// Turbolinks (если используется)
import Turbolinks from 'turbolinks';
Turbolinks.start();

// Повторное сканирование при Turbolinks загрузке
document.addEventListener('turbolinks:load', () => {
  if (window.Modia) {
    window.Modia.scan();
  }
});
```

### 2. `application.html.erb` — Подключение стилей

```erb
<!-- app/views/layouts/application.html.erb -->
<head>
  <!-- ✅ Bootstrap 4 CDN (или через webpack) -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
  
  <!-- ✅ Modia CSS -->
  <%= stylesheet_link_tag 'modia/modia' %>
  
  <!-- ✅ Application CSS -->
  <%= stylesheet_link_tag 'application' %>
</head>

<body>
  <!-- Контент -->
  
  <!-- ✅ jQuery CDN (обязательно до скриптов) -->
  <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>
  
  <!-- ✅ Application JS (включает Modia) -->
  <%= javascript_pack_tag 'application' %>
</body>
```

### 3. `modia/index.js` — Экспорт для Rails

```javascript
// app/javascript/packs/libs/modia/index.js

import { ComponentScanner } from './core.js';
import { ValidationComponent } from './components/validation.js';

// Регистрация компонентов
ComponentScanner.register(ValidationComponent);

// Публичный API для window.Modia
window.Modia = {
  ComponentScanner,
  
  scan(root = document) {
    return ComponentScanner.scan(root);
  },
  
  version: '1.2.0',
  
  // Logger API
  log: (msg, level, ctx) => { /* ... */ },
  info: (msg, ctx) => { /* ... */ },
  warn: (msg, ctx) => { /* ... */ },
  error: (msg, ctx) => { /* ... */ }
};

// Автоинициализация
$(document).ready(() => {
  if (!window.__modia_initialized) {
    ComponentScanner.scan();
    window.__modia_initialized = true;
  }
});

// Экспорт для webpack
export default window.Modia;
```

---

## ⚠️ Обратная совместимость

### Старые атрибуты → Новые

| Старый атрибут | Новый атрибут | Статус |
|----------------|---------------|--------|
| `.validate-on-click` | `[data-validate]` | ⚠️ Поддержка до Этапа 4 |
| `data-input-field` | `data-input-value-source` | ✅ Поддержка (алиас) |
| `#error_span` | `.error-templates [data-rule]` | ✅ Поддержка (уровень 3) |
| `.validate-format` | `data-format` | ⚠️ Поддержка до Этапа 3 |
| `.validate-on-ajax` | `data-ajax-validate` | ⚠️ Поддержка до Этапа 3 |

### Защита от конфликтов

```javascript
// Если форма имеет старый класс — Modia не активируется
if ($form.hasClass('legacy-validation')) {
  logger.warn('⚠️ Legacy-валидация обнаружена, Modia отключен', 'ValidationComponent');
  return;
}
```

---

## 🧪 Тестирование интеграции

### Чек-лист проверки

| Сценарий | Ожидаемый результат |
|----------|---------------------|
| Загрузка страницы | Консоль чиста, `window.Modia` доступен |
| Submit формы | Валидация срабатывает, ошибки отображаются |
| Turbolinks переход | Валидация работает на новой странице |
| AJAX-форма | Валидация работает, `Modia.scan()` вызывается |
| Старая форма | Работает через `.validate-on-click` (до Этапа 4) |
| Динамические поля | `validation:field-added` триггерится |

### Команды для проверки

```bash
# 1. Проверить сборку webpack
bin/webpack

# 2. Проверить сервер Rails
rails server

# 3. Проверить консоль браузера
# Открыть DevTools → Console → нет ошибок

# 4. Проверить window.Modia
# В консоли: window.Modia.version → '1.2.0'
```

---

## 📚 Документация для команды

### Быстрый старт для разработчиков

```erb
<!-- 1. Добавить data-component к форме -->
<%= form_with(model: @user, data: { component: 'validation' }) do |f| %>
  
  <!-- 2. Добавить required к полям -->
  <%= f.email_field :email, required: true %>
  
  <!-- 3. Добавить шаблоны ошибок -->
  <div class="error-templates">
    <span class="text-danger" data-rule="required">Обязательное поле</span>
  </div>
  
  <!-- 4. Кнопка отправки (без классов валидации) -->
  <%= f.submit 'Сохранить' %>
<% end %>
```

### API для JavaScript

```javascript
// Получить компонент
const component = $('form').data('modia-component');

// Валидировать
const isValid = component.validate();

// Очистить ошибки
component.clearErrors();

// Получить данные
const data = component.getFormData();

// Получить ошибки
const errors = component.getErrors();

// Подписаться на события
$('form').on('validation:valid', () => {
  console.log('✅ Форма валидна');
});

$('form').on('validation:invalid', (e, data) => {
  console.log('❌ Ошибки:', data.errors);
});
```

---

## 📋 Чек-лист завершения интеграции

| Этап | Задача | Статус |
|------|--------|--------|
| 1 | `modia/` добавлен в `packs/libs/` | ⏳ |
| 1 | `application.js` обновлён | ⏳ |
| 1 | jQuery + Bootstrap подключены | ⏳ |
| 2 | Тестовая форма работает | ⏳ |
| 2 | Старые формы не ломаются | ⏳ |
| 3 | Все формы переведены на Modia | ⏳ |
| 3 | Turbolinks работает | ⏳ |
| 3 | AJAX-формы работают | ⏳ |
| 4 | Старый код удалён | ⏳ |
| 4 | Документация обновлена | ⏳ |
| 4 | Команда обучена | ⏳ |

---

## 🚨 Известные проблемы и решения

| Проблема | Решение |
|----------|---------|
| jQuery не найден | Проверить порядок импортов (jQuery до Modia) |
| Стили не применяются | Проверить `modia.css` подключён |
| Валидация не срабатывает | Проверить `data-component="validation"` на форме |
| Turbolinks ломает валидацию | Добавить `turbolinks:load` сканирование |
| Двойная валидация | Добавить guard от старых классов |

---

**Последнее обновление:** 2026-02-25  
**Версия:** 1.0  
**Ответственный:** Разработчик + ИИ (парная работа)



## 📋 Конфигурация проекта (итоговая)

| Параметр | Значение |
|----------|----------|
| **Rails** | 6.0.3.2 |
| **Ruby** | 2.7.4p191 |
| **Asset Pipeline** | Webpacker (`app/javascript/packs/`) |
| **Turbolinks** | ❌ Не используется |
| **Стили ошибок** | Custom (не Bootstrap/Rails) |
| **modia.css** | Отдельный файл (`@import "modia"` в `application.scss`) |
| **jQuery** | ✅ Глобально доступен |
| **Legacy валидация** | `utils.js` → `.validate-on-click` handler |
| **Целевая форма** | `regulated_query_form` с `data: {component: "validation", modia_debug: 'true'}` |


### Этап 1: Подготовка (1 день)
```
app/javascript/packs/libs/modia/
├── core.js
├── index.js
├── components/
│   └── validation.js
├── services/
│   ├── logger.js
│   ├── debounce.js
│   ├── field-validator.js
│   └── field-error-renderer.js
└── configurations/
    └── validation-rules.js
```

### Этап 2: Подключение (1 день)
```javascript
// app/javascript/packs/application.js
import 'packs/libs/modia';  // ← Единая точка входа
```

```scss
// app/assets/stylesheets/application.scss
@import "modia";  // ← Уже есть
```

### Этап 3: Тестирование на форме (2-3 дня)
```erb
<!-- app/views/regulated_queries/_form.html.erb -->
<%= simple_form_for @regulated_query, 
    html: { 
      id: :regulated_query_form, 
      data: { 
        component: "validation",
        modia_debug: 'true'
      } 
    } do |f| %>
  
  <!-- Поля с required -->
  <%= f.input :name, required: true %>
  
  <!-- Шаблоны ошибок -->
  <div class="error-templates">
    <span class="text-danger" data-rule="required">Обязательное поле</span>
  </div>
  
  <!-- Кнопка (без .validate-on-click) -->
  <%= f.button :submit, 'Сохранить' %>
<% end %>
```

### Этап 4: Обратная совместимость
```javascript
// Защита от двойной валидации
// Legacy .validate-on-click продолжает работать на других формах
// Новая форма с data-component="validation" использует Modia
```

---

## ❓ Последний вопрос перед контрактом

**По стилям ошибок:** В `field-error-renderer.js` есть 3 стиля (`rails`, `bootstrap`, `custom`). 

Для custom-стиля нужно определить:
| Параметр | Вопрос |
|----------|--------|
| **Класс ошибки на поле** | Какой CSS класс добавляем к input при ошибке? (сейчас `.is-invalid` в `modia.css`) |
| **Класс контейнера** | Нужна ли обёртка `.field_with_errors` как в Rails? |
| **Позиция сообщения** | После поля / В контейнере `.form-group` / Отдельный элемент? |

**Можете ответить кратко или оставить по умолчанию (как в `modia.css` — `.is-invalid` + сообщение после поля).**

