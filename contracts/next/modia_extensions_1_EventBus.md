## 📘 Техническая спецификация: **EventBus**

> **Фаза**: v1.1  
> **Цель**: заменить `Container.setState(string)` на типизированную, параметризованную систему событий, чтобы компоненты могли обмениваться данными без жёсткой привязки к глобальному состоянию.

---

### 🔧 Требования

1. **Глобальный singleton**, доступный как `Modia.EventBus`.
2. Поддержка **трёх методов**:
   - `on(event: string, handler: Function)`
   - `off(event: string, handler: Function)`
   - `emit(event: string, payload?: any)`
3. **Типизированные события**: формат `namespace:action`, например:
   - `tree:selected`
   - `card:added`
   - `modal:opened`
4. **Безопасность**: `off()` не должен требовать ссылки на исходную функцию — можно отписываться по имени события и контексту.
5. **Совместимость**: не ломать существующий `Container`; EventBus — опциональный слой.
6. **Интеграция с Turbolinks**: автоматическая отписка всех обработчиков при `turbolinks:before-cache`.

---

### ⚙️ Интерфейс

```js
// Глобальный доступ
window.Modia.EventBus = {
  /**
   * Подписаться на событие
   * @param {string} event — имя события, например 'tree:selected'
   * @param {Function} handler — (payload) => void
   * @param {Object} [context] — необязательный контекст для отписки
   */
  on(event, handler, context = null),

  /**
   * Отписаться от события
   * @param {string} event
   * @param {Function|Object} target — либо функция, либо контекст
   */
  off(event, target),

  /**
   * Вызвать событие
   * @param {string} event
   * @param {any} [payload]
   */
  emit(event, payload)
};
```

---

### 🧩 Пример использования

#### В адаптере дерева (`jstree` → Modia):

```js
// main.js → заменить костыль
$('#jstree_change_ids_trigger').click();

// На:
Modia.EventBus.emit('tree:selected', {
  nodeIds: selectedIds,
  attributes: selectedAttributes,
  dataMartGuids: selectedDataMartGuids
});
```

#### В компоненте карточек:

```js
class DqfCheckComponent extends BaseComponent {
  onStateChange() {
    Modia.EventBus.on('tree:selected', this.onTreeSelected.bind(this), this);
  }

  onTreeSelected(payload) {
    if (!payload.nodeIds.length) return;
    this.domain.updateAvailableFields(payload.attributes);
    this.render(); // обновить только нужные селекты
  }

  // При уничтожении компонента (например, закрытие модалки)
  destroy() {
    Modia.EventBus.off('tree:selected', this);
  }
}
```

---

### 🛡 Ограничения

- **Не использовать для бизнес-логики** — только для передачи состояния между слоями (DOM ↔ Domain ↔ UI).
- **Не заменять AJAX** — данные, приходящие с бэка, должны обрабатываться через `DataTransportLayer`, а не напрямую эмититься.
- **Не дублировать DOM-события** — если достаточно `change`, `click`, `input` — использовать их.

---

### ✅ Критерии проверки соответствия

- [ ] EventBus не зависит от jQuery.
- [ ] Все методы работают без ошибок при отсутствии подписчиков.
- [ ] При вызове `off(context)` удаляются все обработчики, зарегистрированные с этим контекстом.
- [ ] При `turbolinks:before-cache` все обработчики сбрасываются.
- [ ] Можно использовать параллельно с `Container` — они не конфликтуют.
- [ ] События **не пузырятся** в DOM — это чисто JS-шина.

---

### 📁 Расположение в проекте

```
modia/
└── services/
    └── event_bus.js   ← export { EventBus }
```

Регистрация в `index.js`:

```js
import { EventBus } from './services/event_bus.js';
window.Modia.EventBus = EventBus;
```

---

### 🔄 Миграционная стратегия

1. Добавить `EventBus` в ядро.
2. В новых компонентах (`v1.1+`) использовать `EventBus` вместо `trigger('custom-event')`.
3. Постепенно рефакторить старые файлы:
   - `dqf_check_constructor.js` → заменить `#jstree_change_ids_trigger.click()` на `EventBus.emit('tree:selected')`
   - `regulated_queries.js` → подписка на `tree:selected` вместо `click`-триггера

