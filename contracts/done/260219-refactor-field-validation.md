
## 📊 1. Карта файлов и зависимостей

```
┌─────────────────────────────────────────────────────────────────┐
│  ЦЕПОЧКА ЗАВИСИМОСТЕЙ (порядок обработки)                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1️⃣  debounce.js          ← НИ ОТ ЧЕГО НЕ ЗАВИСИТ               │
│      (сервис, без зависимостей)                                 │
│                                                                 │
│  2️⃣  field-error-renderer.js  ← зависит от logger               │
│      (сервис, рендерит ошибки)                                  │
│                                                                 │
│  3️⃣  field-validator.js     ← зависит от logger + renderer      │
│      (сервис, логика валидации)                                 │
│                                                                 │
│  4️⃣  validation-rules.js    ← зависит от validator              │
│      (конфигурация, правила)                                    │
│                                                                 │
│  5️⃣  validation.js          ← зависит от всех выше              │
│      (компонент, финальная сборка)                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📝 4. Шаблоны для заготовок

### Шаблон теста (service)
```html
<!-- examples/service/{name}/test-01-basic.html -->
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Modia — Тест {Service}</title>
  <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
  <link rel="stylesheet" href="../../../examples/examples.css">
</head>
<body>
  <div class="container mt-5">
    <h1>🧪 Тест {Service}</h1>
    <div class="test-section">
      <h3>📍 Секция 1: Базовый тест</h3>
      <div class="expected-result">
        <h4>✅ Ожидаемый результат:</h4>
        <ul><li>Описание</li></ul>
      </div>
      <div class="test-buttons">
        <button id="btn-test" class="btn btn-primary">Тест</button>
      </div>
      <div id="test-result" class="test-result pending">Ожидание...</div>
    </div>
  </div>
  <script type="module">
    import { service } from '../../../modia/services/{name}.js';
    // Тесты...
  </script>
</body>
</html>
```

### Шаблон теста (component)
```html
<!-- examples/component/{name}/test-01-required.html -->
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Modia — Тест {Component}</title>
  <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
  <link rel="stylesheet" href="../../../examples/examples.css">
</head>
<body>
  <div class="container mt-5">
    <h1>🧪 Тест {Component}</h1>
    <div class="test-section">
      <h3>📍 Секция 1: Базовый тест</h3>
      <form data-component="{name}">
        <input required>
        <button type="submit">Отправить</button>
      </form>
    </div>
  </div>
  <script type="module" src="../../../modia/index.js"></script>
</body>
</html>
```

---

## 🎯 5. Порядок работы (параллелизация)

```
┌─────────────────────────────────────────────────────────────────┐
│  ПОТОК 1: ИИ (автоматизация)          │  ПОТОК 2: Вы (примеры) │
├─────────────────────────────────────────────────────────────────┤
│  1. debounce.js (2 часа)              │  1. Сбор примеров      │
│     - контракт                        │     валидации из       │
│     - код                             │     продакшена         │
│     - тест                            │                        │
│     - документация                    │  2. Подготовка HTML    │
│                                      │     шаблонов           │
│  2. field-error-renderer.js (2 часа)  │                        │
│     - контракт                        │  3. Тестирование       │
│     - код                             │     в браузере         │
│     - тест                            │                        │
│     - документация                    │                        │
│                                      │                        │
│  3. field-validator.js (3 часа)       │                        │
│     - контракт                        │                        │
│     - код                             │                        │
│     - тест                            │                        │
│     - документация                    │                        │
│                                      │                        │
│  4. validation-rules.js (1 час)       │                        │
│     - контракт                        │                        │
│     - код                             │                        │
│     - тест                            │                        │
│     - документация                    │                        │
│                                      │                        │
│  5. validation.js (3 часа)            │                        │
│     - контракт                        │                        │
│     - код                             │                        │
│     - тест                            │                        │
│     - документация                    │                        │
└─────────────────────────────────────────────────────────────────┘
```

**Оценка времени:** ~11 часов работы ИИ + параллельно ваша работа с примерами

---

## ✅ 6. Команды для выполнения СЕЙЧАС

```bash
# ============================================================================
# 1. Создать структуру каталогов
# ============================================================================
mkdir -p examples/service/debounce
mkdir -p examples/service/field-validator
mkdir -p examples/service/field-error-renderer
mkdir -p examples/component/validation
mkdir -p examples/component/debug
mkdir -p examples/configurations/validation-rules
mkdir -p examples/integration

mkdir -p docs/service
mkdir -p docs/component
mkdir -p docs/configurations

mkdir -p api/service
mkdir -p api/component
mkdir -p api/configurations

# ============================================================================
# 2. Переместить существующие тесты
# ============================================================================
mv examples/test-02-core.html examples/service/core/test-01-basic.html
mv examples/test-03-debug.html examples/component/debug/test-01-panel.html
mv examples/test-04-index.html examples/integration/test-01-init.html
mv examples/validation-demo.html examples/component/validation/test-01-required.html
mv examples/validation-integration.html examples/component/validation/test-02-live.html

# ============================================================================
# 3. Исправить пути в перемещённых файлах (examples.css, modia/index.js)
# ============================================================================
# service/core/ - 2 уровня вверх
sed -i 's|href="../../examples.css"|href="../../../examples.css"|g' examples/service/core/test-01-basic.html
sed -i 's|src="../../modia/index.js"|src="../../../modia/index.js"|g' examples/service/core/test-01-basic.html

# component/debug/ - 2 уровня вверх
sed -i 's|href="../../examples.css"|href="../../../examples.css"|g' examples/component/debug/test-01-panel.html
sed -i 's|src="../../modia/index.js"|src="../../../modia/index.js"|g' examples/component/debug/test-01-panel.html

# component/validation/ - 2 уровня вверх
sed -i 's|href="../../examples.css"|href="../../../examples.css"|g' examples/component/validation/test-01-required.html
sed -i 's|href="../../examples.css"|href="../../../examples.css"|g' examples/component/validation/test-02-live.html
sed -i 's|src="../../modia/index.js"|src="../../../modia/index.js"|g' examples/component/validation/test-01-required.html
sed -i 's|src="../../modia/index.js"|src="../../../modia/index.js"|g' examples/component/validation/test-02-live.html

# integration/ - 1 уровень вверх
sed -i 's|href="../../examples.css"|href="../../examples.css"|g' examples/integration/test-01-init.html
sed -i 's|src="../../modia/index.js"|src="../../modia/index.js"|g' examples/integration/test-01-init.html

# ============================================================================
# 4. Создать заготовки для debounce
# ============================================================================
cat > examples/service/debounce/test-01-timing.html << 'EOF'
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Modia — Тест Debounce Service</title>
  <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
  <link rel="stylesheet" href="../../../examples/examples.css">
</head>
<body>
  <div class="container mt-5">
    <h1>🧪 Тест Debounce Service</h1>
    <div class="test-section">
      <h3>📍 Секция 1: Базовый тест</h3>
      <div class="expected-result">
        <h4>✅ Ожидаемый результат:</h4>
        <ul>
          <li>Функция вызывается только после паузы</li>
          <li>Повторные вызовы сбрасывают таймер</li>
        </ul>
      </div>
      <div class="test-buttons">
        <button id="btn-test" class="btn btn-primary">Тест debounce</button>
      </div>
      <div id="test-result" class="test-result pending">Ожидание...</div>
    </div>
  </div>
  <script type="module">
    import { debounce } from '../../../modia/services/debounce.js';
    
    $('#btn-test').on('click', function() {
      console.log('--- Тест debounce ---');
      const debouncedFn = debounce(() => {
        console.log('Функция выполнена!');
        $('#test-result').removeClass('pending').addClass('pass').text('✅ Debounce работает');
      }, 500);
      
      // Быстрые вызовы
      debouncedFn();
      debouncedFn();
      debouncedFn();
      console.log('Вызвано 3 раза быстро — должен сработать 1 раз через 500мс');
    });
  </script>
</body>
</html>
EOF

# ============================================================================
# 5. Проверить структуру
# ============================================================================
find examples -type f -name "*.html" | sort
```

---

## 📌 7. Файлы которые НЕ трогаем сейчас

| Файл | Причина |
|------|---------|
| `modia/components/validation.bk.js` | Бэкап, не нужен |
| `contracts/next/*.md` | Будущие версии (v1.3+) |
| `tests/unit/*.test.js` | Автоматические тесты — после релиза |
| `tests/integration/*.test.js` | Автоматические тесты — после релиза |

---

## 🚀 8. Следующий шаг (новый чат)

В новом чате начнём с:

```
1. ✅ Структура создана
2. ✅ Файлы перемещены
3. 🔄 Контракт на debounce.js
4. 🔄 Код debounce.js
5. 🔄 Тест debounce.js
6. 🔄 Документация debounce.js
```

**Готовы к переходу в новый чат?**

2026-02-19 14:00 (МСК) | Контекст: ~10% | Задача: ~5% | Стадия: планирование