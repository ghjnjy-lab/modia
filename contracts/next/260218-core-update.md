**Дата:** 2026-02-18  
**Статус:** План (next)  
**Версия целевая:** v1.3+

---

## ✅ Реализовано в v1.2.0

| № | Улучшение | Статус |
|---|-----------|--------|
| 1 | `extractConfig()` с конвертацией типов | ✅ Реализовано |
| 2 | `_on()` / `_off()` с трекингом handlers | ✅ Реализовано |
| 3 | `setContainer()` / `onStateChange()` | ✅ Реализовано |
| 4 | Событие `modia:component-created` | ✅ Реализовано |
| 5 | Событие `modia:scanned` | ✅ Реализовано |
| 6 | Очистка `this._eventHandlers` в `destroy()` | ✅ Реализовано |

---

## 🎯 Отложено на v1.3+

### 1. Debug Mode в BaseComponent

**Было в core.bk.js:**
```js
static isDebugMode() {
  if ($(document.body).attr('data-modia-mode') === 'debug') return true;
  return window.Modia?.config?.debug || false;
}

constructor(element) {
  super(element);
  this.debugMode = BaseComponent.isDebugMode();
}

_log(message, level = 'info') {
  if (!this.debugMode) return;
  const timestamp = new Date().toLocaleTimeString();
  const logMessage = `[${timestamp}] [${this.constructor.name}] ${message}`;
  console[level === 'error' ? 'error' : 'log'](logMessage);
}
```

**Решение:** Перенести в DebugComponent (отдельный модуль v1.3+)

---

### 2. EventBus (глобальная шина событий)

**План:**
```js
// modia/services/event-bus.js
export class EventBus {
  constructor() {
    this.events = {};
  }

  on(event, callback) {
    if (!this.events[event]) {
      this.events[event] = [];
    }
    this.events[event].push(callback);
  }

  off(event, callback) {
    if (!this.events[event]) return;
    this.events[event] = this.events[event].filter(cb => cb !== callback);
  }

  trigger(event, data) {
    if (!this.events[event]) return;
    this.events[event].forEach(callback => callback(data));
  }
}

export const eventBus = new EventBus();
```

---

### 3. LocalContainer (локальные контейнеры)

**План:**
```js
// Для вложенных компонентов
class ValidationComponent extends BaseComponent {
  constructor(element) {
    super(element);
    this.localContainer = new Container();
  }
}
```

---

### 4. Рекурсивное сканирование

**План:**
```js
// ComponentScanner.scan() сканирует внутри компонентов
// Для динамического контента внутри модалок
```

---

## 📊 Критерии принятия v1.3

| № | Критерий | Статус |
|---|----------|--------|
| 1 | DebugComponent вынесен в отдельный модуль | ⏳ |
| 2 | EventBus работает с подпиской/отпиской | ⏳ |
| 3 | LocalContainer для вложенных компонентов | ⏳ |
| 4 | Рекурсивное сканирование после AJAX | ⏳ |
| 5 | Документация обновлена | ⏳ |

---

**Последнее обновление:** 2026-02-18  
**Статус:** Ожидает тестирования v1.2

## обеспечение ID для компонента при инициализации. Способ на выбор

### Метод: ensureElementId($element, prefix = 'modia')

**Назначение:** Гарантирует наличие ID у элемента

**Логика:**
1. Проверяет наличие `id` атрибута
2. Если есть → возвращает существующий ID
3. Если нет → генерирует уникальный ID и назначает элементу

**Генерация ID:**
```javascript
const id = `${prefix}-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
```

**Логирование:**
- Если ID сгенерирован → `logger.warn()` (временное решение)
- Формат: `[BaseComponent] Сгенерирован ID для элемента: {id}`

**Возвращает:** `string` — ID элемента

### для BaseComponent добавить Генерация ID для элементов без ID

_generateElementId($element, prefix = 'modia-field') {
  let id = $element.attr('id');
  
  if (!id) {
    // Генерируем уникальный ID
    id = `${prefix}-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
    $element.attr('id', id);
    logger.info(`Сгенерирован ID для элемента: ${id}`, 'FieldErrorRenderer');
  }
  
  return id;
}

# Контракт: BaseComponent — Базовый класс компонентов

## Версия
1.3.0 (обновление для ID-генерации)

## Метод: ensureElementId($element, prefix = 'modia')

**Назначение:** Гарантирует наличие ID у элемента

**Логика:**
1. Проверяет наличие `id` атрибута
2. Если есть → возвращает существующий ID
3. Если нет → генерирует уникальный ID и назначает элементу

**Генерация ID:**
```javascript
const id = `${prefix}-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;