
# 🔧 Рефакторинг index.js — План улучшений

**Дата создания:** 2026-02-18  
**Статус:** План (next)  
**Приоритет:** Средний  
**Версия целевая:** v1.3+

---

## 📋 Текущее состояние

Файл: `modia/index.js`  
Версия: 1.2.0  
Оценка архитектуры: ⭐⭐⭐☆☆ (3.5/5)

---

## 🎯 Выявленные проблемы

| № | Проблема | Приоритет | Влияние |
|---|----------|-----------|---------|
| 1 | Мёртвый импорт `container` из `core.js` | 🔴 Высокий | Путаница, лишний байт-код |
| 2 | Жёсткая зависимость от конкретных компонентов | 🟡 Средний | Нарушение Open/Closed Principle |
| 3 | `DebugComponent` — магическая инициализация | 🟡 Средний | Нарушение принципа явных зависимостей |
| 4 | Версия хардкодом в файле | 🟢 Низкий | Риск рассинхронизации |
| 5 | Глобальная переменная `window.__modia_initialized` | 🟢 Низкий | Загрязнение глобальной области |
| 6 | Закомментированный Turbolinks код | 🟡 Средний | Технический долг |
| 7 | `ComponentScanner.instances` в публичном API | 🟡 Средний | Внутреннее свойство экспонируется |

---

## 🔧 Предложения по улучшению

### 1. Удалить мёртвый импорт

**Было:**
```js
import { ComponentScanner, container } from './core.js';
```

**Стало:**
```js
import { ComponentScanner } from './core.js';
```

**Обоснование:** `container` импортируется, но не используется в файле.

---

### 2. Вынести версию в отдельный файл

**Новый файл:** `modia/version.js`
```js
/**
 * Modia Version
 * @type {string}
 */
export const VERSION = '1.2.0';
```

**Изменение в index.js:**
```js
import { VERSION } from './version.js';

window.Modia = {
  version: VERSION,
  // ...
};
```

**Обоснование:** Единый источник истины для версии, легче обновлять при релизе.

---

### 3. Явная регистрация DebugComponent

**Было:**
```js
// ComponentScanner.register(DebugComponent);
// ⚠️ DebugComponent НЕ регистрируется через ComponentScanner
// Он инициализируется автоматически при импорте
```

**Стало:**
```js
ComponentScanner.register(DebugComponent);
```

**ИЛИ** (если DebugComponent — сервис, а не компонент):

**Переместить в сервисы:**
```
modia/
├── components/
│   └── validation.js
└── services/
    ├── logger.js
    └── debug.js  ← переместить из components/
```

**Обоснование:** Принцип явных зависимостей. Компоненты регистрируются явно, сервисы импортируются.

---

### 4. Опциональная интеграция Turbolinks

**Было:**
```js
// ============================================================================
// Поддержка Turbolinks (⏳ v1.3+)
// ============================================================================
// if (window.Turbolinks) {
//   document.addEventListener('turbolinks:load', () => {
//     logger.info('Turbolinks:load — сканирование', 'Index');
//     ComponentScanner.scan();
//   });
// }
```

**Стало:**
```js
// ============================================================================
// Поддержка Turbolinks (v1.3+)
// ============================================================================
import { initTurbolinks } from './integrations/turbolinks.js';
initTurbolinks();
```

**Новый файл:** `modia/integrations/turbolinks.js`
```js
import { ComponentScanner } from '../core.js';
import { logger } from '../services/logger.js';

/**
 * Инициализация поддержки Turbolinks
 * Опциональная зависимость — не ломает работу без Turbolinks
 */
export function initTurbolinks() {
  if (window.Turbolinks) {
    document.addEventListener('turbolinks:load', () => {
      logger.info('Turbolinks:load — сканирование', 'Index');
      ComponentScanner.scan();
    });
  }
}
```

**Обоснование:** Вынос опциональных зависимостей в отдельные модули.

---

### 5. Скрыть внутреннее API

**Было:**
```js
debug: {
  isEnabled() { return DebugComponent.isEnabled(); },
  getMode() { return DebugComponent.getMode(); },
  getComponentsRegistry() { return ComponentScanner.instances || []; }
}
```

**Стало:**
```js
debug: {
  isEnabled() { return DebugComponent.isEnabled(); },
  getMode() { return DebugComponent.getMode(); },
  getComponentsRegistry() { 
    // Возвращаем копию, чтобы нельзя было модифицировать извне
    return [...(ComponentScanner.instances || [])]; 
  }
}
```

**Обоснование:** Защита внутреннего состояния от внешней модификации.

---

### 6. Улучшение защиты от двойной инициализации

**Было:**
```js
if (window.__modia_initialized) {
  return;
}
// ...
window.__modia_initialized = true;
```

**Стало (вариант с Symbol):**
```js
const MODIA_INITIALIZED = Symbol('modia:initialized');

if (window[MODIA_INITIALIZED]) {
  return;
}
// ...
window[MODIA_INITIALIZED] = true;
```

**ИЛИ** (оставить как есть, но задокументировать):
```js
/**
 * Флаг инициализации Modia
 * @type {boolean}
 * @private
 */
if (window.__modia_initialized) {
  return;
}
// ...
window.__modia_initialized = true;
```

**Обоснование:** Symbol невозможно перезаписать случайно, но усложняет отладку.

---

## 📁 Предлагаемая структура после рефакторинга

```
modia/
├── index.js                    ← Точка входа (очищенная)
├── version.js                  ← НОВОЕ: версия фреймворка
├── core.js                     ← Базовые классы
├── modia.css                   ← Базовые стили
│
├── components/
│   ├── validation.js
│   └── debug.js                ← Или переместить в services/
│
├── services/
│   ├── logger.js
│   └── debug.js                ← Если перемещаем из components/
│
├── configurations/
│   └── validation-rules.js
│
└── integrations/               ← НОВОЕ: опциональные интеграции
    └── turbolinks.js
```

---

## ✅ Критерии принятия рефакторинга

| № | Критерий | Статус |
|---|----------|--------|
| 1 | Все импорты используются в файле | ⏳ |
| 2 | Версия вынесена в отдельный файл | ⏳ |
| 3 | DebugComponent зарегистрирован явно или перемещён в сервисы | ⏳ |
| 4 | Turbolinks вынесен в отдельный модуль | ⏳ |
| 5 | Внутренние свойства защищены от модификации | ⏳ |
| 6 | Нет закомментированного кода в файле | ⏳ |
| 7 | Все изменения обратно совместимы с v1.2.0 | ⏳ |

---

## 🔄 План реализации

| Этап | Действие | Оценка | Приоритет |
|------|----------|--------|-----------|
| 1 | Удалить мёртвый импорт `container` | 5 мин | 🔴 Высокий |
| 2 | Создать `version.js`, обновить `index.js` | 15 мин | 🟢 Низкий |
| 3 | Решить судьбу `DebugComponent` (регистрация или перенос) | 30 мин | 🟡 Средний |
| 4 | Вынести Turbolinks в `integrations/turbolinks.js` | 30 мин | 🟡 Средний |
| 5 | Защитить `getComponentsRegistry()` | 10 мин | 🟡 Средний |
| 6 | Удалить закомментированный код | 5 мин | 🔴 Высокий |
| 7 | Обновить документацию `docs/api/index.md` | 20 мин | 🟡 Средний |

**Итого:** ~2 часа

---

## ⚠️ Риски

| Риск | Вероятность | Влияние | Митигация |
|------|-------------|---------|-----------|
| Поломка обратной совместимости | Низкая | Высокое | Тестирование на примерах v1.2 |
 | Рассинхронизация версии | Низкая | Среднее | Автоматизация через package.json |
| Конфликты при слиянии | Средняя | Низкое | Отдельная ветка `feature/260218-index-refactor` |

---

## 📚 Связанная документация

| Файл | Действие |
|------|----------|
| `docs/api/index.md` | Обновить после рефакторинга |
| `docs/components/index.md` | Обновить после рефакторинга |
| `contracts/actual/260217-index-workflow.md` | Переместить в `contracts/done/` после рефакторинга |
| `ROADMAP.md` | Добавить задачу в v1.3 |

---

## 🎯 Решение для утверждения

**Вопросы перед началом:**

1. **DebugComponent:** Оставляем в `components/` с явной регистрацией ИЛИ переносим в `services/`?
2. **Symbol для флага инициализации:** Используем Symbol ИЛИ оставляем `window.__modia_initialized` с документацией?
3. **Версия:** Выносим в `version.js` ИЛИ оставляем хардкод (проще для v1.2)?
4. **Turbolinks:** Выносим в `integrations/` сейчас ИЛИ откладываем на v1.3?

**Требуется утверждение:** Да/Нет + ответы на вопросы выше.

---

**Последнее обновление:** 2026-02-18  
**Статус:** Ожидает утверждения



---

## 📊 Итог

Файл `contracts/next/260218-index-refactor.md` создан со всеми предложениями по рефакторингу `index.js`.

**Содержит:**
- ✅ 7 выявленных проблем с приоритетами
- ✅ 6 конкретных предложений с кодом «Было/Стало»
- ✅ Предлагаемую структуру каталогов
- ✅ Критерии принятия
- ✅ План реализации (~2 часа)
- ✅ Оценку рисков
- ✅ Вопросы для утверждения перед началом

