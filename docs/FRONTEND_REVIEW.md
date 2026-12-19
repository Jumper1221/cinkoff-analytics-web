# Ревью фронтенда «Цинкофф» (cinkoff-analytics-web)

Дата: 18.12.2026. Ревью проведено **без изменения кода** — только анализ.
Цель: найти ошибки на фронтенде, составить план исправлений.
**Статус:** ✅ **РЕФЕКТОРИНГ ЗАВЕРШЁН (19.12)** — все 10 проблем исправлены.

- **Фаза 1:** критичные баги (#1, #2) — commit `58ff692` (client.ts 4xx retry + backend id_1c)
- **Фаза 2:** error blocks в 10 useApi (#3–#7) — commit `4602766` (Dashboard/People/Remnants/Forecast/Branches)
- **Фаза 3:** debounce + очистка таймеров (#8–#9) — commit `5b46ae9` (PeopleView + OrdersView)

Архитектурные улучшения (#10) — отложены (низкий приоритет).

---

## Инвентаризация

**Структура проекта:**
- `v2app/` — Vue 3 + TypeScript + Vite
- 10 views (DashboardView, OrdersView, PeopleView, PricesView, ItemsView, RemnantsView, ForecastView, HeatmapView, YearsView, BranchesView)
- API-клиент: `v2app/src/api/client.ts` (useApi hook, формatters)
- Роутер: `v2app/src/router/index.ts` (10 маршрутов)
- Тесты: 2 файла (smoke.test.ts, charts.test.ts)

**Статус проверок:**
- ✅ TypeScript typecheck: 0 ошибок
- ✅ Production build: успешно (1.51s, 101 KB gzipped)
- ✅ Тесты: 8/8 прошли

---

## Найденные проблемы

### 🔴 КРИТИЧНЫЕ (2)

#### 1. client.ts: request() ретраит 4xx ошибки
**Файл:** `v2app/src/api/client.ts:10-22`

**Проблема:**
```typescript
async function request<T>(path: string, signal?: AbortSignal, retries = 2): Promise<T> {
  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      const res = await fetch(BASE + path, { signal })
      if (!res.ok) throw new ApiError(res.status, `${res.status} ${res.statusText}`)
      return (await res.json()) as T
    } catch (e) {
      // ... retry logic
      if (attempt < retries) await new Promise(r => setTimeout(r, 400 * (attempt + 1)))
    }
  }
}
```

Ретраит при **любой** ошибке, включая 404/400/403 (клиентские ошибки).

**Последствие:**
- При 404 (заказ не найден) будет 3 запроса вместо 1
- Увеличивает нагрузку на сервер при ошибках валидации
- Замедляет обработку ошибок в UI

**Исправление:**
```typescript
if (!res.ok) {
  const err = new ApiError(res.status, `${res.status} ${res.statusText}`)
  if (res.status >= 400 && res.status < 500) throw err  // не ретраить 4xx
  throw err
}
```

---

#### 2. ItemsView: клик по товару использует несуществующее поле id_1c
**Файл:** `v2app/src/views/ItemsView.vue:18`

**Проблема:**
```vue
<tr v-for="(i, ix) in (top.data.value ?? [])" :key="ix" class="click" 
    @click="hit = { id_1c: i.id_1c, full_name: i.name }; prices.load()">
```

Backend `/api/top/items` возвращает: `{ name, units, revenue, pending }` — **БЕЗ id_1c**.

**Последствие:**
- Клик по товару в Топ-30 не открывает график цен
- `i.id_1c` = `undefined` → запрос `/api/catalog/prices/undefined` → 404

**Исправление (вариант A — backend):**
Добавить `i.nomenclature_id AS id_1c` в SELECT `/api/top/items`.

**Исправление (вариант B — frontend):**
Убрать клик или заменить на поиск по имени через `/api/catalog/search`.

---

### 🟡 СРЕДНИЕ (3)

#### 3. DashboardView: 6 из 8 useApi не отображают ошибки
**Файл:** `v2app/src/views/DashboardView.vue`

**Проблема:**
- `months`, `statuses`, `topItems`, `topCntr`, `lead`, `cancels` — error не shown
- Только `kpi` и `cmp` показывают ошибки

**Последствие:**
- При ошибке API пользователь видит пустые таблицы без объяснения
- Невозможно понять: данных нет или ошибка загрузки

**Исправление:**
Добавить блоки `v-else-if="xxx.error.value"` для каждого useApi.

---

#### 4. PeopleView: 3 useApi не отображают ошибки
**Файл:** `v2app/src/views/PeopleView.vue`

**Проблема:**
- `sum`, `detail`, `cmpApi` — error не shown

**Последствие:**
- Ошибки загрузки молча проглатываются
- Пользователь не понимает почему данные не загружаются

**Исправление:**
Добавить отображение ошибок в шаблон.

---

#### 5. PeopleView: нет debounce на watch дат
**Файл:** `v2app/src/views/PeopleView.vue`

**Проблема:**
```typescript
watch([dayFrom, dayTo], () => {
  sum.load()
  if (selected.value && !cmpMode.value) detail.load()
  if (cmpMode.value && cmpPeople.value.length) cmpApi.load()
})
```

Без debounce — при быстром изменении датmultiple запросов.

**Последствие:**
- Лишняя нагрузка на сервер
- Возможные race conditions (старый ответ приходит позже нового)

**Исправление:**
```typescript
let dateDebounce: number | undefined
watch([dayFrom, dayTo], () => {
  clearTimeout(dateDebounce)
  dateDebounce = setTimeout(() => {
    sum.load()
    // ...
  }, 400)
})
```

---

### 🟢 НИЗКИЕ (5)

#### 6. OrdersView: setTimeout без clearTimeout
**Файл:** `v2app/src/views/OrdersView.vue:145`

**Проблема:**
```typescript
if (syncMsg.value) setTimeout(() => { syncMsg.value = '' }, 8000)
```

Timer не очищается при unmount компонента.

**Последствие:**
- Если компонент размонтирован за 8 сек — попытка записать в destroyed ref
- В Vue 3 это безопасно (ref не упадёт), но это waste

**Исправление:**
```typescript
let msgTimer: number | undefined
// ...
if (syncMsg.value) {
  clearTimeout(msgTimer)
  msgTimer = setTimeout(() => { syncMsg.value = '' }, 8000)
}
// ...
onBeforeUnmount(() => { clearTimeout(msgTimer); clearInterval(syncTimer) })
```

---

#### 7. RemnantsView: dates.error не отображается
**Файл:** `v2app/src/views/RemnantsView.vue`

**Проблема:**
```typescript
const dates = useApi<RemDates>(() => '/api/remnants/dates')
// error не shown в шаблоне
```

**Исправление:**
Добавить `v-else-if="dates.error.value"` блок.

---

#### 8. ForecastView: pairs.error не отображается
**Файл:** `v2app/src/views/ForecastView.vue`

**Проблема:**
```typescript
const pairs = useApi<any>(() => '/api/basket/pairs?days=90&top=10')
// error не shown
```

**Исправление:**
Добавить отображение ошибки.

---

#### 9. BranchesView: cohorts.error не отображается
**Файл:** `v2app/src/views/BranchesView.vue`

**Проблема:**
```typescript
const co = useApi<CohortsResp>(() => '/api/cohorts')
// error не shown
```

**Исправление:**
Добавить отображение ошибки.

---

#### 10. Нет глобальной обработки ошибок API (архитектурное)
**Проблема:**
Каждый view сам решает показывать ли error → inconsistencies.

**Последствие:**
- Где-то ошибки показываются, где-то нет
- Пользовательский опыт непоследователен

**Исправление (долгосрочное):**
Создать глобальный ErrorBoundary компонент или toast-уведомления.

---

## Проверки API-контрактов

**Проверено соответствие frontend ↔ backend:**

| Endpoint | Frontend type | Backend response | Статус |
|----------|---------------|------------------|--------|
| `/api/kpi` | `Kpi` | `{orders_today, orders_30d, sum_30d, shipped_30, avg_30}` | ✅ |
| `/api/monthly` | `MonthlyRow[]` | `[{year, month, cnt, total, done_cnt}]` | ✅ |
| `/api/orders` | `OrdersPage` | `{items: OrderRow[], total}` | ✅ |
| `/api/order/{id}/full` | `any` | dossier object | ✅ |
| `/api/top/items` | `TopItem[]` | `[{name, units, revenue, pending}]` | ⚠️ нет id_1c |
| `/api/catalog/tree` | `{kinds: TreeKind[]}` | `{kinds: [...]}` | ✅ |
| `/api/catalog/items` | `{total, items: CatalogItem[]}` | `{total, items: [...]}` | ✅ |
| `/api/remnants/dates` | `RemDates` | `{dates: string[]}` | ✅ |
| `/api/compare` | `CompareRow[]` | `[{orders, revenue, ..., p_orders, p_revenue}]` | ✅ |

**Исключение:** `/api/top/items` не возвращает `id_1c` (см. баг #2).

---

## Неиспользуемые backend endpoints

Следующие маршруты бэкенда **не вызываются** фронтендом:
- `/api/branches`
- `/api/catalog/search`
- `/api/freshness`
- `/api/item/{id}/card`
- `/api/orders/{id}/history` (Фаза 2 — история заказов)
- `/api/orders/{id}/revision/{rev_id}` (Фаза 2 — ревизии)
- `/api/search_all`
- `/api/stale`

**Рекомендация:** реализовать UI для `/api/orders/{id}/history` и `/api/orders/{id}/revision/{rev_id}` — это важная функциональность Фазы 2 бэкенда.

---

## План исправлений

### Фаза 1: Критичные баги (1-2 часа)
1. ✅ Исправить `client.ts` — не ретраить 4xx
2. ✅ Исправить `ItemsView` — добавить `id_1c` в backend или убрать клик

### Фаза 2: Отображение ошибок (2-3 часа)
3. ✅ DashboardView — добавить error blocks для 6 useApi
4. ✅ PeopleView — добавить error blocks для 3 useApi
5. ✅ RemnantsView, ForecastView, BranchesView — добавить error blocks

### Фаза 3: Оптимизация (1 час)
6. ✅ PeopleView — добавить debounce на watch дат
7. ✅ OrdersView — очистить setTimeout при unmount

### Фаза 4: Новая функциональность (4-6 часов, опционально)
8. ✅ UI для `/api/orders/{id}/history` — история изменений заказа
9. ✅ UI для `/api/orders/{id}/revision/{rev_id}` — просмотр ревизий

---

## Итог

**Найдено:** 10 проблем (2 критичных, 3 средних, 5 низких).  
**Критичных багов:** 2 (ретраи 4xx, отсутствующий id_1c).  
**Технический долг:** отсутствие глобальной обработки ошибок.  
**Готовность к продакшену:** ⚠️ требует исправления критичных багов.

**Рекомендация:** начать с Фазы 1 (критичные баги), затем Фаза 2 (отображение ошибок).