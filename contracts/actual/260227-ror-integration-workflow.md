# 📋 Контракт: Интеграция Modia в RoR проект

**Файл**: `contracts/actual/260227-ror-integration-workflow.md`  
**Версия**: 1.0  
**Дата создания**: 2026-02-27  
**Время на реализацию**: 2-3 часа

---

## 🎯 Цель

Продемонстрировать работу валидации обязательных полей (`required`) фреймворка Modia на одной форме RoR проекта, сохранив обратную совместимость с legacy-валидацией `.validate-on-click`.

---

## 📊 Текущее состояние

### ✅ Уже выполнено:
- [x] Modia подключена в `application.js`: `import 'packs/libs/modia'`
- [x] jQuery доступен глобально
- [x] Файлы modia скопированы в `app/javascript/packs/libs/modia/`
- [x] `modia.css` импортирован в `application.scss`

### ⏳ Требуется сделать (2-3 часа):
- [ ] Настроить шаблоны ошибок для новой формы
- [ ] Добавить `data-component="validation"` к форме
- [ ] Протестировать валидацию required полей
- [ ] Проверить обратную совместимость

---

## 🔧 Этап 1: Настройка шаблонов ошибок (30 мин)

### Legacy шаблон (было):
```erb
<div class="invisible" id="error_span">
  <span class="text-danger"><%= t('errors.messages.blank') %></span>
</div>
```

### Новый шаблон (стало):
```erb
<div class="invisible error-templates" id="error_span">
  <span class="text-danger" data-rule="required"><%= t('errors.messages.blank') %></span>
</div>
```

**Изменения**:
1. Добавлен класс `.error-templates` (шаблон не удаляется при очистке)
2. Добавлен атрибут `data-rule="required"` (связь с правилом валидации)

**Примечание**: Для других правил (format, ajax и т.д.) оставить отдельные шаблоны как есть — они пока не используются Modia.

---

## 🔧 Этап 2: Конфигурация формы (30 мин)

### Целевая форма:
```erb
<%= simple_form_for @regulated_query, 
    html: { 
      id: :regulated_query_form, 
      data: { 
        component: "validation",
        modia_debug: 'true'  # Включить логирование
      } 
    } do |f| %>
  
  <!-- Поля с required -->
  <%= f.input :name, required: true %>
  
  <!-- Шаблоны ошибок -->
  <div class="invisible error-templates" id="error_span">
    <span class="text-danger"><%= t('errors.messages.blank') %></span>
  </div>
  
  <!-- Кнопки -->
  <button type="submit" class="btn btn-success mr-1">
    <%= t('.submit_button') %> v.2
  </button>
  
  <!-- Legacy кнопка (остаётся для обратной совместимости) -->
  <button type="submit" class="btn btn-primary mr-1 sql-where-submit validate-on-click">
    <%= t('.submit_button') %>
  </button>
<% end %>
```

---

## 🔧 Этап 3: Настройка стилей ошибок (30 мин)

### В `modia/services/field-error-renderer.js`:

**DEFAULT_CONFIG** (уже есть, проверить):
```javascript
export const DEFAULT_CONFIG = {
  // ...
  errorStyles: {
    rails: {
      containerClass: 'field_with_errors',  // ✅ Включить
      errorClass: 'form-error',
      messageClass: 'form-error-message'
    },
    bootstrap: {
      containerClass: '',
      errorClass: 'is-invalid',  // ✅ Включить
      messageClass: 'invalid-feedback'
    },
    custom: {
      containerClass: '',
      errorClass: '',
      messageClass: ''
    }
  },
  defaultStyle: 'bootstrap'  // По умолчанию bootstrap
};
```

### Позиция сообщения об ошибке:

**Как в legacy** (из `utils.js`):
```javascript
// Legacy: сообщение добавляется ПОСЛЕ поля, в .form-group
form_group.append($('#error_span').html());
```

**Modia** (уже реализовано в `field-error-renderer.js`):
```javascript
// Modia: вставляет в кэшированный контейнер (.form-group)
if (this.$container.length) {
  this.$container.append($element);
} else {
  $element.insertAfter(this.$errorScreen);
}
```

**Итог**: Позиция совпадает — сообщение вставляется в `.form-group` контейнер.

---

## 🔧 Этап 4: Тестирование (1 час)

### Чек-лист проверки:

| № | Сценарий | Ожидаемый результат | Статус |
|---|----------|---------------------|--------|
| 1 | Открыть страницу | Консоль чиста, `window.Modia` доступен | ⏳ |
| 2 | Кликнуть "v.2" с пустыми полями | Все required поля подсвечены `.is-invalid` | ⏳ |
| 3 | Проверить ошибки | Текст ошибок из `#error_span` отображается | ⏳ |
| 4 | Заполнить все поля | Ошибки исчезают при повторной валидации | ⏳ |
| 5 | Кликнуть legacy кнопку | Legacy валидация работает (не сломана) | ⏳ |
| 6 | Проверить консоль | Логи Modia с `modia_debug: 'true'` | ⏳ |

### Команды для проверки:
```bash
# 1. Перезапустить webpack
bin/webpack

# 2. Запустить Rails server
rails server

# 3. Открыть консоль браузера
# Проверить: window.Modia.version → '1.2.0'
```

---

## 🔧 Этап 5: Отключение стилей (30 мин)

После демонстрации — отключить стили, которые не используются в проекте.

### В `modia/services/field-error-renderer.js`:

**Изменить DEFAULT_CONFIG**:
```javascript
export const DEFAULT_CONFIG = {
  // ...
  errorStyles: {
    rails: {
      containerClass: '',  // ❌ ОТКЛЮЧИТЬ (было 'field_with_errors')
      errorClass: 'form-error',
      messageClass: 'form-error-message'
    },
    bootstrap: {
      containerClass: '',
      errorClass: '',  // ❌ ОТКЛЮЧИТЬ (было 'is-invalid')
      messageClass: 'invalid-feedback'
    },
    custom: {
      containerClass: '',
      errorClass: '',
      messageClass: ''
    }
  },
  defaultStyle: 'custom'  // Изменить на custom
};
```

**Или переопределить в форме**:
```erb
<%= simple_form_for @regulated_query, 
    html: { 
      data: { 
        component: "validation",
        component_validation_error_style: "custom"  # Переопределить стиль
      } 
    } do |f| %>
```

---

## 📋 Обратная совместимость

### Legacy → Modia mapping:

| Legacy атрибут | Modia атрибут | Статус |
|----------------|---------------|--------|
| `.validate-on-click` | `data-component="validation"` | ⚠️ Обе работают параллельно |
| `#error_span` | `.error-templates [data-rule="required"]` | ✅ Поддержка (уровень 3) |
| `.form-group` | `.form-group` | ✅ Совпадает |

### Защита от конфликтов:

**Пока НЕ требуется** — legacy и новая валидация работают на разных кнопках.

---

## 📚 Файлы для редактирования

### 1. Шаблон формы (ERB):
```
app/views/regulated_queries/_form.html.erb
```

**Изменения**:
- Добавить `data: { component: "validation", modia_debug: 'true' }`
- Обновить шаблон ошибок: добавить `error-templates` и `data-rule="required"`
- Добавить новую кнопку "v.2"

### 2. Конфигурация стилей (опционально):
```
app/javascript/packs/libs/modia/services/field-error-renderer.js
```

**Изменения**:
- Изменить `defaultStyle: 'custom'` (после демонстрации)
- Очистить `containerClass` и `errorClass` (после демонстрации)

---

## ⚠️ Известные ограничения

| Ограничение | Решение |
|-------------|---------|
| `.is-invalid` добавляется ко всем полям | Отключить в `DEFAULT_CONFIG` после демо |
| `.field_with_errors` обёртка | Отключить в `DEFAULT_CONFIG` после демо |
| Логирование в консоль | Отключить убрав `modia_debug: 'true'` |

---

## ✅ Критерии завершения

- [ ] Форма с `data-component="validation"` валидирует required поля
- [ ] Ошибки отображаются в `.form-group` контейнере
- [ ] Legacy валидация (`.validate-on-click`) продолжает работать
- [ ] Консоль браузера чиста от ошибок
- [ ] Логи Modia видны при `modia_debug: 'true'`
- [ ] Стили `.is-invalid` и `.field_with_errors` отключены (после демо)

---

## 📝 Примечания

1. **Время**: 2-3 часа на всю интеграцию
2. **Приоритет**: Только required валидация (другие правила пока не трогаем)
3. **Стили**: Включить → продемонстрировать → отключить
4. **Legacy**: Не ломать существующую валидацию

---

**Последнее обновление**: 2026-02-27 15:45 (МСК)  
**Ответственный**: Разработчик + ИИ  
**Статус**: Готов к реализации

---
