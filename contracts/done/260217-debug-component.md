<!-- Версия: 1.0 | Последнее обновление: 2026-02-17 -->

# Контракт: DebugComponent

## Тип
Компонент (расширяет BaseComponent)

## Расположение
`modia/components/debug.js`

## Ответственность

| ✅ Делает | ❌ Не делает |
|-----------|--------------|
| Активирует режимы отладки при наличии триггера | Не логирует сам (это Logger) |
| Проверяет триггеры при инициализации | Не требует явного `[data-component="debug"]` |
| Управляет состоянием debug-режимов | Не создаёт UI панель в v1.2 |
| Предоставляет API для других компонентов | Не хранит историю логов (v1.2) |
| Использует глобальный реестр компонентов для диагностики | Не модифицирует другие компоненты |

## Триггеры активации

| Триггер | Пример | Приоритет | Режим |
|---------|--------|-----------|-------|
| GET-параметр | `?modia-debug` | 1 | Debug |
| GET-параметр | `?modia-log` | 1 | Console |
| GET-параметр | `?modia-diag` | 1 | Diagnostics |
| GET-параметр | `?modia-panel` | 1 | Panel |
| Data-атрибут | `<div data-modia-debug>` | 2 | Debug |
| Data-атрибут | `<div data-modia-log>` | 2 | Console |
| Data-атрибут | `<div data-modia-diag>` | 2 | Diagnostics |
| Data-атрибут | `<div data-modia-panel>` | 2 | Panel |

## Интерфейс (v1.2)

```javascript
// Автоматическая активация при сканировании
// Не требует явного [data-component="debug"]

// Публичный API (через Modia объект)
Modia.debug.isEnabled() → boolean
Modia.debug.getMode() → 'console' | 'debug' | 'diag' | 'panel' | null

// Внутренний API
DebugComponent.checkTriggers() → void
DebugComponent.activateMode(mode) → void
DebugComponent.getComponentsRegistry() → Array (для диагностики)
```

## Интерфейс (v1.3+ план)

```javascript
// UI панель
DebugComponent.showPanel() → void
DebugComponent.hidePanel() → void
DebugComponent.addLog(message, level) → void

// Диагностика
DebugComponent.analyzePage() → { components: [...], missing: [...] }
DebugComponent.reportIssues() → void

// Экспорт
DebugComponent.exportLogs() → JSON
```

## Режимы работы

| Режим | GET | Data | v1.2 | v1.3+ |
|-------|-----|------|------|-------|
| Console | `?modia-log` | `data-modia-log` | ✅ Console output | ✅ Console + History |
| Debug | `?modia-debug` | `data-modia-debug` | ✅ Console output | ✅ Console + Panel |
| Diagnostics | `?modia-diag` | `data-modia-diag` | ⏳ Заглушка | ✅ Анализ страницы |
| Panel | `?modia-panel` | `data-modia-panel` | ⏳ Заглушка | ✅ UI панель |

## Жизненный цикл

```
1. ComponentScanner.scan() вызван
2. DebugComponent НЕ ищется по [data-component="debug"]
3. DebugComponent.checkTriggers() вызывается автоматически
4. Если триггер найден → активировать режим
5. При destroy() → деактивировать режим (v1.3+)
```

## Глобальный реестр компонентов (v1.2)

```javascript
// ComponentScanner ведёт внутренний реестр
ComponentScanner.instances = [
  // массив всех созданных экземпляров
];

// Очистка при destroy()
ComponentScanner.unregisterInstance(component);

// Доступ через DebugComponent (не публичный API)
DebugComponent.getComponentsRegistry() → ComponentScanner.instances
```

**Важно:**
- Реестр используется **только для отладки и диагностики**
- Не документировать как публичный API
- Не поощрять использование в бизнес-логике

## Зависимости

| Модуль | Тип | Назначение |
|--------|-----|------------|
| Logger | Внутренняя | Вывод логов |
| jQuery | Внешняя | Проверка триггеров |
| ComponentScanner | Внутренняя | Авто-активация + реестр |

## Критерии проверки (v1.2)

- [ ] При `?modia-debug` → консоль пишет логи Modia
- [ ] При `data-modia-debug` на любом элементе → консоль пишет логи
- [ ] Без триггеров → консоль молчит
- [ ] `Modia.debug.isEnabled()` возвращает корректное значение
- [ ] `Modia.debug.getMode()` возвращает текущий режим
- [ ] Реестр компонентов заполняется при сканировании
- [ ] Реестр очищается при `destroy()`

## План развития (v1.3+)

| Функция | Описание | Статус |
|---------|----------|--------|
| UI панель | Красивый вывод логов в DOM | ⏳ v1.3 |
| Диагностика страницы | Анализ подключённых компонентов | ⏳ v1.3 |
| Отчёт о проблемах | Рекомендации по улучшению | ⏳ v1.4 |
| Экспорт логов | Скачивание JSON с логами | ⏳ v1.4 |
| Remote debugging | Отправка логов на сервер | ⏳ v1.5 |
| Блокировка через ENV | `window.MODIA_DEBUG_ENABLED` | ⏳ v1.3 |
| Термин для режима анализа | Будет определён в v1.3 | ⏳ v1.3 |
