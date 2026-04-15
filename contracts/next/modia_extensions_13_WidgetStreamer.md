Отлично. Ниже — **технические контракты на недостающие слои**, которые не были описаны в предыдущих файлах (включая `modia_extensions_13_WidgetStreamer.md` и его версии).

Это **три новых уровня**, которые **не входят в десятку основных**, но критически важны для полной архитектуры:

3. **WidgetStreamer** — расширенная реализация `AsyncWidgetComponent`, поддерживающая потоковую загрузку.

---

## 📘 Технический контракт: **WidgetStreamer**

> **Фаза**: v1.2  
> **Цель**: обеспечить постепенно улучшающуюся загрузку виджетов — от простого batch-режима до потоковой передачи (streaming) с параллельной обработкой на бэке — при сохранении единой архитектуры и совместимости с Rails.

### 🔧 Общие принципы

- **Единый endpoint**: `/render` — поддерживает оба режима: `mode=batch`, `mode=stream`.
- **Автоматическое обнаружение поддержки streaming**.
- **Расширяемость**: каждый виджет — отдельный рендерер, зарегистрированный в хэш-таблице.
- **Производительность**: бэк не дублирует загрузку контекста — `target` загружается один раз.
- **Безопасность**: все виджеты — только рендеринг, без побочных эффектов.

### ⚙️ Фаза 1: Простой batch-режим (v1.1)

#### Фронт:
```js
// AsyncWidgetComponent вызывает
WidgetStreamer.add('counter_badge', { target: 'data_mart:734' });

// Через 50 мс → POST /render
{
  "mode": "batch",
  "target": "data_mart:734",
  "widgets": ["counter_badge", "vault_status"]
}
```

#### Бэк (Rails):
```ruby
def stream
  target = resolve_target(params[:target]) # DataMart.find(734)
  widgets = params[:widgets]

  result = {}
  widgets.each do |name|
    result[name] = render_widget(name, target)
  end

  render json: result
end
```

→ **Просто, быстро, работает сегодня.**

### ⚙️ Фаза 2: Потоковый режим (v1.2)

#### Фронт (авто-переключение):
```js
const response = await fetch('/render', { method: 'POST', body: JSON.stringify(payload) });

if (response.headers.get('content-type')?.includes('x-ndjson')) {
  // обрабатываем поток
  parseStream(response.body);
} else {
  // обычный JSON
  const data = await response.json();
  updateWidgets(data);
}
```

#### Бэк (Rails с streaming):
```ruby
def stream
  if params[:mode] == 'stream' || request.headers['Accept'] == 'application/x-ndjson'
    stream_widgets
  else
    batch_widgets
  end
end

private

def stream_widgets
  target = resolve_target(params[:target])

  response.headers['Content-Type'] = 'application/x-ndjson'
  response.headers['Transfer-Encoding'] = 'chunked'

  # Параллельная обработка (опционально)
  threads = params[:widgets].map do |name|
    Thread.new do
      sleep rand(0.01..0.1) # имитация разной сложности
      [name, render_widget(name, target)]
    end
  end

  # Отправка по мере готовности
  threads.each do |t|
    name, html = t.value
    response.stream.write({ widget: name, html: html }.to_json + "\n")
    response.stream.flush
  end
ensure
  response.stream.close
end
```

### 📁 Расположение в проекте

```
modia/
├── services/
│   └── widget_streamer.js   ← фронт: add(), flush(), parseStream()
└── components/
    └── async_widget_component.js  ← вызывает WidgetStreamer
```

На бэке:
```
app/
├── controllers/
│   └── widgets_controller.rb
├── services/
│   └── widget_renderers.rb
└── views/
    └── widgets/
        ├── _counter_badge.html.erb
        └── _vault_status.html.erb
```

### 🔄 Стратегия внедрения

| Этап | Действие | Результат |
|------|--------|----------|
| **v1.1** | Реализовать `mode=batch` + `AsyncWidgetComponent` | Ускорение рендеринга, уход от HTTP-вызовов в partials |
| **v1.2** | Добавить `mode=stream` + `ReadableStream` | Виджеты появляются по мере готовности |
| **v1.3** | Добавить параллельную обработку на бэке | Масштабирование под тяжёлые вычисления |
| **v2.0** | Использовать `/render` как основной способ загрузки всего контента страницы | Путь к SPA без полного перехода |

---

## ✅ Итог

Три новых технических контракта:

3. **WidgetStreamer** — для асинхронной загрузки виджетов с потоковой передачей.

