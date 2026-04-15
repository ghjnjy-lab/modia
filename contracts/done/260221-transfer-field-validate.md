## 🎯 1. ГЛОБАЛЬНАЯ ЗАДАЧА (кратко)

Разработка фреймворка **Modia** — модульная JavaScript-библиотека для валидации форм с декларативным API, поддержкой legacy-кода, 5-уровневой иерархией сообщений и полной документацией.

---

## 📊 2. ЗАДАЧА СРЕДНЕГО УРОВНЯ (текущий этап)

**Название этапа:** Рефакторинг сервисов валидации + тестовое покрытие

**Статус:** ⏳ В работе (FieldValidator готов на 95%, тесты на 90%)

**Порядок действий (алгоритм):**
1. [x] Собрать имеющиеся контракты (`contracts/actual/`)
2. [x] Обновить код сервисов (`modia/services/field-validator.js`)
3. [x] Создать примеры-тесты (`examples/service/field-validator/test-0{1-5}.html`)
4. [ ] Обновить документацию (`docs/service/`, `api/service/`)
5. [ ] Переместить контракты в `contracts/done/`

**Текущее состояние по пунктам:**
| Пункт | Статус | Примечание |
|-------|--------|------------|
| 1. Контракты | ✅ | `260220-services-field-validator.md` актуализирован |
| 2. Код сервисов | ⚠️ | FieldValidator: `validate()` и `getFieldValue()` готовы, `clearError()` требует доработки для checkbox-групп |
| 3. Примеры-тесты | ⚠️ | 5/5 создано, test-05 требует финальной проверки checkbox-очистки |
| 4. Документация | ❌ | Не начато |
| 5. Архивация | ❌ | Не начато |

**Известные проблемы:**
1. `clearError()` не удаляет класс `is-invalid` с checkbox-групп при комбинированной подсветке
2. Debug-логи в `validate()` (временные, для отладки) — нужно убрать перед финализацией
3. Checkbox-валидация: `getFieldValue()` должен проверять `:checked`, а не `.val()` (исправлено ✅)

---

## 🔥 3. ТЕКУЩАЯ ЗАДАЧА (срочно)

**Название:** Финализация `clearError()` для комбинированной подсветки checkbox-групп

**Проблема:**
При валидации checkbox-группы (`name='interests[]'`) применяется комбинированная подсветка: класс `is-invalid` на всех полях + ошибка на контейнере `.form-group`. При вызове `clearError()` текст ошибки очищается, но класс `is-invalid` остаётся на checkbox'ах.

**Решение (согласовано):**
```javascript
// В field-validator.js — метод clearError():
clearError() {
  // Удаляем класс ошибки со ВСЕХ полей в группе
  this.$valueSource.removeClass('is-invalid');
  
  // Очищаем ошибку через рендерер
  this.errorRenderer.clearError();
  
  // Для checkbox/radio групп — также очищаем контейнер
  if (this._isFieldArray() && this._isCheckboxOrRadioGroup()) {
    const $container = this.$valueSource.first().closest('.form-group');
    if ($container.length > 0) {
      const containerRenderer = new FieldErrorRenderer($container);
      containerRenderer.clearError();
    }
  }
}

// Вспомогательные методы (добавить в класс):
_isCheckboxOrRadioGroup() {
  if (this.$valueSource.length === 0) return false;
  const firstInput = this.$valueSource.first();
  const type = firstInput.attr('type');
  return type === 'checkbox' || type === 'radio';
}

_isFieldArray() {
  return this.$valueSource.length > 1;
}
```

**Проверка:**
1. Открыть `test-05-arrays.html`, Секция 3 (Checkbox группы)
2. Снять все галочки → нажать «Валидировать» → ошибка + красная подсветка всех 3 checkbox
3. Нажать «Очистить ошибку» → текст ошибки исчез + класс `is-invalid` удалён со всех checkbox
4. В консоли: нет ошибок, логи корректны

---

## 📁 4. НЕОБХОДИМЫЕ ФАЙЛЫ (для продолжения)

### Группа 1: Критично 🔴 (ядро валидации)
| Файл | Важность | Что брать | Порядок |
|------|----------|-----------|---------|
| `modia/services/field-validator.js` | 🔴 | Класс FieldValidator, методы validate/clearError/getFieldValue | 1 |
| `modia/services/field-error-renderer.js` | 🔴 | FieldErrorRenderer, DEFAULT_CONFIG | 2 |
| `modia/services/logger.js` | 🔴 | Система логирования (info/warn/error) | 3 |

### Группа 2: Высокий приоритет 🟡 (тесты)
| Файл | Важность | Что брать | Порядок |
|------|----------|-----------|---------|
| `examples/service/field-validator/test-05-arrays.html` | 🟡 | Тест checkbox-групп, mockValidationRules | 1 |
| `modia/configurations/validation-rules.js` | 🟡 | Интерфейс ValidationRule, пример правила required | 2 |

### Группа 3: Справочно 🟢 (контекст)
| Файл | Важность | Что брать | Порядок |
|------|----------|-----------|---------|
| `contracts/actual/260220-services-field-validator.md` | 🟢 | Контракт сервиса, JSDoc интерфейсов | 1 |
| `examples/service/field-validator/test-0{1-4}.html` | 🟢 | Примеры других сценариев (для консистентности) | 2 |

**Общий вес:** ~2500 строк кода  
**Минимальный набор:** `field-validator.js` + `test-05-arrays.html`

---

## 🚀 5. СТАРТОВЫЙ ПРОМПТ (для новой сессии)

```
Привет! Продолжаем работу над Modia Framework.

КОНТЕКСТ:
FieldValidator service почти готов. Реализована валидация с 5-уровневой иерархией сообщений, 
комбинированная подсветка для checkbox-групп, зависимость от интерфейса ValidationRule. 
Осталось финализировать clearError() для checkbox-групп и убрать debug-логи.

ЧТО УЖЕ СДЕЛАНО:
✅ FieldValidator: validate(), getFieldValue(), loadRules() — готовы
✅ 5 тестов создано (test-01 — test-05)
✅ Checkbox-валидация: getFieldValue() проверяет :checked
✅ Комбинированная подсветка в validate() реализована

ТЕКУЩАЯ ЗАДАЧА:
1. В field-validator.js: добавить методы _isCheckboxOrRadioGroup() и _isFieldArray()
2. Обновить clearError(): удалять is-invalid со всех полей + очищать контейнер
3. Убрать debug-логи из validate() (оставить только info/warn/error по контракту)
4. Протестировать в test-05-arrays.html: Секция 3 (Checkbox)

ФАЙЛЫ ПРИКРЕПЛЕНЫ ВЫШЕ. Начинай с анализа field-validator.js и test-05-arrays.html.
```

---

## 📝 6. ДОПОЛНИТЕЛЬНАЯ ИНФОРМАЦИЯ

### Архитектурные принципы:
- FieldValidator зависит от интерфейса `ValidationRule`, а не от конкретного конфига
- Сервис НЕ знает о компонентах, событиях или DOM-событиях
- Идемпотентность: `validate()` и `clearError()` можно вызывать многократно
- 5 уровней сообщений: inline → container → separate → default → fallback

### Известные ограничения:
- Checkbox/radio группы требуют специальной обработки в `getFieldValue()` (проверка `:checked`)
- Комбинированная подсветка создаёт временный `FieldErrorRenderer` для контейнера (не кэшируется)
- Debug-логи в `validate()` — временные, для отладки тестов

### Следующие шаги (после текущей задачи):
1. Убрать debug-логи из `field-validator.js`
2. Создать `docs/service/field-validator.md` (User Guide)
3. Создать `api/service/field-validator.md` (API Reference)
4. Переместить контракт в `contracts/done/`
5. Git commit: `feat(field-validator): final clearError for checkbox groups`

### Контакты/ссылки:
- Репозиторий: `~/work/modia/`
- Тесты: `examples/service/field-validator/`
- Контракты: `contracts/actual/` → `contracts/done/`

