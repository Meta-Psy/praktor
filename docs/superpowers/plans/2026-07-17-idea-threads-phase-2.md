# «Нити идей» Фаза 2 — синк GitHub + входящие. План реализации

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Периодический и ручной синк PR из GitHub в точки нитей: обновление статусов существующих точек, эвристика привязки новых PR к нитям (через входящие, `confirmed=0`), WS-событие `thread_updated`, бейдж свежести синка. Плюс follow-up из PR #27: sentinel `store.ErrNotFound` → честные 404.

**Architecture:** Новый пакет `internal/threads` (DTO `PR`, эвристика `MatchThread`, фоновый `Syncer` с тикером — паттерн `radar.Collector`). GitHub-клиент `internal/web` получает метод `ListPRs` (state=all, пагинация). Синк пишет через `*store.Store` (новые методы + KV-таблица `threads_meta` для timestamp последнего успеха), публикует событие в NATS `events.threads` — существующая подписка `events.>` в web уже пробрасывает его в WebSocket. Ручной синк — `POST /api/threads/sync` через интерфейс `threadSyncer` на `Server` (сеттер, без расширения конструктора). CRUD-обработчики нитей дополнительно шлют `thread_updated` напрямую в hub.

**Tech Stack:** Go 1.26, modernc.org/sqlite, embedded NATS, httptest для GitHub-моков. Без новых зависимостей.

**Спека:** `_specs/2026-07-17-praktor-idea-threads-design.md` (§2 Синк, §3 API, «Риски», «Фазы» п.2).

**Ветка:** `feature/idea-threads-2` от свежего `main` (7cbaea9+). Merge PR — только Alex.

**Границы фазы (НЕ делаем):** UI (входящие/бейдж/карта — фаза 3–4), `GET /api/threads/tips` (фаза 3), `GET /api/threads/{id}/context` (фаза 5), LLM-классификация, hot reload конфига синка (стартовый гейт, как radar).

## Окружение (Windows-машина Alex)

`go.exe` не в PATH — запускать как `& "C:\Program Files\Go\bin\go.exe"` (далее в шагах — просто `go`, подставлять полный путь). Перед build/test: `$env:CGO_ENABLED='0'`. `golangci-lint` на машине нет — вместо него `go vet ./...`.

```powershell
git checkout main; git pull --ff-only
git checkout -b feature/idea-threads-2
$env:CGO_ENABLED = '0'
```

## Структура файлов

| Файл | Действие | Ответственность |
|---|---|---|
| `internal/store/threads.go` | изменить | `ErrNotFound`, `GetPointByPR`, `UpdatePointPRState`, `ListProjectThreads`, `Set/GetThreadsMeta` |
| `internal/store/store.go` | изменить | миграция: таблица `threads_meta` |
| `internal/store/threads_test.go` | изменить | тесты нового store-слоя |
| `internal/threads/pr.go` | создать | DTO `PR` + `PRState()`/`EventDate()` |
| `internal/threads/match.go` | создать | `slugify`, `MatchThread` (чистые функции) |
| `internal/threads/sync.go` | создать | `Syncer`: `Run`, `SyncOnce`, `Status` |
| `internal/threads/*_test.go` | создать | тесты пакета |
| `internal/web/github.go` | изменить | `ListPRs(ctx, repo)` → `[]threads.PR` |
| `internal/web/github_test.go` | изменить | тест `ListPRs` |
| `internal/web/server.go` | изменить | поле `threadSync`, интерфейс `threadSyncer`, `SetThreadSync` |
| `internal/web/api_threads.go` | изменить | `handleThreadsSync`, `Sync` в map-ответе, 404 по `ErrNotFound`, `notifyThreadsChanged` в CRUD |
| `internal/web/api_threads_test.go` | изменить | тесты обработчиков |
| `internal/web/api.go` | изменить | маршрут `POST /api/threads/sync` |
| `internal/natsbus/topics.go` | изменить | `TopicEventsThreads` |
| `internal/config/config.go` | изменить | `ThreadsConfig{SyncInterval}` |
| `cmd/praktor/main.go` | изменить | сборка и запуск `Syncer`, `SetThreadSync` |
| `config/praktor.example.yaml` | изменить | пример `threads.sync_interval` |

Зависимости пакетов: `threads` → `store` (и только); `web` → `threads` (DTO в потребителе — тот же паттерн, что `web.GitHubClient.SearchRepos` → `radar.RadarRepo`). Цикла нет.

---

### Task 1: Sentinel `store.ErrNotFound` (follow-up PR #27)

**Files:**
- Modify: `internal/store/threads.go` (ConfirmPoint:225-235, MaterializePoint:240-270)
- Test: `internal/store/threads_test.go`

- [ ] **Step 1: Написать падающие тесты**

В конец `internal/store/threads_test.go` (добавить `"errors"` в импорты файла):

```go
func TestConfirmPointNotFoundSentinel(t *testing.T) {
	s := newTestStore(t)
	err := s.ConfirmPoint("nope", "t1")
	if !errors.Is(err, ErrNotFound) {
		t.Fatalf("confirm missing: err = %v, want ErrNotFound", err)
	}
}

func TestMaterializePointNotFoundSentinel(t *testing.T) {
	s := newTestStore(t)
	if err := s.CreateThread(mkThread("t1", "praktor", "Штаб UX")); err != nil {
		t.Fatalf("thread: %v", err)
	}
	// нет pr-точки → ErrNotFound
	if err := s.MaterializePoint("no-pr", "no-planned", "t1"); !errors.Is(err, ErrNotFound) {
		t.Fatalf("missing pr: err = %v, want ErrNotFound", err)
	}
	// pr-точка есть, planned нет → ErrNotFound
	if err := s.CreatePoint(ThreadPoint{ID: "pr1", Kind: "pr", Title: "x",
		Repo: "o/r", PRNumber: 1}); err != nil {
		t.Fatalf("point: %v", err)
	}
	if err := s.MaterializePoint("pr1", "no-planned", "t1"); !errors.Is(err, ErrNotFound) {
		t.Fatalf("missing planned: err = %v, want ErrNotFound", err)
	}
}
```

- [ ] **Step 2: Убедиться, что тесты падают**

Run: `go test ./internal/store/ -run 'NotFoundSentinel' -v`
Expected: FAIL (обе ошибки — обычные `fmt.Errorf`, `errors.Is` = false)

- [ ] **Step 3: Реализация**

В `internal/store/threads.go` после импортов (рядом с `nullStr`):

```go
// ErrNotFound помечает отсутствие строки; веб-слой мапит его в 404.
var ErrNotFound = errors.New("not found")
```

В `ConfirmPoint` заменить ветку `n == 0`:

```go
	if n, _ := res.RowsAffected(); n == 0 {
		return fmt.Errorf("confirm point %s: %w", id, ErrNotFound)
	}
```

В `MaterializePoint` — чтение pr-строки и ветку `n == 0`:

```go
	err = tx.QueryRow(`SELECT repo, pr_number, pr_url, pr_state, event_date FROM thread_points WHERE id = ?`,
		prPointID).Scan(&repo, &prNumber, &prURL, &prState, &eventDate)
	if errors.Is(err, sql.ErrNoRows) {
		return fmt.Errorf("materialize: pr point %s: %w", prPointID, ErrNotFound)
	}
	if err != nil {
		return fmt.Errorf("materialize read pr: %w", err)
	}
```

```go
	if n, _ := res.RowsAffected(); n == 0 {
		return fmt.Errorf("materialize: planned point %s in thread %s: %w", plannedPointID, threadID, ErrNotFound)
	}
```

- [ ] **Step 4: Тесты зелёные**

Run: `go test ./internal/store/ -v`
Expected: PASS (все, включая старые — сообщения ошибок изменились, но старые тесты проверяют только `err != nil`)

- [ ] **Step 5: Commit**

```powershell
git add internal/store/threads.go internal/store/threads_test.go
git commit -m "feat(store): sentinel ErrNotFound for thread point lifecycle"
```

---

### Task 2: 404 по `ErrNotFound` в confirm-обработчике

**Files:**
- Modify: `internal/web/api_threads.go` (confirmPoint:280-313)
- Test: `internal/web/api_threads_test.go`

- [ ] **Step 1: Падающие тесты**

В конец `internal/web/api_threads_test.go`:

```go
func TestConfirmPointMissing404(t *testing.T) {
	st := newTestStoreForWeb(t)
	srv := &Server{store: st}
	seedThread(t, st, "t1", "praktor", "Штаб UX")

	req := httptest.NewRequest(http.MethodPost, "/api/points/nope/confirm",
		strings.NewReader(`{"thread_id":"t1"}`))
	req.SetPathValue("id", "nope")
	rec := httptest.NewRecorder()
	srv.confirmPoint(rec, req)
	if rec.Code != http.StatusNotFound {
		t.Fatalf("confirm missing point = %d, want 404 (body=%s)", rec.Code, rec.Body.String())
	}
}

func TestMaterializeMissingPlanned404(t *testing.T) {
	st := newTestStoreForWeb(t)
	srv := &Server{store: st}
	seedThread(t, st, "t1", "praktor", "Штаб UX")
	_ = st.CreatePoint(store.ThreadPoint{ID: "pr1", Kind: "pr", Title: "x",
		Repo: "Meta-Psy/praktor", PRNumber: 30})

	req := httptest.NewRequest(http.MethodPost, "/api/points/pr1/confirm",
		strings.NewReader(`{"thread_id":"t1","materialize_point_id":"nope"}`))
	req.SetPathValue("id", "pr1")
	rec := httptest.NewRecorder()
	srv.confirmPoint(rec, req)
	if rec.Code != http.StatusNotFound {
		t.Fatalf("materialize missing planned = %d, want 404 (body=%s)", rec.Code, rec.Body.String())
	}
}
```

- [ ] **Step 2: Убедиться, что падают**

Run: `go test ./internal/web/ -run 'Missing404|MissingPlanned404' -v`
Expected: FAIL (сейчас оба пути отдают 500)

- [ ] **Step 3: Реализация**

В `confirmPoint` обе ветки ошибок store заменить на общий маппинг (добавить `"errors"` в импорты `api_threads.go`):

```go
	if body.MaterializePointID != "" {
		err = s.store.MaterializePoint(id, body.MaterializePointID, body.ThreadID)
	} else {
		err = s.store.ConfirmPoint(id, body.ThreadID)
	}
	if err != nil {
		code := http.StatusInternalServerError
		if errors.Is(err, store.ErrNotFound) {
			code = http.StatusNotFound
		}
		jsonError(w, err.Error(), code)
		return
	}
	jsonResponse(w, map[string]string{"status": "confirmed"})
```

(`err` уже в области видимости после `th, err := s.store.GetThread(...)` выше — использовать `=`, не `:=`)

- [ ] **Step 4: Тесты зелёные**

Run: `go test ./internal/web/ -run 'Confirm|Materialize' -v`
Expected: PASS

- [ ] **Step 5: Commit**

```powershell
git add internal/web/api_threads.go internal/web/api_threads_test.go
git commit -m "fix(web): map store.ErrNotFound to 404 in point confirm"
```

---

### Task 3: Store-слой синка — `threads_meta`, поиск по PR, апдейт статуса

**Files:**
- Modify: `internal/store/store.go` (миграции, после блока thread_notes ~строка 216)
- Modify: `internal/store/threads.go`
- Test: `internal/store/threads_test.go`

- [ ] **Step 1: Падающие тесты**

```go
func TestGetPointByPR(t *testing.T) {
	s := newTestStore(t)
	if err := s.CreatePoint(ThreadPoint{ID: "p1", Kind: "pr", Title: "x",
		Repo: "Meta-Psy/praktor", PRNumber: 27, PRState: "open"}); err != nil {
		t.Fatalf("create: %v", err)
	}
	got, err := s.GetPointByPR("Meta-Psy/praktor", 27)
	if err != nil || got == nil || got.ID != "p1" {
		t.Fatalf("get = %+v, %v", got, err)
	}
	missing, err := s.GetPointByPR("Meta-Psy/praktor", 999)
	if err != nil || missing != nil {
		t.Fatalf("missing = %+v, %v", missing, err)
	}
}

func TestUpdatePointPRState(t *testing.T) {
	s := newTestStore(t)
	_ = s.CreatePoint(ThreadPoint{ID: "p1", Kind: "pr", Title: "x",
		Repo: "o/r", PRNumber: 1, PRState: "open"})
	if err := s.UpdatePointPRState("p1", "merged", "2026-07-17T10:00:00Z"); err != nil {
		t.Fatalf("update: %v", err)
	}
	got, _ := s.GetPoint("p1")
	if got.PRState != "merged" || got.EventDate != "2026-07-17T10:00:00Z" {
		t.Errorf("after update = %+v", got)
	}
	if err := s.UpdatePointPRState("nope", "merged", ""); !errors.Is(err, ErrNotFound) {
		t.Fatalf("missing: err = %v, want ErrNotFound", err)
	}
}

func TestListProjectThreads(t *testing.T) {
	s := newTestStore(t)
	_ = s.CreateThread(mkThread("t1", "praktor", "Штаб UX"))
	_ = s.CreateThread(mkThread("t2", "mentis", "Стратегия"))
	got, err := s.ListProjectThreads("praktor")
	if err != nil || len(got) != 1 || got[0].ID != "t1" {
		t.Fatalf("list praktor = %+v, %v", got, err)
	}
}

func TestThreadsMeta(t *testing.T) {
	s := newTestStore(t)
	if v, err := s.GetThreadsMeta("last_sync_success"); err != nil || v != "" {
		t.Fatalf("empty meta = %q, %v", v, err)
	}
	if err := s.SetThreadsMeta("last_sync_success", "2026-07-17T10:00:00Z"); err != nil {
		t.Fatalf("set: %v", err)
	}
	if err := s.SetThreadsMeta("last_sync_success", "2026-07-17T11:00:00Z"); err != nil {
		t.Fatalf("overwrite: %v", err)
	}
	if v, _ := s.GetThreadsMeta("last_sync_success"); v != "2026-07-17T11:00:00Z" {
		t.Fatalf("meta = %q", v)
	}
}
```

- [ ] **Step 2: Убедиться, что падают**

Run: `go test ./internal/store/ -run 'PointByPR|PointPRState|ProjectThreads|ThreadsMeta' -v`
Expected: FAIL (compile error — методов нет)

- [ ] **Step 3: Миграция**

В `internal/store/store.go`, в слайс `migrations` после блока `thread_notes`:

```go
		`CREATE TABLE IF NOT EXISTS threads_meta (
			key   TEXT PRIMARY KEY,
			value TEXT NOT NULL
		)`,
```

- [ ] **Step 4: Store-методы**

В конец `internal/store/threads.go`:

```go
// GetPointByPR находит точку по паре repo+pr_number (nil = нет такой).
func (s *Store) GetPointByPR(repo string, prNumber int64) (*ThreadPoint, error) {
	p, err := scanPoint(s.db.QueryRow(
		`SELECT `+pointCols+` FROM thread_points WHERE repo = ? AND pr_number = ?`, repo, prNumber))
	if errors.Is(err, sql.ErrNoRows) {
		return nil, nil
	}
	if err != nil {
		return nil, fmt.Errorf("get point by pr: %w", err)
	}
	return p, nil
}

// UpdatePointPRState обновляет только жизненный цикл PR (state/date);
// title/summary/position — за Alex'ом, синк их не трогает.
func (s *Store) UpdatePointPRState(id, prState, eventDate string) error {
	res, err := s.db.Exec(`UPDATE thread_points SET pr_state = ?, event_date = ? WHERE id = ?`,
		nullStr(prState), nullStr(eventDate), id)
	if err != nil {
		return fmt.Errorf("update point pr state: %w", err)
	}
	if n, _ := res.RowsAffected(); n == 0 {
		return fmt.Errorf("update point pr state: point %s: %w", id, ErrNotFound)
	}
	return nil
}

// ListProjectThreads возвращает нити одного проекта.
func (s *Store) ListProjectThreads(projectKey string) ([]Thread, error) {
	rows, err := s.db.Query(`SELECT `+threadCols+` FROM threads WHERE project_key = ? ORDER BY created_at`,
		projectKey)
	if err != nil {
		return nil, fmt.Errorf("list project threads: %w", err)
	}
	defer func() { _ = rows.Close() }()
	var out []Thread
	for rows.Next() {
		t, err := scanThread(rows)
		if err != nil {
			return nil, fmt.Errorf("scan thread: %w", err)
		}
		out = append(out, *t)
	}
	return out, rows.Err()
}

// SetThreadsMeta / GetThreadsMeta — KV для служебного состояния синка
// (например, timestamp последнего успешного прохода).
func (s *Store) SetThreadsMeta(key, value string) error {
	_, err := s.db.Exec(`INSERT INTO threads_meta (key, value) VALUES (?, ?)
		ON CONFLICT(key) DO UPDATE SET value = excluded.value`, key, value)
	if err != nil {
		return fmt.Errorf("set threads meta: %w", err)
	}
	return nil
}

func (s *Store) GetThreadsMeta(key string) (string, error) {
	var v string
	err := s.db.QueryRow(`SELECT value FROM threads_meta WHERE key = ?`, key).Scan(&v)
	if errors.Is(err, sql.ErrNoRows) {
		return "", nil
	}
	if err != nil {
		return "", fmt.Errorf("get threads meta: %w", err)
	}
	return v, nil
}
```

- [ ] **Step 5: Тесты зелёные**

Run: `go test ./internal/store/ -v`
Expected: PASS

- [ ] **Step 6: Commit**

```powershell
git add internal/store/store.go internal/store/threads.go internal/store/threads_test.go
git commit -m "feat(store): threads sync surface - point lookup by PR, state update, meta KV"
```

---

### Task 4: Пакет `internal/threads` — DTO `PR` и эвристика привязки

**Files:**
- Create: `internal/threads/pr.go`
- Create: `internal/threads/match.go`
- Test: `internal/threads/match_test.go`

- [ ] **Step 1: Падающие тесты**

`internal/threads/match_test.go`:

```go
package threads

import (
	"testing"

	"github.com/mtzanidakis/praktor/internal/store"
)

func TestSlugify(t *testing.T) {
	cases := map[string]string{
		"Feature: Idea Threads!": "feature-idea-threads",
		"Нити идей":              "нити-идей",
		"  UX__redesign 2 ":      "ux-redesign-2",
		"---":                    "",
	}
	for in, want := range cases {
		if got := slugify(in); got != want {
			t.Errorf("slugify(%q) = %q, want %q", in, got, want)
		}
	}
}

func TestPRStateAndEventDate(t *testing.T) {
	merged := PR{State: "closed", MergedAt: "2026-07-17T10:00:00Z", ClosedAt: "2026-07-17T10:00:00Z", CreatedAt: "2026-07-16T09:00:00Z"}
	if merged.PRState() != "merged" || merged.EventDate() != "2026-07-17T10:00:00Z" {
		t.Errorf("merged: %s / %s", merged.PRState(), merged.EventDate())
	}
	closed := PR{State: "closed", ClosedAt: "2026-07-17T11:00:00Z", CreatedAt: "2026-07-16T09:00:00Z"}
	if closed.PRState() != "closed" || closed.EventDate() != "2026-07-17T11:00:00Z" {
		t.Errorf("closed: %s / %s", closed.PRState(), closed.EventDate())
	}
	open := PR{State: "open", CreatedAt: "2026-07-16T09:00:00Z"}
	if open.PRState() != "open" || open.EventDate() != "2026-07-16T09:00:00Z" {
		t.Errorf("open: %s / %s", open.PRState(), open.EventDate())
	}
}

func TestMatchThread(t *testing.T) {
	ths := []store.Thread{
		{ID: "t1", Title: "Idea Threads", Status: "active"},
		{ID: "t2", Title: "UI", Status: "active"},              // слаг короче 4 — не матчится
		{ID: "t3", Title: "Idea Threads Map", Status: "done"},  // не active — не матчится
		{ID: "t4", Title: "Idea Threads Sync", Status: "active"},
	}
	// матч по ветке; самый длинный слаг побеждает (t4, не t1)
	if got := MatchThread(ths, "feature/idea-threads-sync-2", "chore"); got != "t4" {
		t.Errorf("branch match = %q, want t4", got)
	}
	// матч по заголовку PR
	if got := MatchThread(ths, "fix/misc", "feat: Idea Threads store layer"); got != "t1" {
		t.Errorf("title match = %q, want t1", got)
	}
	// короткий слаг не матчится, даже если встречается
	if got := MatchThread(ths, "feature/ui-polish", "polish UI"); got != "" {
		t.Errorf("short slug = %q, want empty", got)
	}
	// завершённая нить не матчится
	if got := MatchThread([]store.Thread{ths[2]}, "feature/idea-threads-map", "x"); got != "" {
		t.Errorf("done thread = %q, want empty", got)
	}
	// промах
	if got := MatchThread(ths, "chore/deps", "bump deps"); got != "" {
		t.Errorf("miss = %q, want empty", got)
	}
}
```

- [ ] **Step 2: Убедиться, что падают**

Run: `go test ./internal/threads/ -v`
Expected: FAIL (compile error — пакета нет)

- [ ] **Step 3: `pr.go`**

```go
// Package threads реализует синк «нитей идей» с GitHub: обновление статусов
// PR-точек и эвристическую привязку новых PR к нитям (через входящие).
// См. _specs/2026-07-17-praktor-idea-threads-design.md §2.
package threads

// PR — один pull request из GitHub (state=all).
type PR struct {
	Number    int64
	Title     string
	URL       string
	State     string // open|closed
	MergedAt  string // RFC3339; "" = не влит
	ClosedAt  string
	CreatedAt string
	HeadRef   string // имя ветки
}

// PRState сводит состояние GitHub к pr_state точки: merged|open|closed.
func (p PR) PRState() string {
	if p.MergedAt != "" {
		return "merged"
	}
	if p.State == "closed" {
		return "closed"
	}
	return "open"
}

// EventDate — дата для оси карты: merged_at / closed_at / created_at.
func (p PR) EventDate() string {
	if p.MergedAt != "" {
		return p.MergedAt
	}
	if p.ClosedAt != "" {
		return p.ClosedAt
	}
	return p.CreatedAt
}
```

- [ ] **Step 4: `match.go`**

```go
package threads

import (
	"strings"

	"github.com/mtzanidakis/praktor/internal/store"
)

// slugify нормализует строку в слаг: нижний регистр, последовательности
// не-букв/цифр → одиночный дефис. Кириллица сохраняется.
func slugify(s string) string {
	var b strings.Builder
	prevDash := true // подавить ведущий дефис
	for _, r := range strings.ToLower(s) {
		switch {
		case r >= 'a' && r <= 'z', r >= '0' && r <= '9', r >= 'а' && r <= 'я', r == 'ё':
			b.WriteRune(r)
			prevDash = false
		default:
			if !prevDash {
				b.WriteByte('-')
				prevDash = true
			}
		}
	}
	return strings.TrimSuffix(b.String(), "-")
}

// MatchThread ищет слаг заголовка активной нити в имени ветки и заголовке PR.
// При нескольких попаданиях побеждает самый длинный слаг. Слаги короче
// 4 байт не матчатся — слишком много ложных попаданий. "" = промах (входящие).
func MatchThread(threads []store.Thread, branch, prTitle string) string {
	branchSlug := slugify(branch)
	titleSlug := slugify(prTitle)
	bestID, bestLen := "", 0
	for _, t := range threads {
		if t.Status != "active" {
			continue
		}
		slug := slugify(t.Title)
		if len(slug) < 4 || len(slug) <= bestLen {
			continue
		}
		if strings.Contains(branchSlug, slug) || strings.Contains(titleSlug, slug) {
			bestID, bestLen = t.ID, len(slug)
		}
	}
	return bestID
}
```

- [ ] **Step 5: Тесты зелёные**

Run: `go test ./internal/threads/ -v`
Expected: PASS

- [ ] **Step 6: Commit**

```powershell
git add internal/threads/
git commit -m "feat(threads): PR DTO and thread-matching heuristic"
```

---

### Task 5: `GitHubClient.ListPRs` — все PR с пагинацией

**Files:**
- Modify: `internal/web/github.go` (после `OpenPRs`, ~строка 204)
- Test: `internal/web/github_test.go`

- [ ] **Step 1: Падающие тесты**

В конец `internal/web/github_test.go` (импорты файла уже содержат httptest/json; добавить `"fmt"`, `"strings"` и `"github.com/mtzanidakis/praktor/internal/threads"` при необходимости):

```go
func TestListPRsMapsFields(t *testing.T) {
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if !strings.HasPrefix(r.URL.Path, "/repos/o/r/pulls") {
			t.Errorf("path = %s", r.URL.Path)
		}
		if r.URL.Query().Get("state") != "all" {
			t.Errorf("state = %s, want all", r.URL.Query().Get("state"))
		}
		_, _ = w.Write([]byte(`[
			{"number":27,"title":"feat: threads","html_url":"http://x/27","state":"closed",
			 "merged_at":"2026-07-17T10:00:00Z","closed_at":"2026-07-17T10:00:00Z",
			 "created_at":"2026-07-16T09:00:00Z","head":{"ref":"feature/idea-threads"}},
			{"number":28,"title":"wip","html_url":"http://x/28","state":"open",
			 "merged_at":null,"closed_at":null,
			 "created_at":"2026-07-17T09:00:00Z","head":{"ref":"fix/misc"}}
		]`))
	}))
	defer srv.Close()

	c := &GitHubClient{BaseURL: srv.URL}
	prs, err := c.ListPRs(context.Background(), "o/r")
	if err != nil || len(prs) != 2 {
		t.Fatalf("list = %v, %v", prs, err)
	}
	if prs[0].Number != 27 || prs[0].HeadRef != "feature/idea-threads" || prs[0].PRState() != "merged" {
		t.Errorf("pr27 = %+v", prs[0])
	}
	if prs[1].PRState() != "open" || prs[1].EventDate() != "2026-07-17T09:00:00Z" {
		t.Errorf("pr28 = %+v", prs[1])
	}
}

func TestListPRsPagination(t *testing.T) {
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		page := r.URL.Query().Get("page")
		if page == "1" {
			// ровно 100 элементов → клиент должен запросить страницу 2
			items := make([]string, 100)
			for i := range items {
				items[i] = fmt.Sprintf(`{"number":%d,"title":"t","html_url":"u","state":"open","created_at":"2026-01-01T00:00:00Z","head":{"ref":"b"}}`, i+1)
			}
			_, _ = w.Write([]byte("[" + strings.Join(items, ",") + "]"))
			return
		}
		_, _ = w.Write([]byte(`[{"number":101,"title":"t","html_url":"u","state":"open","created_at":"2026-01-01T00:00:00Z","head":{"ref":"b"}}]`))
	}))
	defer srv.Close()

	c := &GitHubClient{BaseURL: srv.URL}
	prs, err := c.ListPRs(context.Background(), "o/r")
	if err != nil || len(prs) != 101 {
		t.Fatalf("len = %d, %v; want 101", len(prs), err)
	}
}
```

- [ ] **Step 2: Убедиться, что падают**

Run: `go test ./internal/web/ -run ListPRs -v`
Expected: FAIL (compile error — метода нет)

- [ ] **Step 3: Реализация**

В `internal/web/github.go` после `OpenPRs` (импортировать `"github.com/mtzanidakis/praktor/internal/threads"`):

```go
// ListPRs возвращает все pull requests (state=all) репозитория owner/name.
// Пагинация: до 10 страниц по 100 — с запасом для наших репо; DTO — в
// пакете-потребителе (как SearchRepos → radar.RadarRepo).
func (c *GitHubClient) ListPRs(ctx context.Context, repo string) ([]threads.PR, error) {
	var out []threads.PR
	for page := 1; page <= 10; page++ {
		var raw []struct {
			Number    int64  `json:"number"`
			Title     string `json:"title"`
			HTMLURL   string `json:"html_url"`
			State     string `json:"state"`
			MergedAt  string `json:"merged_at"`
			ClosedAt  string `json:"closed_at"`
			CreatedAt string `json:"created_at"`
			Head      struct {
				Ref string `json:"ref"`
			} `json:"head"`
		}
		path := fmt.Sprintf("/repos/%s/pulls?state=all&per_page=100&page=%d", repo, page)
		if err := c.get(ctx, path, &raw); err != nil {
			return nil, err
		}
		for _, p := range raw {
			out = append(out, threads.PR{Number: p.Number, Title: p.Title, URL: p.HTMLURL,
				State: p.State, MergedAt: p.MergedAt, ClosedAt: p.ClosedAt,
				CreatedAt: p.CreatedAt, HeadRef: p.Head.Ref})
		}
		if len(raw) < 100 {
			break
		}
	}
	return out, nil
}
```

(JSON `null` в `merged_at`/`closed_at` декодируется в пустую строку — zero value сохраняется.)

- [ ] **Step 4: Тесты зелёные**

Run: `go test ./internal/web/ -run ListPRs -v`
Expected: PASS

- [ ] **Step 5: Commit**

```powershell
git add internal/web/github.go internal/web/github_test.go
git commit -m "feat(web): GitHubClient.ListPRs - all PRs with pagination"
```

---

### Task 6: `Syncer` — периодический и разовый синк

**Files:**
- Create: `internal/threads/sync.go`
- Test: `internal/threads/sync_test.go`

- [ ] **Step 1: Падающие тесты**

`internal/threads/sync_test.go`:

```go
package threads

import (
	"context"
	"errors"
	"path/filepath"
	"testing"

	"github.com/mtzanidakis/praktor/internal/store"
)

func newTestStore(t *testing.T) *store.Store {
	t.Helper()
	s, err := store.New(filepath.Join(t.TempDir(), "test.db"))
	if err != nil {
		t.Fatalf("store: %v", err)
	}
	t.Cleanup(func() { _ = s.Close() })
	return s
}

type fakeLister struct {
	prs  map[string][]PR
	errs map[string]error
}

func (f *fakeLister) ListPRs(_ context.Context, repo string) ([]PR, error) {
	if err := f.errs[repo]; err != nil {
		return nil, err
	}
	return f.prs[repo], nil
}

func TestSyncCreatesInboxAndSuggestion(t *testing.T) {
	st := newTestStore(t)
	_ = st.CreateThread(store.Thread{ID: "t1", ProjectKey: "praktor", Title: "Idea Threads", Status: "active"})
	lister := &fakeLister{prs: map[string][]PR{"Meta-Psy/praktor": {
		{Number: 30, Title: "feat: idea threads sync", HeadRef: "feature/idea-threads-2",
			URL: "http://x/30", State: "open", CreatedAt: "2026-07-17T09:00:00Z"},
		{Number: 31, Title: "chore: deps", HeadRef: "chore/deps",
			URL: "http://x/31", State: "closed", MergedAt: "2026-07-01T00:00:00Z"},
	}}}
	sy := NewSyncer(lister, st, map[string]string{"praktor": "Meta-Psy/praktor"}, 0, nil)

	stats, err := sy.SyncOnce(context.Background())
	if err != nil || stats.Added != 2 || stats.Updated != 0 {
		t.Fatalf("stats = %+v, %v", stats, err)
	}
	// эвристика попала → предложение с thread_id, confirmed=0
	p30, _ := st.GetPointByPR("Meta-Psy/praktor", 30)
	if p30 == nil || p30.ThreadID != "t1" || p30.Confirmed || p30.Kind != "pr" || p30.PRState != "open" {
		t.Errorf("p30 = %+v", p30)
	}
	// промах → входящие без нити
	p31, _ := st.GetPointByPR("Meta-Psy/praktor", 31)
	if p31 == nil || p31.ThreadID != "" || p31.Confirmed || p31.PRState != "merged" {
		t.Errorf("p31 = %+v", p31)
	}
	inbox, _ := st.ListInboxPoints()
	if len(inbox) != 2 {
		t.Errorf("inbox = %d, want 2", len(inbox))
	}
}

func TestSyncUpdatesExistingAndIdempotent(t *testing.T) {
	st := newTestStore(t)
	_ = st.CreatePoint(store.ThreadPoint{ID: "p1", Kind: "pr", Title: "x",
		Repo: "o/r", PRNumber: 5, PRState: "open", Confirmed: true})
	lister := &fakeLister{prs: map[string][]PR{"o/r": {
		{Number: 5, Title: "x", State: "closed", MergedAt: "2026-07-17T10:00:00Z"},
	}}}
	var published int
	sy := NewSyncer(lister, st, map[string]string{"praktor": "o/r"}, 0, func() { published++ })

	stats, err := sy.SyncOnce(context.Background())
	if err != nil || stats.Updated != 1 || stats.Added != 0 {
		t.Fatalf("first = %+v, %v", stats, err)
	}
	got, _ := st.GetPoint("p1")
	if got.PRState != "merged" || got.EventDate != "2026-07-17T10:00:00Z" || !got.Confirmed {
		t.Errorf("after sync = %+v", got)
	}
	if published != 1 {
		t.Errorf("published = %d, want 1", published)
	}
	// повторный проход — ничего не меняет и не шумит событиями
	stats2, err := sy.SyncOnce(context.Background())
	if err != nil || stats2.Added+stats2.Updated != 0 || published != 1 {
		t.Fatalf("second = %+v, %v, published=%d", stats2, err, published)
	}
	// meta проставлена
	if v, _ := st.GetThreadsMeta("last_sync_success"); v == "" {
		t.Error("last_sync_success not set")
	}
}

func TestSyncPartialFailure(t *testing.T) {
	st := newTestStore(t)
	lister := &fakeLister{
		prs:  map[string][]PR{"o/good": {{Number: 1, Title: "t", State: "open", CreatedAt: "2026-01-01T00:00:00Z"}}},
		errs: map[string]error{"o/bad": errors.New("boom")},
	}
	sy := NewSyncer(lister, st, map[string]string{"a": "o/good", "b": "o/bad"}, 0, nil)

	stats, err := sy.SyncOnce(context.Background())
	if err != nil {
		t.Fatalf("partial failure must not be an error: %v", err)
	}
	if stats.Added != 1 || len(stats.Errors) != 1 {
		t.Fatalf("stats = %+v", stats)
	}
	// при частичном сбое timestamp успеха не обновляется
	if v, _ := st.GetThreadsMeta("last_sync_success"); v != "" {
		t.Errorf("meta = %q, want empty", v)
	}
	if s := sy.Status(); s.LastError == "" {
		t.Error("Status().LastError empty")
	}
}

func TestSyncAllReposFailed(t *testing.T) {
	st := newTestStore(t)
	lister := &fakeLister{errs: map[string]error{"o/bad": errors.New("boom")}}
	sy := NewSyncer(lister, st, map[string]string{"a": "o/bad"}, 0, nil)
	if _, err := sy.SyncOnce(context.Background()); err == nil {
		t.Fatal("want error when all repos fail")
	}
}
```

- [ ] **Step 2: Убедиться, что падают**

Run: `go test ./internal/threads/ -v`
Expected: FAIL (compile error — `NewSyncer` нет)

- [ ] **Step 3: `sync.go`**

```go
package threads

import (
	"context"
	"fmt"
	"log/slog"
	"strings"
	"sync"
	"time"

	"github.com/google/uuid"
	"github.com/mtzanidakis/praktor/internal/store"
)

const metaLastSync = "last_sync_success"

// PRLister — читающая поверхность GitHub (web.GitHubClient в проде).
type PRLister interface {
	ListPRs(ctx context.Context, repo string) ([]PR, error)
}

// Stats — итог одного прохода синка.
type Stats struct {
	Added   int      `json:"added"`
	Updated int      `json:"updated"`
	Errors  []string `json:"errors,omitempty"` // "repo: err" по упавшим репо
}

// Status — состояние синка для UI-бейджа «синк устарел».
type Status struct {
	LastSuccess string `json:"last_success,omitempty"` // RFC3339; "" = ещё не было
	LastError   string `json:"last_error,omitempty"`
}

// Syncer периодически подтягивает PR всех проектных репо в точки нитей.
type Syncer struct {
	lister   PRLister
	store    *store.Store
	projects map[string]string // project_key → owner/name
	interval time.Duration
	publish  func() // уведомление thread_updated после изменений; nil = без событий
	now      func() time.Time

	mu        sync.Mutex
	lastError string
}

// NewSyncer собирает Syncer. interval <= 0 → 10 минут.
func NewSyncer(l PRLister, st *store.Store, projects map[string]string, interval time.Duration, publish func()) *Syncer {
	if interval <= 0 {
		interval = 10 * time.Minute
	}
	return &Syncer{lister: l, store: st, projects: projects, interval: interval, publish: publish}
}

func (s *Syncer) clock() time.Time {
	if s.now != nil {
		return s.now()
	}
	return time.Now()
}

// Run тикает каждые interval до отмены ctx; первый проход — сразу.
func (s *Syncer) Run(ctx context.Context) {
	if _, err := s.SyncOnce(ctx); err != nil {
		slog.Error("threads sync failed", "error", err)
	}
	ticker := time.NewTicker(s.interval)
	defer ticker.Stop()
	for {
		select {
		case <-ctx.Done():
			return
		case <-ticker.C:
			if _, err := s.SyncOnce(ctx); err != nil {
				slog.Error("threads sync failed", "error", err)
			}
		}
	}
}

// SyncOnce обходит все репо. Ошибка — только если упали все; частичные
// сбои копятся в Stats.Errors (деградация как в F.2), timestamp успеха
// обновляется только при чистом проходе.
func (s *Syncer) SyncOnce(ctx context.Context) (Stats, error) {
	var st Stats
	for key, repo := range s.projects {
		prs, err := s.lister.ListPRs(ctx, repo)
		if err != nil {
			st.Errors = append(st.Errors, fmt.Sprintf("%s: %v", repo, err))
			continue
		}
		added, updated, err := s.syncRepo(key, repo, prs)
		st.Added += added
		st.Updated += updated
		if err != nil {
			st.Errors = append(st.Errors, fmt.Sprintf("%s: %v", repo, err))
		}
	}

	s.mu.Lock()
	s.lastError = strings.Join(st.Errors, "; ")
	s.mu.Unlock()

	if len(s.projects) > 0 && len(st.Errors) == len(s.projects) {
		return st, fmt.Errorf("threads sync: all repos failed: %s", strings.Join(st.Errors, "; "))
	}
	if len(st.Errors) == 0 {
		stamp := s.clock().UTC().Format(time.RFC3339)
		if err := s.store.SetThreadsMeta(metaLastSync, stamp); err != nil {
			slog.Warn("threads sync: save meta failed", "error", err)
		}
	}
	if st.Added+st.Updated > 0 && s.publish != nil {
		s.publish()
	}
	return st, nil
}

// syncRepo сверяет PR одного репо с точками: существующая точка — освежить
// pr_state/event_date; новая — создать предложение (confirmed=0) с нитью от
// эвристики или без (входящие).
func (s *Syncer) syncRepo(projectKey, repo string, prs []PR) (added, updated int, err error) {
	projectThreads, err := s.store.ListProjectThreads(projectKey)
	if err != nil {
		return 0, 0, err
	}
	for _, pr := range prs {
		existing, err := s.store.GetPointByPR(repo, pr.Number)
		if err != nil {
			return added, updated, err
		}
		if existing != nil {
			state, date := pr.PRState(), pr.EventDate()
			if existing.PRState == state && existing.EventDate == date {
				continue
			}
			if err := s.store.UpdatePointPRState(existing.ID, state, date); err != nil {
				return added, updated, err
			}
			updated++
			continue
		}
		p := store.ThreadPoint{
			ID:       uuid.New().String(),
			ThreadID: MatchThread(projectThreads, pr.HeadRef, pr.Title),
			Kind:     "pr",
			Title:    pr.Title,
			Repo:     repo,
			PRNumber: pr.Number,
			PRUrl:    pr.URL,
			PRState:  pr.PRState(),
			EventDate: pr.EventDate(),
			Confirmed: false,
		}
		if err := s.store.CreatePoint(p); err != nil {
			return added, updated, err
		}
		added++
	}
	return added, updated, nil
}

// Status возвращает состояние синка для бейджа в UI.
func (s *Syncer) Status() Status {
	last, _ := s.store.GetThreadsMeta(metaLastSync)
	s.mu.Lock()
	defer s.mu.Unlock()
	return Status{LastSuccess: last, LastError: s.lastError}
}
```

- [ ] **Step 4: Тесты зелёные**

Run: `go test ./internal/threads/ -v`
Expected: PASS

- [ ] **Step 5: Commit**

```powershell
git add internal/threads/sync.go internal/threads/sync_test.go
git commit -m "feat(threads): GitHub PR syncer with matching heuristic and inbox"
```

---

### Task 7: Web — ручной синк, статус в map-ответе

**Files:**
- Modify: `internal/web/server.go` (поле + интерфейс + сеттер, рядом с полем `intake` ~строка 83)
- Modify: `internal/web/api_threads.go`
- Modify: `internal/web/api.go` (маршруты threads, ~строка 96)
- Test: `internal/web/api_threads_test.go`

- [ ] **Step 1: Падающие тесты**

В `internal/web/api_threads_test.go` (добавить импорты `"context"` и `"github.com/mtzanidakis/praktor/internal/threads"`):

```go
type fakeThreadSyncer struct {
	stats  threads.Stats
	err    error
	status threads.Status
}

func (f *fakeThreadSyncer) SyncOnce(context.Context) (threads.Stats, error) { return f.stats, f.err }
func (f *fakeThreadSyncer) Status() threads.Status                          { return f.status }

func TestThreadsSyncHandler(t *testing.T) {
	st := newTestStoreForWeb(t)
	srv := &Server{store: st, threadSync: &fakeThreadSyncer{
		stats:  threads.Stats{Added: 2, Updated: 1},
		status: threads.Status{LastSuccess: "2026-07-17T10:00:00Z"},
	}}
	req := httptest.NewRequest(http.MethodPost, "/api/threads/sync", nil)
	rec := httptest.NewRecorder()
	srv.handleThreadsSync(rec, req)
	if rec.Code != http.StatusOK {
		t.Fatalf("status = %d, body=%s", rec.Code, rec.Body.String())
	}
	var resp struct {
		Stats  threads.Stats  `json:"stats"`
		Status threads.Status `json:"status"`
	}
	if err := json.Unmarshal(rec.Body.Bytes(), &resp); err != nil {
		t.Fatalf("decode: %v", err)
	}
	if resp.Stats.Added != 2 || resp.Status.LastSuccess == "" {
		t.Errorf("resp = %+v", resp)
	}
}

func TestThreadsSyncUnconfigured503(t *testing.T) {
	srv := &Server{store: newTestStoreForWeb(t)}
	req := httptest.NewRequest(http.MethodPost, "/api/threads/sync", nil)
	rec := httptest.NewRecorder()
	srv.handleThreadsSync(rec, req)
	if rec.Code != http.StatusServiceUnavailable {
		t.Fatalf("status = %d, want 503", rec.Code)
	}
}

func TestThreadsMapIncludesSyncStatus(t *testing.T) {
	st := newTestStoreForWeb(t)
	srv := &Server{store: st, threadSync: &fakeThreadSyncer{
		status: threads.Status{LastSuccess: "2026-07-17T10:00:00Z"},
	}}
	req := httptest.NewRequest(http.MethodGet, "/api/threads/map", nil)
	rec := httptest.NewRecorder()
	srv.handleThreadsMap(rec, req)
	var resp threadsMapResponse
	if err := json.Unmarshal(rec.Body.Bytes(), &resp); err != nil {
		t.Fatalf("decode: %v", err)
	}
	if resp.Sync == nil || resp.Sync.LastSuccess != "2026-07-17T10:00:00Z" {
		t.Errorf("sync = %+v", resp.Sync)
	}
}
```

- [ ] **Step 2: Убедиться, что падают**

Run: `go test ./internal/web/ -run ThreadsSync -v`
Expected: FAIL (compile error)

- [ ] **Step 3: Server — интерфейс и сеттер**

В `internal/web/server.go` (импортировать `"github.com/mtzanidakis/praktor/internal/threads"`), рядом с `ghWriter`:

```go
// threadSyncer — поверхность синка «нитей идей» (фаза 2; mockable в тестах).
type threadSyncer interface {
	SyncOnce(ctx context.Context) (threads.Stats, error)
	Status() threads.Status
}
```

В struct `Server` после `radarFreshnessDays`:

```go
	threadSync threadSyncer // синк нитей с GitHub; nil = не сконфигурирован
```

После `NewServer`:

```go
// SetThreadSync подключает фоновый синк нитей (вызывается из main при
// непустом projects; nil оставляет ручной синк отключённым).
func (s *Server) SetThreadSync(ts threadSyncer) { s.threadSync = ts }
```

- [ ] **Step 4: Обработчик и map-ответ**

В `internal/web/api_threads.go` — в `threadsMapResponse` добавить поле:

```go
type threadsMapResponse struct {
	Threads []threadAPI     `json:"threads"`
	Points  []pointAPI      `json:"points"`
	Ideas   []ideaAPI       `json:"ideas"`
	Sync    *threads.Status `json:"sync,omitempty"`
}
```

В `handleThreadsMap` перед `jsonResponse(w, resp)`:

```go
	if s.threadSync != nil {
		st := s.threadSync.Status()
		resp.Sync = &st
	}
```

Новый обработчик (импорты `"context"`, `"github.com/mtzanidakis/praktor/internal/threads"`):

```go
// handleThreadsSync is POST /api/threads/sync — ручной запуск синка из UI.
func (s *Server) handleThreadsSync(w http.ResponseWriter, r *http.Request) {
	if s.threadSync == nil {
		jsonError(w, "threads sync not configured", http.StatusServiceUnavailable)
		return
	}
	ctx, cancel := context.WithTimeout(r.Context(), 30*time.Second)
	defer cancel()
	stats, err := s.threadSync.SyncOnce(ctx)
	if err != nil {
		jsonError(w, err.Error(), http.StatusBadGateway)
		return
	}
	jsonResponse(w, map[string]any{"stats": stats, "status": s.threadSync.Status()})
}
```

В `internal/web/api.go`, в блок threads-маршрутов:

```go
	mux.HandleFunc("POST /api/threads/sync", s.handleThreadsSync)
```

- [ ] **Step 5: Тесты зелёные**

Run: `go test ./internal/web/ -v`
Expected: PASS

- [ ] **Step 6: Commit**

```powershell
git add internal/web/server.go internal/web/api_threads.go internal/web/api.go internal/web/api_threads_test.go
git commit -m "feat(web): manual threads sync endpoint + sync status in map"
```

---

### Task 8: WS-событие `thread_updated` из CRUD-обработчиков

**Files:**
- Modify: `internal/web/api_threads.go` (все мутирующие обработчики)
- Test: `internal/web/api_threads_test.go`

Синк шлёт событие через NATS (Task 9); правки из UI должны давать тот же сигнал — фронт дебаунс-рефетчит карту по любому `thread_updated`.

- [ ] **Step 1: Тест nil-безопасности и доставки**

```go
func TestNotifyThreadsChanged(t *testing.T) {
	srv := &Server{} // hub нет — не должно паниковать (все handler-тесты так живут)
	srv.notifyThreadsChanged()

	srv.hub = NewHub()
	srv.notifyThreadsChanged() // событие уходит в буферизованный канал
	select {
	case ev := <-srv.hub.broadcast:
		if ev.Type != "thread_updated" {
			t.Errorf("type = %s", ev.Type)
		}
	default:
		t.Error("no event in hub channel")
	}
}
```

- [ ] **Step 2: Убедиться, что падает**

Run: `go test ./internal/web/ -run NotifyThreadsChanged -v`
Expected: FAIL (compile error — метода нет)

- [ ] **Step 3: Реализация**

В `internal/web/api_threads.go`:

```go
// notifyThreadsChanged шлёт thread_updated в WebSocket после CRUD-правок
// нитей/точек/идей. hub == nil в handler-тестах — молча пропускаем.
func (s *Server) notifyThreadsChanged() {
	if s.hub == nil {
		return
	}
	s.hub.Broadcast(Event{Type: "thread_updated"})
}
```

Вставить `s.notifyThreadsChanged()` сразу перед финальным `jsonResponse(...)` успешного пути в: `createThread`, `updateThread`, `deleteThread`, `createPlannedPoint`, `updatePoint`, `deletePoint`, `confirmPoint`, `createThreadNote`, `createIdea`, `updateIdea`, `deleteIdea` (11 обработчиков).

- [ ] **Step 4: Тесты зелёные**

Run: `go test ./internal/web/ -v`
Expected: PASS (существующие handler-тесты без hub не падают благодаря nil-guard)

- [ ] **Step 5: Commit**

```powershell
git add internal/web/api_threads.go internal/web/api_threads_test.go
git commit -m "feat(web): broadcast thread_updated on threads CRUD"
```

---

### Task 9: Конфиг, NATS-топик, сборка в main.go

**Files:**
- Modify: `internal/config/config.go`
- Modify: `internal/natsbus/topics.go` (const-блок ~строка 60)
- Modify: `cmd/praktor/main.go` (после блока intel ~строка 157 и блок Web UI ~строка 205)
- Modify: `config/praktor.example.yaml`

- [ ] **Step 1: Конфиг**

В `internal/config/config.go` — поле в `Config` (после `Projects`):

```go
	Threads   ThreadsConfig                `yaml:"threads"`
```

Тип (рядом с `RadarConfig`):

```go
// ThreadsConfig настраивает синк «нитей идей» с GitHub (активен при
// непустом projects).
type ThreadsConfig struct {
	SyncInterval time.Duration `yaml:"sync_interval"` // 0 → 10m
}
```

- [ ] **Step 2: NATS-топик**

В `internal/natsbus/topics.go`, в const-блок событий:

```go
	TopicEventsThreads       = "events.threads"
```

- [ ] **Step 3: Wiring в main.go**

Импортировать `"github.com/mtzanidakis/praktor/internal/threads"`. После блока intel (~строка 157):

```go
	// «Нити идей»: синк PR с GitHub (фаза 2) — стартовый гейт, без hot reload.
	var thSync *threads.Syncer
	if len(cfg.Projects) > 0 {
		repos := make(map[string]string, len(cfg.Projects))
		for name, def := range cfg.Projects {
			if def.Repo != "" {
				repos[name] = def.Repo
			}
		}
		publish := func() {}
		if evClient, err := natsbus.NewClient(bus); err != nil {
			slog.Warn("threads sync events disabled: nats client", "error", err)
		} else {
			publish = func() {
				_ = evClient.PublishJSON(natsbus.TopicEventsThreads, map[string]any{
					"type":    "thread_updated",
					"payload": map[string]string{"source": "sync"},
				})
			}
		}
		thSync = threads.NewSyncer(
			&web.GitHubClient{Token: os.Getenv("GITHUB_READ_TOKEN")},
			db, repos, cfg.Threads.SyncInterval, publish)
		go thSync.Run(ctx)
		slog.Info("threads sync started", "repos", len(repos), "interval", cfg.Threads.SyncInterval)
	}
```

В блоке Web UI связать с сервером:

```go
	if cfg.Web.Enabled {
		srv := web.NewServer(db, bus, orch, reg, rtr, swarmCoord, cfg.Web, v, version, cfg.Projects, cfg.Telegram, cfg.Speech)
		if thSync != nil {
			srv.SetThreadSync(thSync)
		}
		go func() {
			if err := srv.Start(ctx); err != nil {
				slog.Error("web server error", "error", err)
			}
		}()
	}
```

(Событие идёт в NATS `events.threads` → существующая подписка `events.>` в `Server.subscribeEvents` уже пробрасывает его в WebSocket как `{"type":"thread_updated",...}` — отдельного кода на приёме не нужно.)

- [ ] **Step 4: Пример конфига**

В `config/praktor.example.yaml` рядом с блоком `projects`/`radar`:

```yaml
# Синк «нитей идей» с GitHub (активен при непустом projects)
threads:
  sync_interval: 10m
```

- [ ] **Step 5: Компиляция и все тесты**

```powershell
$env:CGO_ENABLED = '0'
go build ./cmd/praktor
go build ./cmd/ptask
go vet ./...
go test ./internal/...
```
Expected: build OK, vet чисто, все тесты PASS

- [ ] **Step 6: Commit**

```powershell
git add internal/config/config.go internal/natsbus/topics.go cmd/praktor/main.go config/praktor.example.yaml
git commit -m "feat(gateway): wire threads syncer - config interval, NATS event, web setter"
```

---

### Task 10: Финальная верификация и PR

- [ ] **Step 1: Полный прогон** (verification-before-completion)

```powershell
$env:CGO_ENABLED = '0'
go test ./internal/... ./cmd/...
go vet ./...
go build ./cmd/praktor
```
Expected: всё зелёное. (`golangci-lint` на машине нет — vet как замена; lint догонит CI.)

- [ ] **Step 2: Самопроверка по спеке §2**

Чек-лист: обновление существующих точек ✓; эвристика слаг-в-ветке/заголовке ✓; промах → входящие ✓; `confirmed=0` всегда (ложных автопривязок нет) ✓; ручной синк из UI (API готов, кнопка — фаза 3) ✓; деградация при недоступном GitHub (частичные ошибки в `Stats.Errors`, timestamp успеха не двигается) ✓; WS `thread_updated` после синка и CRUD ✓; интервал в конфиге ✓; UNIQUE(repo, pr_number) защищает от дублей ✓.

- [ ] **Step 3: PR**

```powershell
git push -u origin feature/idea-threads-2
gh pr create --title "feat(threads): GitHub PR sync with inbox heuristic (phase 2)" --body "..."
```
Тело PR: суть фазы 2, ссылка на спеку, список маршрутов/событий, что отложено (UI — фаза 3). Merge — только Alex.

- [ ] **Step 4: Ручной синк на реальном репо** (после merge, на проде или локально с конфигом)

`POST /api/threads/sync` (Basic Auth) → в ответе `stats.added` ≈ числу PR по всем репо; `GET /api/threads/inbox` показывает исторические PR Meta-Psy/praktor как входящие. Это верификационный шаг спеки для фазы 2 — зафиксировать результат в memory.

---

## Заметки для исполнителя

- **Точки от синка не трогают ручные поля.** `UpdatePointPRState` меняет только `pr_state`/`event_date`; заголовок/summary/position точки — собственность Alex.
- **Кириллические заголовки нитей** почти никогда не совпадут с латинскими именами веток — это честный промах во входящие, не баг эвристики.
- **`threadsMapResponse.Sync` укажет `last_success: ""`** до первого чистого прохода — UI фазы 3 покажет «синк ещё не выполнялся».
- **Формат дат:** GitHub отдаёт RFC3339; храним как есть. Точки фазы 1, созданные руками с другим форматом даты, при первом синке получат RFC3339 (одноразовый «лишний» update — безвредно).
- Порядок задач важен: Task 4 (DTO `PR`) до Task 5 (`ListPRs` возвращает `[]threads.PR`).
