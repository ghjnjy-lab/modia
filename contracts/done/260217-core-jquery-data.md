<!-- Версия: 1.2 | Последнее обновление: 2026-02-17 -->

# Контракт: core.js (Ядро с jQuery Data API)

## Изменения v1.2

| Компонент | Изменение | Назначение |
|-----------|-----------|------------|
| BaseComponent | `this.$el.data('modia-component', this)` | Хранение ссылки на компонент |
| ComponentScanner | Проверка `$(el).data('modia-component')` | Защита от дублирования на элементе |
| BaseComponent | `this.$el.off('.modia')` в destroy() | Очистка обработчиков по пространству |
| BaseComponent | `this.$el.removeData('modia-component')` | Очистка данных при уничтожении |
| ComponentScanner | Внутренний реестр `instances: []` | Для отладки и диагностики |
| ComponentScanner | Метод `unregisterInstance(component)` | Очистка реестра при destroy() |

## BaseComponent

```javascript
class BaseComponent {
  constructor(element) {
    this.$el = $(element);
    this.config = this._parseConfig();
    
    // Хранение ссылки на компонент
    this.$el.data('modia-component', this);
    
    // Регистрация в глобальном реестре
    ComponentScanner.registerInstance(this);
  }
  
  destroy() {
    // Очистка обработчиков с пространством .modia
    this.$el.off('.modia');
    // Очистка данных
    this.$el.removeData('modia-component');
    // Удаление из глобального реестра
    ComponentScanner.unregisterInstance(this);
  }
  
  // Статический метод для получения компонента
  static fromElement(element) {
    return $(element).data('modia-component');
  }
}
```

## ComponentScanner

```javascript
class ComponentScanner {
  static components = {}; // Зарегистрированные классы
  static instances = [];  // Глобальный реестр экземпляров (для отладки)
  
  static register(ComponentClass) {
    const name = ComponentClass.componentName;
    this.components[name] = ComponentClass;
  }
  
  static registerInstance(instance) {
    this.instances.push(instance);
  }
  
  static unregisterInstance(instance) {
    const index = this.instances.indexOf(instance);
    if (index > -1) {
      this.instances.splice(index, 1);
    }
  }
  
  static scan(root = document) {
    const instances = [];
    
    Object.entries(this.components).forEach(([name, ComponentClass]) => {
      const selector = `[data-component="${name}"]`;
      $(root).find(selector).addBack(selector).each((i, el) => {
        // Проверка: уже инициализирован ли этот элемент?
        if ($(el).data('modia-component')) {
          Modia.warn(`Компонент уже инициализирован: ${name}`, 'ComponentScanner');
          return; // Пропускаем этот элемент, но не другие
        }
        
        const instance = new ComponentClass(el);
        instances.push(instance);
      });
    });
    
    return instances;
  }
}
```

## Кастомные события (jQuery)

| Событие | Когда | Данные |
|---------|-------|--------|
| `modia:initialized` | После автоинициализации | `{ instances: [...] }` |
| `modia:scanned` | После scan() | `{ instances: [...] }` |
| `modia:component-created` | После создания компонента | `{ component: ... }` |

## Пространство имён событий

```javascript
// Регистрация с пространством
this.$el.on('submit.modia', handler);
this.$el.on('input.modia', '[name]', handler);

// Очистка всех обработчиков компонента
this.$el.off('.modia'); // Удаляет только .modia события
```

## Критерии проверки

- [ ] Компонент хранится в `$.data('modia-component')`
- [ ] ComponentScanner не создаёт дубликаты на одном элементе
- [ ] Несколько элементов = несколько экземпляров компонента
- [ ] `destroy()` очищает данные и обработчики
- [ ] `Component.fromElement(el)` возвращает компонент
- [ ] Глобальный реестр заполняется при сканировании
- [ ] Глобальный реестр очищается при `destroy()`

## План развития (v1.3+)

| Функция | Описание | Статус |
|---------|----------|--------|
| EventBus | Глобальная шина событий | ⏳ v1.3 |
| LocalContainer | Локальные контейнеры для вложенных компонентов | ⏳ v1.3 |
| Рекурсивное сканирование | Инициализация внутри компонентов | ⏳ v1.3 |
