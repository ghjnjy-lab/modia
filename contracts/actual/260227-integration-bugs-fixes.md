# 🐛 Контракт: Исправления, выявленные при интеграции

**Файл**: `contracts/actual/260227-integration-bugs-fixes.md`  
**Версия**: 1.0  
**Дата**: 2026-02-27  
**Статус**: Требует утверждения → Реализация → `contracts/done/`

---

## 🎯 Цель

Зафиксировать ошибки и edge cases, выявленные при интеграции Modia v1.2.0 в Rails-проект, с описанием причин, решений и профилактических мер.

---

## 📋 Список исправлений

### 🔴 Bug #1: Конфликт static property / getter в наследовании

| Поле | Значение |
|------|----------|
| **Файл** | `modia/components/validation.js` |
| **Симптом** | `Uncaught TypeError: Cannot set property componentName of function BaseComponent... which has only a getter` |
| **Причина** | `BaseComponent.componentName` объявлен как `static get`, а `ValidationComponent.componentName` — как `static componentName =` |
| **Решение** | Привести к единому стилю: использовать getter в потомках |

```diff
// Было ❌
export class ValidationComponent extends BaseComponent {
  static componentName = 'validation';

// Стало ✅
export class ValidationComponent extends BaseComponent {
  static get componentName() {
    return 'validation';
  }
```

**Профилактика**: Добавить в `CONTRIBUTING.md` правило: «Все статические свойства-переопределения должны использовать getter, если родитель использует getter».

---

### 🔴 Bug #2: `loadRules()` проверяет только `$valueSource`

| Поле | Значение |
|------|----------|
| **Файл** | `modia/services/field-validator.js` |
| **Симптом** | Поля с `data-input-value-source` не валидируются, если `required` на видимом элементе, а не на источнике |
| **Причина** | Метод `loadRules()` фильтровал правила только по `this.$valueSource.is(rule.selector)` |
| **Решение** | Проверять оба элемента: `$valueSource` И `$errorScreen` |

```diff
loadRules() {
  this.applicableRules = this.validationRules.filter(rule => {
    if (!rule || !rule.selector) return false;
    
-   return this.$valueSource.is(rule.selector);
+   return this.$valueSource.is(rule.selector) || 
+          this.$errorScreen.is(rule.selector);
  });
  // ...
}
```

**Профилактика**: Добавить тест на сценарий `data-input-value-source + required на errorScreen`.

**Добавил от Автора**: свойство quired на скрытом элементе можно приравнять к описанию на декларативную валидацию. Т.е. создавать, но не активировать сразу - рассмотреть предложение нужно.

---

### 🟡 Bug #3: Кэширование правил не учитывает динамические атрибуты

| Поле | Значение |
|------|----------|
| **Файл** | `modia/services/field-validator.js` |
| **Симптом** | Если `required` добавляется JS после инициализации Modia, правило не применяется |
| **Причина** | Правила кэшируются в конструкторе, `loadRules()` не вызывается повторно при валидации |
| **Решение** | Вызывать `loadRules()` в начале `validate()` для актуализации правил |

```diff
validate() {
  this.clearError();
+ this.loadRules();  // ← Перезагрузка правил перед валидацией
  
  if (!this.isVisibleForValidation()) {
    return true;
  }
  // ...
}
```

**Профилактика**: 
- Документировать: «Атрибуты валидации должны присутствовать до инициализации Modia, либо вызывать `validator.loadRules()` после динамических изменений».
- Рассмотреть `MutationObserver` для авто-обновления (v1.3).

---

### 🟡 Bug #4: Native HTML5 validation блокирует скрытые required поля

| Поле | Значение |
|------|----------|
| **Контекст** | Интеграция с Rails, скрытые поля + `required` |
| **Симптом** | `An invalid form control with name='...' is not focusable` — браузер блокирует отправку |
| **Причина** | Браузер видит `textarea[required]` с `display:none` и блокирует submit |
| **Решение** (временное) | Сделать поле «технически видимым», но скрытым от пользователя:

```erb
<!-- Было ❌ -->
<div class="d-none">
  <%= fv.input :field, required: true %>
</div>

<!-- Стало ✅ -->
<div style="position:absolute; left:-9999px; opacity:0; pointer-events:none; height:0; overflow:hidden;">
  <%= fv.input :field, required: true %>
</div>
```

**Решение** (архитектурное, v1.3): 
- Добавить опцию `data-modia-no-native` для отключения native validation на уровне формы.
- Документировать best practice для скрытых полей.

**Комментарий автора** - сомнительное решение - делать поле "технически видимым". Нужно другое решение
---

### 🟢 Bug #5: Несоответствие класса шаблона ошибок (singular/plural)

| Поле | Значение |
|------|----------|
| **Файлы** | `modia.css`, `docs/`, `examples/` |
| **Симптом** | Примеры используют `.error-templates`, код ищет `.error-template` |
| **Причина** | Расхождение в именовании при рефакторинге |
| **Решение** | Унифицировать на **единственное число** `.error-template` (соответствует `DEFAULT_CONFIG.errorTemplateClass`) |

```diff
// modia/modia.css
- .error-templates {
+ .error-template {
    display: none !important;
  }

// docs/component/validation.md
- <div class="error-templates">
+ <div class="error-template">
```

**Профилактика**: Добавить линтер-проверку на согласованность CSS-классов между кодом и документацией.

**Комментарий автора** - один раз согласовать, и зафиксировать в контракте. из-за этого линтер не требуется

---

### 🟢 Bug #6: Отсутствие guard от legacy-кнопок `.validate-on-click`

| Поле | Значение |
|------|----------|
| **Файл** | `modia/components/validation.js` |
| **Симптом** | Modia валидирует форму при клике на legacy-кнопку, вызывая двойную валидацию |
| **Причина** | `_handleSubmitClick()` не проверяет наличие legacy-классов |
| **Решение** | Добавить метод `_isLegacyButton()` и guard в обработчик:

```javascript
_isLegacyButton(event) {
  const $button = $(event.target).closest('button[type="submit"], input[type="submit"]');
  return $button.hasClass('validate-on-click');
}

_handleSubmitClick(event) {
  // Guard: пропускаем legacy-кнопки
  if (this._isLegacyButton(event)) {
    logger.info('Legacy-кнопка обнаружена, Modia валидация пропущена', 'ValidationComponent');
    return true;
  }
  
  const isValid = this.validate();
  // ...
}
```

**Профилактика**: 
- Документировать в `ROADMAP.md`: «Поддержка legacy-классов будет удалена в v2.0».
- Добавить warning в консоль при обнаружении `.validate-on-click`.

**Комментарий Автора** - в примере зашит класс на проверку одного селектора на одно правило. Нужно сделать селектор в конфиге правила, что-бы для каждого правила настраивать свою проверку на breakSelector значение. - это должно конфигурироваться под каждое правило.

---

### 🟢 Bug #7: jQuery глобальная доступность — `$` есть, `jQuery` нет

| Поле | Значение |
|------|----------|
| **Контекст** | Webpacker + Rails, импорт jQuery |
| **Симптом** | `ReferenceError: $ is not defined` в плагинах, хотя `$` доступен в консоли |
| **Причина** | Modia ожидает `window.jQuery`, но в `application.js` присваивание выполнялось раздельно |
| **Решение** | Гарантировать атомарное присваивание в начале `application.js`:

```javascript
// ✅ Правильно
import $ from 'jquery';
window.$ = window.jQuery = $;  // Один оператор, оба свойства
```

**Профилактика**: Добавить в `CONTRIBUTING.md` раздел «Подключение jQuery для Modia» с примером.

---

## 📊 Сводная таблица

| # | Bug | Severity | Файл | Статус |
|---|-----|----------|------|--------|
| 1 | static getter conflict | 🔴 Critical | `validation.js` | ✅ Fixed |
| 2 | loadRules() только $valueSource | 🔴 Critical | `field-validator.js` | ✅ Fixed |
| 3 | Динамические атрибуты | 🟡 Major | `field-validator.js` | ✅ Fixed |
| 4 | Native validation + hidden | 🟡 Major | ERB шаблоны | 📋 Workaround |
| 5 | error-template vs templates | 🟢 Minor | `modia.css`, `docs/` | ✅ Fixed |
| 6 | Legacy button guard | 🟢 Minor | `validation.js` | ✅ Fixed |
| 7 | jQuery global export | 🟢 Minor | `application.js` | ✅ Fixed |

---

## 🔄 План внедрения исправлений

### Этап 1: Критические баги (v1.2.1)
- [ ] Исправить #1 (getter)
- [ ] Исправить #2 (loadRules на обоих элементах)
- [ ] Исправить #3 (вызов loadRules в validate)
- [ ] Выпустить патч-версию

### Этап 2: Улучшения совместимости (v1.3.0)
- [ ] Реализовать #4 (опция no-native-validation)
- [ ] Добавить MutationObserver для динамических атрибутов
- [ ] Унифицировать документацию (#5)

### Этап 3: Очистка legacy (v2.0.0)
- [ ] Удалить поддержку `.validate-on-click` (#6)
- [ ] Убрать fallback на legacy-шаблоны
- [ ] Обновить миграционный гайд

---

## ✅ Критерии завершения

- [ ] Все исправления применены в коде
- [ ] Тесты обновлены (добавлены кейсы для `data-input-value-source`)
- [ ] Документация обновлена (`CONTRIBUTING.md`, `ROADMAP.md`)
- [ ] Контракт перемещён в `contracts/done/260227-integration-bugs-fixes.md`
- [ ] Выпущен changelog для v1.2.1

---

**Последнее обновление**: 2026-02-27 20:15 (МСК)  
**Ответственный**: Разработчик + ИИ  
**Статус**: Готов к утверждению

