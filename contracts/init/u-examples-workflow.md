# 📁 Стандарт структуры примеров и тестов

Этот документ описывает организацию файлов примеров и тестов фреймворка Modia.

## 📊 Иерархия каталогов

```
examples/
├── examples.css                    ← Общие стили для всех тестов
├── README.md                       ← Навигация по примерам
│
├── component/                      ← Уровень 1: Компоненты
│   ├── validation/                 ← Уровень 2: Имя объекта
│   │   ├── test-01-required.html   ← Уровень 3: Сценарий теста
│   │   ├── test-02-live.html
│   │   └── test-03-ajax.html
│   └── debug/
│       └── test-01-panel.html
│
├── service/                        ← Уровень 1: Сервисы
│   ├── logger/
│   │   ├── test-01-basic.html
│   │   └── test-02-modes.html
│   └── debounce/
│       └── test-01-timing.html
│
├── configurations/                 ← Уровень 1: Конфигурации
│   └── validation-rules/
│       └── test-01-patterns.html
│
└── integration/                    ← Уровень 1: Интеграционные тесты
    ├── test-01-full-flow.html
    └── test-02-turbolinks.html
```

## 📋 Правила именования

| Уровень | Формат | Пример |
|---------|--------|--------|
| Уровень 1 | Тип объекта | `component/`, `service/`, `configurations/` |
| Уровень 2 | Имя объекта | `validation/`, `logger/`, `debounce/` |
| Уровень 3 | Сценарий | `test-01-{scenario}.html` |

### Формат имени файла
```
test-{NN}-{scenario}.html
```

| Часть | Описание |
|-------|----------|
| `test` | Префикс для всех тестов |
| `{NN}` | Порядковый номер (01, 02, 03...) |
| `{scenario}` | Краткое описание сценария (kebab-case) |

**Примеры:**
- ✅ `test-01-required.html`
- ✅ `test-02-live-validation.html`
- ✅ `test-03-ajax-check.html`
- ❌ `validation-test.html`
- ❌ `test1.html`
- ❌ `test_01_required.html`

## 🎨 Единый стиль оформления

| Элемент | Стандарт |
|---------|----------|
| CSS-фреймворк | Bootstrap 4 (CDN) |
| Кастомные стили | Только `examples.css` (без inline) |
| Шрифт | Sans-serif (без засечек) |
| Отступы | `margin: 10px` между элементами |
| Кнопки | `.btn .btn-primary` с отступом 5px |

## 📋 Структура тестовой страницы

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Modia — Тест {Component}</title>
    <!-- Bootstrap 4 CDN -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css">
    <!-- jQuery -->
    <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>
    <!-- Примеры CSS (относительный путь!) -->
    <link rel="stylesheet" href="../../examples.css">
</head>
<body>
    <div class="container mt-5">
        <h1>🧪 Тест {Component}</h1>
        
        <!-- Ожидаемые результаты -->
        <div class="expected-result">
            <h4>✅ Ожидаемый результат:</h4>
            <ul>
                <li>Описание 1</li>
                <li>Описание 2</li>
            </ul>
        </div>
        
        <!-- Тестовые секции -->
        <div class="test-section">
            <h3>📍 Секция 1</h3>
            <!-- Контент -->
        </div>
        
        <!-- Кнопки управления -->
        <div class="test-buttons">
            <button class="btn btn-primary">Действие 1</button>
            <button class="btn btn-secondary">Действие 2</button>
        </div>
        
        <!-- Результаты -->
        <div class="test-result pass">✅ Успех</div>
    </div>
    
    <!-- Подключение модуля (относительный путь!) -->
    <script type="module" src="../../modia/index.js"></script>
</body>
</html>
```

## 🔗 Относительные пути

| Расположение теста | Путь к examples.css | Путь к modia/index.js |
|-------------------|---------------------|----------------------|
| `examples/component/validation/test-01.html` | `../../examples.css` | `../../modia/index.js` |
| `examples/service/logger/test-01.html` | `../../examples.css` | `../../modia/index.js` |
| `examples/integration/test-01.html` | `../examples.css` | `../modia/index.js` |

## ✅ Чек-лист для каждого теста

| Проверка | Статус |
|----------|--------|
| Bootstrap 4 CDN подключён | [ ] |
| examples.css подключён (верный путь) | [ ] |
| Ожидаемые результаты описаны | [ ] |
| Кнопки с отступами | [ ] |
| Вывод в консоль по умолчанию | [ ] |
| Ссылки на режимы тестирования | [ ] |
| Относительные пути корректны | [ ] |
| Имя файла в формате `test-NN-scenario.html` | [ ] |

## 📝 ПАМЯТКА: Обновить project-workflow.md

## Новая структура примеров
```
examples/
├── component/{name}/test-NN-*.html
├── service/{name}/test-NN-*.html
├── configurations/{name}/test-NN-*.html
└── integration/test-NN-*.html
```

## 📊 Миграция существующих файлов

| Старый путь | Новый путь |
|-------------|------------|
| `examples/test-01-logger.html` | `examples/service/logger/test-01-basic.html` |
| `examples/test-02-core.html` | `examples/service/core/test-01-basic.html` |
| `examples/test-03-debug.html` | `examples/component/debug/test-01-panel.html` |
| `examples/test-04-index.html` | `examples/integration/test-01-init.html` |
| `examples/validation-integration.html` | `examples/component/validation/test-02-live.html` |
| `examples/validation-demo.html` | `examples/component/validation/test-01-required.html` |

## 🚀 Команды для миграции

```bash
# 1. Создать структуру
mkdir -p examples/component/validation
mkdir -p examples/component/debug
mkdir -p examples/service/logger
mkdir -p examples/service/debounce
mkdir -p examples/configurations/validation-rules
mkdir -p examples/integration

# 2. Переместить файлы (пример)
mv examples/test-01-logger.html examples/service/logger/test-01-basic.html
mv examples/test-02-core.html examples/service/core/test-01-basic.html
mv examples/test-03-debug.html examples/component/debug/test-01-panel.html
mv examples/test-04-index.html examples/integration/test-01-init.html

# 3. Проверить пути в HTML (examples.css, modia/index.js)
# 4. Создать examples/README.md с навигацией
```

## ⚠️ Правила

| Правило | Описание |
|---------|----------|
| Никаких лишних CSS | Только `examples.css` + Bootstrap |
| Относительные пути | Проверять для каждого уровня вложенности |
| Один сценарий = один файл | Не смешивать тесты в одном файле |
| Нумерация сквозная | `test-01`, `test-02`, `test-03`... |
| Чек-лист в каждом тесте | Блок «Ожидаемый результат» обязателен |


## Обязательные CDN ресурсы

| Ресурс | Версия | Назначение |
|--------|--------|------------|
| jQuery | 3.5.1 | DOM манипуляции, data-атрибуты |
| Bootstrap 4 | 4.6.2 | Стили компонентов |

## ⚠️ Правило: jQuery CDN (ОБЯЗАТЕЛЬНО) Формат подключения

Все тестовые файлы должны подключать jQuery перед скриптами Modia:

```html
<!-- ✅ jQuery CDN (ОБЯЗАТЕЛЬНО) -->
<script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>

<!-- Bootstrap 4 CDN -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">

<!-- Примеры CSS -->
<link rel="stylesheet" href="../../examples.css">
```

**Порядок подключения:**
1. jQuery CDN
2. Bootstrap CDN
3. examples.css
4. modia/index.js (или сервисы)

## ⚠️ Правило: Data-атрибуты для тестов

| Ситуация | Решение |
|----------|---------|
| Тест требует активации логгера | Добавлять `data-modia-*` или **динамически** в JS |
| Не ломать режимы «Без параметра» | Не добавлять атрибуты в HTML статически - **при тестировании уровней logger** |
| После теста | Удалять атрибут через `.removeAttr()` |

**Пример:**
```javascript
// ✅ Правильно — динамически
$('#test-section').attr('data-modia-log', 'true');
// ... тест ...
$('#test-section').removeAttr('data-modia-log');

// ❌ Неправильно — статически
<div class="test-section" data-modia-log>  ← ломает режимы
```

## 📋 Стандарт логирования в примерах

### HTML-лог на странице

| Требование | Описание |
|------------|----------|
| Блок `.console-log` | Полезен в каждом тесте |
| Дублирование в консоль | `console.log()` + HTML-лог |
| Формат сообщения | `[HH:MM:SS] Текст сообщения` |
| Цветовая индикация | `text-success`, `text-danger`, `text-muted` |
| Автопрокрутка | Лог прокручивается к последнему сообщению |
| **Кнопка копирования** | **Обязательна в каждом тесте** |

### Пример реализации

```html
<div class="console-log-container">
  <button class="btn btn-sm btn-outline-secondary btn-copy-log" id="btn-copy-log">
    📋 Копировать
  </button>
  <div class="event-log" id="console-log" style="max-height: 300px; overflow-y: auto;">
    <div class="text-muted"><small>[00:00:00] Консоль логгера готова...</small></div>
  </div>
</div>
```

```css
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
```

```javascript
function log(message, type = 'info') {
  const $log = $('#console-log');
  const timestamp = new Date().toLocaleTimeString('ru-RU');
  const color = type === 'error' ? 'text-danger' 
               : type === 'success' ? 'text-success' 
               : 'text-muted';
  $log.append(`<div class="${color}"><small>[${timestamp}] ${message}</small></div>`);
  $log.scrollTop($log[0].scrollHeight);
  console.log(`[Debounce Test] ${message}`);
}


## Правило: Инструкции для каждого теста

Каждый тестовый файл должен содержать:

### 1. Инструкция в каждой секции
```html
<div class="instruction-box">
    <strong>📋 Ручной тест:</strong><br>
    1. Нажмите <code>кнопка 1</code> → описание<br>
    2. Нажмите <code>кнопка 2</code> → описание<br>
    3. Нажмите <code>кнопка 3</code> → описание
</div>
```

### 2. Кнопка авто-теста для каждой секции
```html
<button class="btn btn-success" id="btn_auto_test_section_X">▶️ Авто-тест секции X</button>
```

### 3. Глобальная кнопка авто-теста
```html
<button class="btn btn-success btn-lg" id="btn_auto_test_all">▶️ Запустить авто-тест всех секций</button>
```

### 4. Функция авто-теста
```javascript
async function runAutoTestAll() {
    const sections = [
        { id: 'section_1', name: 'Секция 1', delay: 800 },
        // ...
    ];
    
    for (const section of sections) {
        // Подсветка секции
        // Клик по кнопкам по порядку
        await sleep(500);
    }
}
```

### 5. Атрибуты для кнопок
```html
<button class="btn-auto-test" data-step="1" data-action="render">
```

## CSS стили для инструкций
```css
.instruction-box {
    background: #e7f3ff;
    border-left: 4px solid #007bff;
    padding: 10px;
    margin: 10px 0;
    font-size: 13px;
}

.auto-test-running {
    animation: pulse 1s infinite;
}
```

## Преимущества
- ✅ Пользователь знает, что нажимать
- ✅ Авто-тест демонстрирует правильное поведение
- ✅ Легко воспроизвести баги
- ✅ Документация в коде


## Правило: Позитивные и негативные сценарии

Каждый тестовый файл должен проверять:

### 1. Позитивные сценарии (как должно работать)
- Штатное использование
- Корректные входные данные
- Ожидаемый результат

### 2. Негативные сценарии (корректная обработка ошибок)
- Некорректные входные данные
- Граничные значения
- Отсутствие обязательных параметров
- Специальные символы и HTML-теги

### 3. Устойчивость к ошибкам
- Скрипт НЕ должен падать с `Uncaught Error`
- Должен возвращать безопасное значение (fallback)
- Должен логировать предупреждение (если применимо)

### Пример структуры
```javascript
// ✅ Позитивный тест
test('корректная подстановка параметров', () => {
  const result = formatMessage('Hi __NAME__', { name: 'Alex' });
  assert(result === 'Hi Alex');
});

// ✅ Негативный тест
test('undefined params не ломает функцию', () => {
  const result = formatMessage('Test', undefined);
  assert(result === 'Test'); // fallback без ошибок
});


## 📋 Стандарт логирования в примерах

### HTML-лог на странице

| Требование | Описание |
|------------|----------|
| Блок `.console-log` | Полезен в каждом тесте |
| Дублирование в консоль | `console.log()` + HTML-лог |
| Формат сообщения | `[HH:MM:SS] Текст сообщения` |
| Цветовая индикация | `text-success`, `text-danger`, `text-muted` |
| Автопрокрутка | Лог прокручивается к последнему сообщению |
| **Кнопка копирования** | **Обязательна в каждом тесте** |

### ✅ Кнопка «Копировать лог»

Каждый тестовый файл должен содержать кнопку для копирования лога в буфер обмена.

**Требования:**
1. Расположение: правый верхний угол блока лога
2. Текст: `📋 Копировать`
3. Функционал:
   - Копирует весь текст лога в буфер обмена
   - Использует Clipboard API с fallback на `execCommand`
   - Визуальная обратная связь: `✅ Скопировано!` на 2 секунды
4. ID кнопки: `#btn-copy-log`

**Пример реализации:**

```html
<div class="console-log-container">
  <button class="btn btn-sm btn-outline-secondary btn-copy-log" id="btn-copy-log">
    📋 Копировать
  </button>
  <div class="event-log" id="console-log" style="max-height: 300px; overflow-y: auto;">
    <div class="text-muted"><small>[00:00:00] Консоль логгера готова...</small></div>
  </div>
</div>
```

```javascript
function copyLogToClipboard() {
  const $log = $('#console-log');
  const text = $log.text().trim();
  
  if (!text) {
    log('❌ Нечего копировать — лог пуст', 'error');
    return false;
  }
  
  if (navigator.clipboard && window.isSecureContext) {
    navigator.clipboard.writeText(text).then(() => {
      log('✅ Лог скопирован в буфер обмена', 'success');
      const $btn = $('#btn-copy-log');
      const originalText = $btn.text();
      $btn.text('✅ Скопировано!').prop('disabled', true);
      setTimeout(() => {
        $btn.text(originalText).prop('disabled', false);
      }, 2000);
    });
  } else {
    // Fallback для старых браузеров
    const $textarea = $('<textarea>').val(text).css({
      position: 'absolute', left: '-9999px', top: '-9999px'
    }).appendTo('body');
    $textarea[0].select();
    try {
      document.execCommand('copy');
      log('✅ Лог скопирован в буфер обмена (fallback)', 'success');
    } catch (err) {
      log(`❌ Ошибка копирования (fallback): ${err.message}`, 'error');
    }
    $textarea.remove();
  }
  
  return true;
}

$('#btn-copy-log').on('click', function(e) {
  e.preventDefault();
  copyLogToClipboard();
});
```

**CSS стили:**

```css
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
```