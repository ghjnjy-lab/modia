# 🔄 Рабочий процесс проекта

Этот документ описывает рабочий процесс разработки компонентов фреймворка Modia, включая управление контрактами и цикл разработки.

## 📖 Оглавление
- [Старт задачи](#-старт-задачи)
- [Цикл разработки компонента](#-цикл-разработки-компонента)
- [Организация контрактов](#-организация-контрактов)
- [Именование файлов контрактов](#-именование-файлов-контрактов)
- [Жизненный цикл контракта](#-жизненный-цикл-контракта)
- [Формат контракта на компонент](#-формат-контракта-на-компонент)
- [Модульные контракты](#-модульные-контракты)
- [Workflow-контракты](#-workflow-контракты)
- [Команды для работы с файлами](#-команды-для-работы-с-файлами)

---

## 🚀 Старт задачи

### Обязательные действия

1. **Создать файл** `YYMMDD-subjectname-workflow.md` в `contracts/actual/`

2. **В начале файла — команды для диагностики состояния:**

```bash
# Дерево проекта с датами и размерами
find . -type f ! -path "./node_modules/*" ! -path "./.git/*" ! -path "./contracts/.git/*" ! -path "./contracts/tmp/*" ! -path "./contracts/v.*/*" -printf "%T@ %s %p\n" | sort -n

# Текущая дата
date

# Дерево измененных после даты
find . -type f -mtime -1 ! -path "./node_modules/*" ! -path "./.git/*" ! -path "./contracts/v.*/*" -ls

# Файлы, изменённые после старта задачи
# (заполняется по ходу работы)
```

3. **Выполнить команду, приложить вывод в начале работы**

4. **Запросить содержимое ключевых файлов для анализа** (не фантазировать)

### После завершения задачи

- [ ] Переместить контракт в `contracts/done/` с префиксом `YYMMDD-`
- [ ] Обновить документацию в `docs/` и корне репозитория
- [ ] Проверить: код + тесты + примеры + документация

---

## 🔄 Цикл разработки компонента

### Фаза 1: Подготовка окружения

- [ ] Создать структуру каталогов
- [ ] Настроить `.gitignore`
- [ ] Подготовить базовые файлы (`README.md`, `ARCHITECTURE.md`, и т.д.)
- [ ] Проверить состояние рабочей области (команда `find` выше)

### Фаза 1.5: Сбор примеров из продакшена

**Перед началом контракта:**

- [ ] Собрать 2-3 реальных примера использования из продакшена
- [ ] Выявить все крайние случаи (массивы полей, скрытые поля, контентедитабл)
- [ ] Определить обратную совместимость (старые атрибуты)
- [ ] Зафиксировать примеры в контракте

**Формат примеров:**

```html
<!-- Пример 1: [Краткое описание] -->
<form ...>
  <!-- HTML структура -->
</form>
```

**Добавить раздел "Обратная совместимость":**

| Старый атрибут | Новое поведение |
|----------------|-----------------|
| `data-input-field` | Алиас для `data-input-value-source` |
| `#error_span` | Отдельный шаблон (уровень 3) |

> ⚠️ **Важно:** Старые шаблоны не удаляются при очистке ошибок.

### Фаза 2: Контракт на компонент

- [ ] Описать требования и ограничения
- [ ] Зафиксировать публичный интерфейс
- [ ] Определить критерии проверки
- [ ] Согласовать зависимости

### Фаза 3: Реализация

- [ ] Написать код в `modia/`
- [ ] Написать тесты в `tests/`
- [ ] Создать примеры в `examples/`
- [ ] Переместить контракт в `contracts/done/`

### Фаза 4: Документация

- [ ] Обновить `docs/` для пользователей
- [ ] Обновить `README.md` с примерами
- [ ] Обновить `ROADMAP.md` с прогрессом

---

## Принцип «Один файл за диалог»
Мы работаем по одному файлу за сессию, чтобы:
- Не вылезать за контекстное окно
- Держать фокус на качестве
- Избегать поверхностных изменений

---

## 📁 Организация контрактов

```
contracts/
├── init/               ← Базовые контракты
├── actual/             ← Текущая работа (1–2 контракта)
├── next/               ← Запланированные задачи
└── done/               ← Завершённые контракты
```

**Назначение:**
- Эта папка содержит рабочие документы для проектирования компонентов
- Не коммитится в гит (см. `.gitignore`)

---

## 📝 Именование файлов контрактов

**Формат:** `YYMMDD-subjectname-workflow.md`

**Пример:** `260205-component-validation-workflow.md` (5 февраля 2026)

> ⚠️ **ВАЖНО:** `YY` = последние 2 цифры года (26 для 2026, не 25!)

**Разделитель:** Использовать дефис `-` во всех именах файлов (не подчёркивание)

---

## 🔄 Жизненный цикл контракта

| Стадия | Действие | Расположение |
|--------|----------|--------------|
| 1. Создание | Создать при старте задачи | `contracts/actual/` |
| 2. Работа | Разрабатывать по контракту | `contracts/actual/` |
| 3. Завершение | Переместить после выполнения | `contracts/done/` |

**Префикс для `contracts/done/`:** `YYMMDD-` (единый формат с дефисом)

**Пример:** `260216-validation-component-workflow.md`

---

## 📋 Формат контракта на компонент

```markdown
# Контракт: [Имя компонента]

## Интерфейс
// Публичный API
class Component {
  constructor(element) { ... }
  publicMethod() { ... }
}

## Ответственность
✅ Делает: ...
❌ Не делает: ...

## Крайние случаи
| Сценарий | Поведение |
|----------|-----------|
| ... | ... |

## Обратная совместимость
| Старый атрибут | Новое поведение |
|----------------|-----------------|
| ... | ... |
```

---

## 🔄 План постепенного перехода на новый компонент
**на примере валидации** - нужно адаптировать под общий случай

### Фаза 0: Подготовка (1 день)

```javascript
// application.js
// Новый компонент подключен, но НЕ активен по умолчанию
import { ValidationComponent } from './modia/components/validation';

- замечание, в application.js только импорт modia/index.js а в нем уже активация всех компонентов

// Регистрация компонента
window.Modia = window.Modia || {};
window.Modia.ValidationComponent = ValidationComponent;
```

### Фаза 1: Тестирование на одной форме (2-3 дня)

```html
<!-- Старый способ - ОСТАЕТСЯ -->
<button class="validate-on-click">Сохранить</button>

<!-- Новый способ - ТЕСТИРУЕМ -->
<form data-component="validation-new">
  <input required>
  <button type="submit">Сохранить</button>
</form>
```

- замечание, без new

**Что делаем:**
- Добавляем префикс `-new` к `data-component`
- Тестируем на одной форме
- Старый код продолжает работать

### Фаза 2: Массовый переход (1-2 недели)

```html
<!-- Убираем префикс -->
<form data-component="validation">
  <input required>
  <button type="submit">Сохранить</button>
</form>

<!-- Защита от двойной валидации -->
<script>
  // Если кнопка имеет старый класс - новый компонент НЕ активируется
  $('body').on('submit', 'form[data-component="validation"]', function(e) {
    if ($(this).find('[type="submit"].validate-on-click').length > 0) {
      console.warn('Старый валидатор обнаружен, новый отключен');
      return; // Пропускаем новую валидацию
    }
  });
</script>
```

**Что делаем:**
- Убираем `-new` префикс
- Добавляем защиту от двойной валидации
- Постепенно убираем `validate-on-click` с кнопок

### Фаза 3: Полный переход (1 неделя)

```javascript
// Удаляем старый обработчик
// $('body').on('click', '.validate-on-click', function() { ... });

// Оставляем только новый компонент
```

**Что делаем:**
- Удаляем старый код
- Убеждаемся, что все формы работают

---

## 📋 Контракт обратной совместимости
**на примере валидации** - нужно адаптировать под общий случай

| Старый атрибут/селектор | Новое поведение | Статус |
|------------------------|----------------|--------|
| `.validate-on-click` | Если есть - новый компонент НЕ активируется | ✅ Защита |
| `data-input-field` | Алиас для `data-input-value-source` | ✅ Поддержка |
| `#error_span` | Шаблон ошибки (без удаления) | ✅ Поддержка |
| `.validate-format` | Заменяется `data-format` | ⚠️ Фаза 2 |
| `.validate-on-ajax` | Заменяется `data-ajax-validate` | ⚠️ Фаза 2 |
| `multiple` select | Возвращаем массив значений | ✅ Поддержка |
| `contenteditable` | Используем `.text()` для значения | ✅ Поддержка |

---

## 📂 Модульные контракты

```
contracts/modules/
├── validation-core.md
├── field-error-renderer.md
├── field-validator.md
└── [module-name].md
```

**Назначение:** Контракты для отдельных модулей/сервисов (не компонентов)

---

## 🔄 Workflow-контракты

```
contracts/workflows/
├── module-creation.md
├── testing-strategy.md
├── integration-rails.md
├── documentation-update.md
└── [process-name].md
```

**Назначение:** Контракты для процессов и рабочих потоков

---

## 🛠 Команды для работы с файлами

### Переименование файлов

```bash
# Переименовать все .js → .js.txt (для копирования)
find modia -type f -name "*.js" -exec sh -c 'mv "$1" "${1%.js}.js.txt"' _ {} \;

# Переименовать все .js.txt → .js (восстановить)
find modia -type f -name "*.js.txt" -exec sh -c 'mv "$1" "${1%.js.txt}.js"' _ {} \;

# Проверить результат
find modia -type f -name "*.js" | head -20
```

### Диагностика состояния

```bash
# Дерево проекта с датами и размерами
find . -type f ! -path "./node_modules/*" ! -path "./.git/*" ! -path "./contracts/tmp/*" ! -path "./contracts/v.*/*" -printf "%T@ %s %p\n" | sort -n

# Текущая дата
date

# Последние изменённые файлы
find . -type f -mtime -1 ! -path "./node_modules/*" ! -path "./.git/*" -ls
```

---

## 📋 Принципы работы с контрактами

| Принцип | Описание |
|---------|----------|
| **Контракты — рабочие документы** | Не попадают в гит |
| **Документация — финальный результат** | Обязана быть в репозитории |
| **Каждое изменение начинается с контракта** | Заканчивается документацией |
| **Один активный контракт** | Максимум 1-2 в `contracts/actual/` |

---

## 🌐 Язык коммитов

| Тип | Язык | Пример |
|-----|------|--------|
| Git commit messages | **English** | `feat(v1.2): Logger Service + DebugComponent` |
| Документация (.md) | **Russian** (v1.2) | `docs/api/logger.md` — русский |
| Документация (.md) | **English** (v2.0 план) | Будет основная версия |
| Код (.js) | **English** | Имена переменных, функций, классов |
| Контракты (.md) | **Russian** | Внутренние документы для разработчика |

**Правило:** Все `git commit -m "..."` только на английском.

---

## 🌿 Git Workflow

### Ветки: как именовать

| Тип ветки | Формат | Пример | Когда использовать |
|-----------|--------|--------|------------------|
| Feature (разработка) | `feature/YYMMDD-short-name` | `feature/260217-logger-debug` | Для задач разработки (1-5 дней) |
| Release (релиз) | `v1.x` | `v1.2` | Для подготовки релиза версии |
| Hotfix (исправления) | `hotfix/YYMMDD-bug-name` | `hotfix/260217-fix-attributes` | Срочные исправления в продакшене |

**Рекомендация:**
- **Дата (YYMMDD)** — для краткосрочных задач (feature, hotfix)
- **Версия (v1.x)** — для долгосрочных релизных веток


### Язык коммитов

| Тип | Язык | Пример |
|-----|------|--------|
| Git commit messages | **English** | `feat(v1.2): Logger Service + DebugComponent` |
| Документация (.md) | **Russian** (v1.2) | `docs/api/logger.md` — русский |
| Код (.js) | **English** | Имена переменных, функций, классов |
| Контракты (.md) | **Russian** | Внутренние документы для разработчика |

**Правило:** Все `git commit -m "..."` только на английском.

### Формат сообщения коммита

```bash
<type>(v<version>): <short description in English>

<long description in English>

Testing:
- ✅ <what was tested>

BREAKING CHANGE: <if applicable>
```

**Типы коммитов:**
| Тип | Описание |
|-----|----------|
| `feat` | Новая функциональность |
| `fix` | Исправление ошибки |
| `docs` | Документация |
| `refactor` | Рефакторинг (без изменений поведения) |
| `test` | Тесты |
| `chore` | Вспомогательные изменения (контракты, конфиги) |

---

## 📁 7. Git команды для фиксации

```bash
# 1. Создать ветку
git checkout -b feature/260217-version-1.2

# 2. Добавить файлы (контракты НЕ добавляем!)
git add README.md
git add ROADMAP.md
git add ARCHITECTURE.md
git add CONTRIBUTING.md
git add standards-contract.md
git add project-workflow.md
git add modia/services/logger.js
git add modia/components/debug.js
git add modia/core.js
git add modia/index.js
git add docs/api/logger.md
git add docs/api/core.md
git add docs/api/debug.md
git add docs/api/index.md
git add examples/test-01-logger.html
git add examples/test-02-core.html
git add examples/test-03-debug.html
git add examples/test-04-index.html

# 3. Коммит на английском
git commit -m "docs: update documentation for v1.2.0 (reflect actual state)

- Updated all version references to 1.2.0
- Rewrote README.md for v1.2 public documentation
- Updated ROADMAP.md (v1.2 implemented, v1.3+ planned)
- Updated ARCHITECTURE.md (added Logger Service layer)
- Updated CONTRIBUTING.md (v1.2 core modules)
- Updated docs/api/*.md (version 1.2.0)
- Added rule: no links to contracts in public documentation
- Added rule: all git commit messages in English

Testing:
- ✅ logger.js — log/debug/diag/panel modes
- ✅ core.js — jQuery Data API, duplicate protection
- ✅ debug.js — isEnabled(), getMode(), getComponentsRegistry()
- ✅ index.js — public Modia.* API

BREAKING CHANGE: None (backward compatible v1.2)"

# 4. Контракты — в отдельный git
cd contracts/
git add actual/260217-*.md
git commit -m "v1.2: Logger + DebugComponent contracts"
git push

# 5. Переместить контракты в done/
cd ..
mv contracts/actual/260217-*.md contracts/done/
```



**Последнее обновление:** 2026-02-17


