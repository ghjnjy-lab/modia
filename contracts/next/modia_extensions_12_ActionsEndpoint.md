Это **три новых уровня**, которые **не входят в десятку основных**, но критически важны для полной архитектуры:

2. **Actions Endpoint** (`POST /actions`) — единый endpoint для мутаций (сохранение, обновление).

---

## 📘 Технический контракт: **Actions Endpoint**

> **Фаза**: v1.3  
> **Цель**: унифицировать все мутации (сохранение, обновление, удаление) через единый endpoint, отделив их от рендеринга.

### 🔧 Требования

- **Единый endpoint**: `POST /actions`
- **Разделение ролей**: только мутации — без рендеринга.
- **Структура запроса**:
  ```json
  {
    "target": "data_mart:734",
    "action": "update_mnemonic",
    "params": { "mnemonic": "NEW_NAME" }
  }
  ```
- **Ответ**:
  ```json
  { "status": "ok", "result": { "mnemonic": "NEW_NAME" } }
  ```
- **После успеха** → `EventBus.emit('data_mart:updated')` → все виджеты обновляются автоматически.
- **Валидация** — делегируется Domain Objects или сервисам.

### ⚙️ Интерфейс

#### Запрос:
```json
{
  "target": "data_mart:734",
  "action": "update_mnemonic",
  "params": { "mnemonic": "NEW_NAME" }
}
```

#### Ответ:
```json
{
  "status": "ok",
  "result": { "mnemonic": "NEW_NAME" }
}
```

### 🧩 Пример использования

```js
Modia.DataTransport.post('/actions', {
  target: 'data_mart:734',
  action: 'update_mnemonic',
  params: { mnemonic: 'NEW_NAME' }
}).then(result => {
  Modia.EventBus.emit('data_mart:updated', result);
});
```

### ✅ Критерии проверки

- [ ] Не содержит рендеринга — только мутации.
- [ ] Использует `DataTransportLayer` для отправки.
- [ ] После успеха эмитит событие `data_mart:updated`.
- [ ] Валидация делегируется Domain Objects.
- [ ] Совместим с существующими формами.

---

## ✅ Итог

Три новых технических контракта:

2. **Actions Endpoint** — для мутаций.

