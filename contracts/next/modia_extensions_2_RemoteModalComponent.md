
## 📘 Техническая спецификация: **RemoteModalComponent**

> **Фаза**: v1.1  
> **Цель**: обеспечить возможность частичного рендеринга модальных окон через Rails-контроллер (а не только через статические HTML-шаблоны), с последующей автоматической инициализацией Modia-компонентов внутри.

---

### 🔧 Требования

1. **Декларативная конфигурация** через `data-component="remote-modal"`.
2. Поддержка:
   - `data-component-url` — путь к контроллеру, возвращающему HTML-фрагмент,
   - `data-component-target` — селектор контейнера, куда вставлять HTML.
3. После вставки HTML → автоматически вызывать `Modia.scan(modalElement)`.
4. Поддержка **Turbolinks и UJS**: не конфликтовать с `data-remote="true"`, `rails-ujs`.
5. Безопасность: отмена предыдущего запроса при повторном открытии (через `AbortController`).
6. Совместимость с существующими модалками: если `data-component-url` не задан — ведёт себя как обычный Bootstrap-триггер.

---

### ⚙️ Интерфейс

```html
<!-- Пример: открыть модалку, отрендеренную контроллером -->
<button
  data-component="remote-modal"
  data-component-url="/modals/where/new?context=consistency"
  data-component-target="#modal-container">
  Добавить условие
</button>

<!-- Контейнер для вставки -->
<div id="modal-container"></div>
```

```js
// Внутри RemoteModalComponent
class RemoteModalComponent extends BaseComponent {
  static componentName = 'remote-modal';

  constructor(element) {
    super(element);
    this.$trigger = $(element);
    this.url = this.config.url;
    this.targetSelector = this.config.target;
    this.abortController = null;
    this.$trigger.on('click', this.handleClick.bind(this));
  }

  handleClick(e) {
    e.preventDefault();
    if (!this.url || !this.targetSelector) return;

    this.abortPrevious();
    this.abortController = new AbortController();

    fetch(this.url, {
      method: 'GET',
      headers: { 'X-Requested-With': 'XMLHttpRequest' },
      signal: this.abortController.signal
    })
    .then(response => response.text())
    .then(html => {
      $(this.targetSelector).html(html);
      Modia.scan($(this.targetSelector)[0]); // инициализация внутренних компонентов
      $(this.targetSelector + ' .modal').modal('show');
    })
    .catch(err => {
      if (err.name !== 'AbortError') {
        console.error('[RemoteModal] Fetch error:', err);
        // Можно показать toastr или fallback
      }
    });
  }

  abortPrevious() {
    if (this.abortController) {
      this.abortController.abort();
    }
  }

  destroy() {
    this.abortPrevious();
    this.$trigger.off('click');
  }
}
```

---

### 🧩 Пример использования в проекте

**Сейчас** (в `dqf_check_constructor.js.txt`):
```js
// Ручная очистка и перезаполнение селектов при открытии модалки
$('.dqf_check_form [data-toggle="modal"]').click(function(e){
  let modal = $( $(e.target).attr('data-target') );
  modal.find('select[data-renewal] option[value]').remove();
  modal.find('select[data-type]').each(function(e){
    $(this).append(dqf_check_form_get_options( $(this).data('type') ));
  });
});
```

**После внедрения**:
```html
<!-- Кнопка генерирует URL с контекстом -->
<button
  data-component="remote-modal"
  data-component-url="/dqf_checks/modals/correct?selected_fields=...&context=consistency"
  data-component-target="#modals-container">
  Добавить условие
</button>
```

Контроллер возвращает уже заполненный HTML:
```erb
<!-- app/views/dqf_checks/modals/_correct.html.erb -->
<div class="modal" id="modals-correct">
  <select name="field"><%= options_from_fields(@fields) %></select>
  ...
</div>
```

Компонент внутри модалки может быть, например, `DynamicSelectComponent` (из будущих расширений) — и он сам инициализируется.

---

### 🛡 Ограничения

- Не использовать для **частых** открытий (например, поиск в селекте) — только для **редких, контекстных** модалок.
- Не заменяет `data-remote="true"` — это **альтернатива** для случаев, когда нужен **полный HTML-контроль**.
- Возвращаемый HTML **должен содержать `<div class="modal">`**, иначе `Modia.scan()` не найдёт компоненты.

---

### ✅ Критерии проверки соответствия

- [ ] Компонент наследуется от `BaseComponent`.
- [ ] Конфигурация задаётся через `data-component-url` и `data-component-target`.
- [ ] При клике делает `fetch`, вставляет HTML, вызывает `Modia.scan()`.
- [ ] Поддерживает отмену запроса при повторном клике.
- [ ] Не ломает существующие модалки без `data-component-url`.
- [ ] Совместим с Turbolinks: корректно работает в `shown.bs.modal`.

---

### 📁 Расположение в проекте

```
modia/
└── components/
    └── remote_modal_component.js   ← export class RemoteModalComponent
```

Регистрация в `index.js`:
```js
import { RemoteModalComponent } from './components/remote_modal_component.js';
ComponentScanner.register(RemoteModalComponent);
```

---

### 🔄 Миграционная стратегия

1. Добавить `RemoteModalComponent` в ядро.
2. Для новых разделов использовать его вместо ручной очистки/заполнения модалок.
3. Постепенно рефакторить `dqf_check_constructor.js`, `regulated_queries.js`:
   - вынести логику заполнения селектов в контроллер,
   - заменить `click`-хендлеры на `data-component="remote-modal"`.

