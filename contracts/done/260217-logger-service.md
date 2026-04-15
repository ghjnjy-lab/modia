<!-- Версия: 1.0 | Последнее обновление: 2026-02-17 -->

# Контракт: Logger Service

## Тип
Singleton сервис (без состояния, без конфигурации)

## Расположение
`modia/services/logger.js`

## Ответственность

| ✅ Делает | ❌ Не делает |
|-----------|--------------|
| Принимает логи от всех частей фреймворка | Не решает, включён ли debug (это DebugComponent) |
| Пишет в консоль если режим активен | Не создаёт UI панель (v1.3+) |
| Поддерживает уровни: info, warn, error, success | Не хранит историю логов (v1.3+) |
| Добавляет префикс `[Modia]` и контекст | Не блокируется через ENV (v1.3+) |
| Экспортирует удобный API: `log()`, `info()`, `warn()`, `error()`, `success()` | Не требует инициализации |

## Интерфейс

```javascript
// Импорт
import { logger } from '../services/logger.js';

// Использование
logger.log(message, level, context);
logger.info(message, context);
logger.warn(message, context);
logger.error(message, context);
logger.success(message, context);

// Через глобальный API (после инициализации)
Modia.log(message, level, context);
Modia.info(message, context);
Modia.warn(message, context);
Modia.error(message, context);
Modia.success(message, context);
```

## Режимы работы

| Режим | GET-параметр | Data-атрибут | Куда пишет | Статус |
|-------|--------------|--------------|------------|--------|
| Console | `?modia-log` | `data-modia-log` | `console.log()` | ✅ v1.2 |
| Debug | `?modia-debug` | `data-modia-debug` | Console + Panel (v1.3+) | ✅ v1.2 (console) |
| Diagnostics | `?modia-diag` | `data-modia-diag` | Console (расширенная информация) | ⏳ v1.3+ |
| Panel | `?modia-panel` | `data-modia-panel` | UI панель | ⏳ v1.3+ |

## Проверка активности

```javascript
// Logger проверяет при каждом вызове (не кэширует)
function isActive() {
  // 1. GET-параметры
  const urlParams = new URLSearchParams(window.location.search);
  if (urlParams.has('modia-log')) return true;
  if (urlParams.has('modia-debug')) return true;
  if (urlParams.has('modia-diag')) return true;
  if (urlParams.has('modia-panel')) return true;
  
  // 2. Data-атрибуты на любом элементе
  if ($('[data-modia-log]').length > 0) return true;
  if ($('[data-modia-debug]').length > 0) return true;
  if ($('[data-modia-diag]').length > 0) return true;
  if ($('[data-modia-panel]').length > 0) return true;
  
  return false;
}
```

## Уровни логирования

| Уровень | Метод | Console метод | Цвет (v1.3+) |
|---------|-------|---------------|--------------|
| `info` | `logger.info()` | `console.log()` | Синий |
| `warn` | `logger.warn()` | `console.warn()` | Жёлтый |
| `error` | `logger.error()` | `console.error()` | Красный |
| `success` | `logger.success()` | `console.log()` | Зелёный |
| `log` (default) | `logger.log()` | `console.log()` | Серый |

## Блокировка для продакшена (v1.3+)

```javascript
// ⏳ Запланировано для v1.3
// Конфигурация через ENV или глобальную переменную
window.MODIA_LOG_ENABLED = false; // Блокирует все режимы
window.MODIA_LOG_LEVEL = 'error'; // Только ошибки
```

## Зависимости

| Модуль | Тип | Назначение |
|--------|-----|------------|
| jQuery | Внешняя | Проверка data-атрибутов |
| DebugComponent | Внутренняя | Активация режимов (v1.3+) |

## Критерии проверки

- [ ] `logger.info('message')` пишет в консоль при активном режиме
- [ ] `logger.info('message')` НЕ пишет в консоль без активного режима
- [ ] Префикс `[Modia]` добавляется автоматически
- [ ] Контекст добавляется в лог
- [ ] Все 5 уровней работают
- [ ] GET-параметры работают без значения (`?modia-log`)
- [ ] Data-атрибуты работают на любом элементе

## План развития (v1.3+)

| Функция | Описание | Статус |
|---------|----------|--------|
| Блокировка через ENV | `window.MODIA_LOG_ENABLED = false` | ⏳ v1.3 |
| Уровень логирования | `window.MODIA_LOG_LEVEL = 'error'` | ⏳ v1.3 |
| История логов | Хранение последних N записей | ⏳ v1.3 |
| Экспорт логов | `logger.export()` → JSON | ⏳ v1.4 |
| Remote logging | Отправка логов на сервер | ⏳ v1.5 |