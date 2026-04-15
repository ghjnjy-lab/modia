## 🔄 Рефакторинг тестовой инфраструктуры (v1.3)

### 🎯 Проблема
Текущая реализация тестовых файлов содержит избыточность и не соответствует производственному сценарию интеграции:

| Проблема | Описание | Влияние |
|----------|----------|---------|
| ❌ Множественные импорты в тестах | Каждый HTML-файл подключает jQuery, Bootstrap, CSS, modia/index.js отдельно | Не отражает реальное использование в production |
| ❌ Дублирование inline-стилей | `<style>` блоки в каждом тесте вместо использования `examples.css` | Сложно поддерживать, риск рассинхрона |
| ❌ Дублирование утилит | `log()`, `copyLogToClipboard()`, `sleep()` копируются в каждый файл | Увеличивает размер, сложно вносить изменения |
| ❌ Нет единой точки входа для тестов | Нет файла `examples/test-bundle.js` для общих зависимостей | Каждый тест — изолированный остров |

### ✅ Целевое состояние

#### 1. Единая точка входа для Modia в production
```javascript
// application.js (производственный сценарий)
import 'packs/libs/modia';  // ← Один импорт подключает всё
```

**Требования к `modia/index.js`:**
- [ ] Экспортирует все компоненты через `window.Modia`
- [ ] Авто-инициализация при `$(document).ready()`
- [ ] jQuery как peer-dependency (не включён в бандл)
- [ ] CSS подключается отдельно: `import 'modia/modia.css'` или через `<link>`

#### 2. Стандартизация тестовых файлов

**Минимальный шаблон HTML-теста:**
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Modia — Тест {Component}</title>
  
  <!-- ✅ jQuery CDN (ОБЯЗАТЕЛЬНО) -->
  <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>
  
  <!-- ✅ Bootstrap 4 CDN -->
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
  
  <!-- ✅ Единые стили для тестов -->
  <link rel="stylesheet" href="../../examples.css">
  
  <!-- ✅ Modia CSS -->
  <link rel="stylesheet" href="../../../modia/modia.css">
</head>
<body>
  <div class="container mt-5">
    <!-- Контент теста -->
  </div>
  
  <!-- ✅ Единая точка входа Modia -->
  <script type="module" src="../../../modia/index.js"></script>
  
  <!-- ✅ Общие утилиты для тестов -->
  <script type="module" src="../../test-utils.js"></script>
  
  <!-- ✅ Логика конкретного теста -->
  <script type="module">
    import { log, copyLogToClipboard, sleep, runAutoTest } from '../../test-utils.js';
    
    // Тестовый код...
  </script>
</body>
</html>
```

#### 3. Вынос общих утилит в `examples/test-utils.js`

**Содержимое `test-utils.js`:**
```javascript
/**
 * Modia Test Utilities
 * Общие утилиты для тестовых файлов
 * @file examples/test-utils.js
 */

/**
 * Логирование в HTML-консоль + browser console
 * @param {string} message
 * @param {'info'|'success'|'error'|'warn'} type
 */
export function log(message, type = 'info') {
  const $log = $('#console-log');
  const timestamp = new Date().toLocaleTimeString('ru-RU');
  const color = {
    error: 'text-danger',
    success: 'text-success',
    warn: 'text-warning',
    info: 'text-muted'
  }[type] || 'text-muted';
  
  $log.append(`<div class="${color}"><small>[${timestamp}] ${message}</small></div>`);
  $log.scrollTop($log[0].scrollHeight);
  console.log(`[Modia Test] ${message}`);
}

/**
 * Копирование лога в буфер обмена
 * @returns {Promise<boolean>}
 */
export async function copyLogToClipboard() {
  const $log = $('#console-log');
  const lines = [];
  $log.find('div').each(function() {
    lines.push($(this).text().trim());
  });
  const text = lines.join('\n');
  
  if (!text) {
    log('❌ Нечего копировать — лог пуст', 'error');
    return false;
  }
  
  try {
    if (navigator.clipboard && window.isSecureContext) {
      await navigator.clipboard.writeText(text);
    } else {
      // Fallback
      const $textarea = $('<textarea>').val(text).css({
        position: 'absolute', left: '-9999px', top: '-9999px'
      }).appendTo('body');
      $textarea[0].select();
      document.execCommand('copy');
      $textarea.remove();
    }
    log('✅ Лог скопирован в буфер обмена', 'success');
    return true;
  } catch (err) {
    log(`❌ Ошибка копирования: ${err.message}`, 'error');
    return false;
  }
}

/**
 * Задержка выполнения (Promise-based sleep)
 * @param {number} ms
 * @returns {Promise<void>}
 */
export function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

/**
 * Установка статуса формы
 * @param {string} formId
 * @param {'success'|'error'|'pending'} status
 * @param {string} message
 */
export function setFormStatus(formId, status, message) {
  const $status = $(`#${formId}-status`);
  $status.removeClass('success error pending').addClass(status);
  $status.text(`Статус: ${message}`);
}

/**
 * Запуск авто-теста всех секций
 * @param {Array} sections - [{ id, name, delay, steps }]
 */
export async function runAutoTestAll(sections) {
  for (const section of sections) {
    log(`🔄 Запуск: ${section.name}`, 'info');
    // Выполнение шагов секции...
    await sleep(section.delay || 500);
  }
  log('✅ Все секции пройдены', 'success');
}

/**
 * Инициализация консоли лога
 * @param {string} containerId
 */
export function initConsoleLog(containerId = 'console-log') {
  const $container = $(`#${containerId}`);
  if ($container.length && !$container.find('.log-entry').length) {
    $container.html('<div class="text-muted"><small>[00:00:00] Консоль логгера готова...</small></div>');
  }
  
  // Привязка кнопки копирования
  $('#btn-copy-log').off('click').on('click', (e) => {
    e.preventDefault();
    copyLogToClipboard();
  });
  
  // Привязка кнопки очистки
  $('#btn-clear-log').off('click').on('click', () => {
    $(`#${containerId}`).html('<div class="text-muted"><small>[00:00:00] Лог очищен</small></div>');
    log('Лог очищен пользователем', 'info');
  });
}

// ✅ Авто-инициализация при загрузке DOM
$(document).ready(() => {
  initConsoleLog();
});
```

#### 4. Обновление `examples.css`

**Добавить стили, которые сейчас дублируются в `<style>` блоках:**
```css
/* ========================================
Modia — Стили для тестов (дополнения v1.3)
======================================== */

/* Контейнер лога с кнопкой копирования */
.console-log-container {
  position: relative;
}
.btn-copy-log {
  position: absolute;
  top: 5px;
  right: 5px;
  padding: 2px 8px;
  font-size: 11px;
  z-index: 10;
}

/* Статус формы */
.form-status {
  margin-top: 15px;
  padding: 10px;
  border-radius: 3px;
  font-weight: 500;
}
.form-status.success {
  background: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
}
.form-status.error {
  background: #f8d7da;
  color: #721c24;
  border: 1px solid #f5c6cb;
}
.form-status.pending {
  background: #fff3cd;
  color: #856404;
  border: 1px solid #ffeeba;
}

/* Инструкции */
.instruction-box {
  background: #e7f3ff;
  border-left: 4px solid #007bff;
  padding: 10px;
  margin: 10px 0;
  font-size: 13px;
}

/* Авто-тест */
.auto-test-running {
  animation: pulse 1s infinite;
}
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

/* Live-индикатор */
.live-indicator {
  display: inline-block;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #ccc;
  margin-right: 5px;
}
.live-indicator.active {
  background: #28a745;
  animation: pulse 1s infinite;
}
```

### 📋 Чек-лист миграции

| Задача | Статус | Примечание |
|--------|--------|------------|
| Создать `examples/test-utils.js` | ⏳ | Экспорт: `log`, `copyLogToClipboard`, `sleep`, `setFormStatus`, `runAutoTestAll` |
| Обновить `examples.css` | ⏳ | Добавить стили для `.console-log-container`, `.form-status`, `.instruction-box` |
| Переписать `test-01-basic-submit.html` по новому шаблону | ⏳ | Убрать inline `<style>`, импортировать `test-utils.js` |
| Обновить остальные тесты | ⏳ | Постепенная миграция, один файл за итерацию |
| Документировать шаблон в `CONTRIBUTING.md` | ⏳ | Раздел «Создание нового теста» |
| Проверить production-интеграцию | ⏳ | `import 'packs/libs/modia'` в Rails-приложении |

### ⚠️ Ограничения и решения

| Ограничение | Решение |
|-------------|---------|
| `test-utils.js` использует jQuery | jQuery уже подключён в каждом тесте (CDN) — это допустимая зависимость |
| CSS-пути могут отличаться | Использовать относительные пути от уровня теста: `../../examples.css` |
| Некоторые тесты требуют уникальных стилей | Разрешить минимальные `<style>` блоки только для уникальных случаев, с комментарием `/* UNIQUE: причина */` |

### 🎯 Критерии завершения

- [ ] Все тестовые файлы используют `examples/test-utils.js`
- [ ] Inline `<style>` блоки удалены (кроме обоснованных исключений)
- [ ] `examples.css` содержит все общие стили
- [ ] Production-интеграция работает через один импорт: `import 'packs/libs/modia'`
- [ ] Документация обновлена: `CONTRIBUTING.md`, `docs/testing.md`

---

**Дата создания памятки:** 2026-02-25  
**Приоритет:** Высокий (технический долг, влияет на поддерживаемость)  
**Ответственный:** Разработчик + ИИ (парная работа)


---

## 📋 Краткое резюме для обсуждения

| Проблема | Решение | Выгода |
|----------|---------|--------|
| Множественные импорты в тестах | Единая точка входа `modia/index.js` + `test-utils.js` | Тесты ближе к production, меньше копипасты |
| Inline-стили в HTML | Вынос в `examples.css` | Легче поддерживать, один источник истины |
| Дублирование утилит | `examples/test-utils.js` с экспортом функций | Изменение в одном месте → обновление во всех тестах |
| Нет стандарта шаблона теста | Документированный минимальный шаблон | Новые тесты создаются быстро и единообразно |

**Готов внести эти изменения?**  
Если да — начну с создания `examples/test-utils.js` и обновления `examples.css`, затем переделаю `test-01-basic-submit.html` как референс.

