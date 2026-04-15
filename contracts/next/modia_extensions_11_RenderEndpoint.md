Отлично. Ниже — **технические контракты на недостающие слои**, которые не были описаны в предыдущих файлах (включая `modia_extensions_11_RenderEndpoint.md` и его версии).

Это **три новых уровня**, которые **не входят в десятку основных**, но критически важны для полной архитектуры:

1. **Render Endpoint** (`POST /render`) — единый endpoint для рендеринга UI-блоков (batch + streaming).

---

## 📘 Технический контракт: **Render Endpoint**

> **Фаза**: v1.1  
> **Цель**: унифицировать рендеринг всех динамических блоков — от виджетов до модалок — через **единый endpoint**, избегая дублирования partials и HTTP-вызовов в бэк-рендере.

### 🔧 Требования

- **Единый endpoint**: `POST /render`
- Поддержка двух режимов:
  - `mode=batch` → отдаёт JSON с `{ widget1: html, widget2: html }`
  - `mode=stream` → отдаёт NDJSON поток
- **Автоматическое обнаружение поддержки streaming**:
  - Фронт проверяет `response.headers['Content-Type']` → если `application/x-ndjson` → парсит поток, иначе — обычный JSON.
- **Поддержка источников данных**:
  - `source: "tables"` → `/api/tables`
  - `source: "fields-of(table)"` → динамически зависит от значения поля `table`
- **Совместимость с HTML-first**: если шаблон не найден в реестре — fallback на `[data-template]`.
- **Кэширование ответа** на время сессии.

### ⚙️ Интерфейс

#### Запрос (batch-режим):
```json
{
  "target": "data_mart:734",
  "widgets": ["counter_badge", "vault_status"]
}
```

#### Ответ (batch):
```json
{
  "counter_badge": "<span>42</span>",
  "vault_status": "<i class='ok'></i>"
}
```

#### Запрос (streaming-режим):
```json
{
  "mode": "stream",
  "target": "data_mart:734",
  "widgets": ["counter_badge", "vault_status"]
}
```

#### Ответ (streaming — NDJSON):
```ndjson
{"widget":"counter_badge","html":"<span>42</span>"}
{"widget":"vault_status","html":"<i class='ok'></i>"}
```

### 🧩 Архитектура рендереров

```ruby
# app/services/widget_renderers.rb
class WidgetRenderers
  RENDERERS = {
    'counter_badge' => ->(target) { render_to_string(partial: 'widgets/counter_badge', locals: { target: }) },
    'vault_status'  => ->(target) { VaultChecker.status(target).html },
    'availability'  => ->(target) { AvailabilityService.new(target).html }
  }

  def self.render(name, target)
    RENDERERS[name]&.call(target) || "<!-- unknown widget: #{name} -->"
  end
end
```

### ✅ Критерии проверки

- [ ] Работает в batch-режиме.
- [ ] Поддерживает streaming-режим (NDJSON).
- [ ] Автоматически определяет режим по `Content-Type`.
- [ ] Использует `TemplateRegistry` для шаблонов.
- [ ] Кэширует ответ на время сессии.
- [ ] Совместим с Turbolinks и UJS.

---

---

## ✅ Итог

Три новых технических контракта:

1. **Render Endpoint** — для рендеринга UI-блоков.
