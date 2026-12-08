# Idea Threads Phase 1 (хранилище + API CRUD) — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Таблицы и Go-API для «нитей идей»: нити, точки (PR/planned), сквозные идеи, заметки — с полным CRUD через REST.

**Architecture:** Пять новых таблиц в SQLite Штаба (миграции в `internal/store/store.go`), store-модуль `internal/store/threads.go` по образцу `intel.go`, обработчики `internal/web/api_threads.go` по образцу `intel.go`/`api.go`, маршруты в `internal/web/api.go`. Спека: `_specs/2026-07-17-praktor-idea-threads-design.md`. WS-событие `thread_updated` и GitHub-синк — Фаза 2 (не здесь).

**Tech Stack:** Go 1.26, modernc.org/sqlite (pure Go), стандартный `net/http` mux с `{id}`-паттернами, `google/uuid`.

**Контекст для исполнителя (машина Alex, Windows):**
- `go.exe` НЕ в PATH — вызывать `"/c/Program Files/Go/bin/go"` (Git Bash) или `& "C:\Program Files\Go\bin\go.exe"` (PowerShell).
- Сборка/тесты только с `CGO_ENABLED=0`.
- golangci-lint на машине отсутствует — линт честно помечать непрогнанным.
- Коммитить ТОЛЬКО в ветку `feature/idea-threads`, НИКОГДА в `main`. PR создаёт контролёр в конце, merge — только Alex.
- Тестовые хелперы уже существуют: `newTestStore(t)` (пакет `store`), `newTestStoreForWeb(t)` (пакет `web`). Не создавать свои.
- Nullable-колонки сканировать через `sql.NullString`/`sql.NullInt64`, наружу отдавать плоские типы («пусто» = `""`/`0`).

---

### Task 0: Ветка

**Files:** нет (git)

- [ ] **Step 1: Создать ветку от свежего main**

```bash
git checkout main && git pull --ff-only origin main && git checkout -b feature/idea-threads
```

Expected: `Switched to a new branch 'feature/idea-threads'`.

---

### Task 1: Миграции таблиц

**Files:**
- Modify: `internal/store/store.go` (слайс `migrations` в `migrate()`, после `idx_intel_source_captured`)

- [ ] **Step 1: Дописать в конец слайса `migrations` пять таблиц и индексы**

```go
		`CREATE TABLE IF NOT EXISTS threads (
			id              TEXT PRIMARY KEY,
			project_key     TEXT NOT NULL,
			title           TEXT NOT NULL,
			summary         TEXT NOT NULL DEFAULT '',
			color           TEXT NOT NULL DEFAULT '',
			status          TEXT NOT NULL DEFAULT 'active',
			parent_point_id TEXT REFERENCES thread_points(id) ON DELETE SET NULL,
			created_at      DATETIME DEFAULT CURRENT_TIMESTAMP,
			ended_at        DATETIME
		)`,
		`CREATE INDEX IF NOT EXISTS idx_threads_project ON threads(project_key)`,
		`CREATE TABLE IF NOT EXISTS thread_points (
			id         TEXT PRIMARY KEY,
			thread_id  TEXT REFERENCES threads(id) ON DELETE CASCADE,
			kind       TEXT NOT NULL,
			title      TEXT NOT NULL,
			summary    TEXT NOT NULL DEFAULT '',
			repo       TEXT,
			pr_number  INTEGER,
			pr_url     TEXT,
			pr_state   TEXT,
			event_date DATETIME,
			position   INTEGER NOT NULL DEFAULT 0,
			confirmed  INTEGER NOT NULL DEFAULT 1,
			created_at DATETIME DEFAULT CURRENT_TIMESTAMP
		)`,
		`CREATE INDEX IF NOT EXISTS idx_thread_points_thread ON thread_points(thread_id, position)`,
		`CREATE UNIQUE INDEX IF NOT EXISTS idx_thread_points_pr
			ON thread_points(repo, pr_number) WHERE repo IS NOT NULL`,
		`CREATE TABLE IF NOT EXISTS ideas (
			id         TEXT PRIMARY KEY,
			title      TEXT NOT NULL,
			summary    TEXT NOT NULL DEFAULT '',
			status     TEXT NOT NULL DEFAULT 'active',
			created_at DATETIME DEFAULT CURRENT_TIMESTAMP
		)`,
		`CREATE TABLE IF NOT EXISTS idea_threads (
			idea_id   TEXT NOT NULL REFERENCES ideas(id) ON DELETE CASCADE,
			thread_id TEXT NOT NULL REFERENCES threads(id) ON DELETE CASCADE,
			PRIMARY KEY (idea_id, thread_id)
		)`,
		`CREATE TABLE IF NOT EXISTS thread_notes (
			id         TEXT PRIMARY KEY,
			thread_id  TEXT NOT NULL REFERENCES threads(id) ON DELETE CASCADE,
			body       TEXT NOT NULL,
			source     TEXT NOT NULL DEFAULT 'manual',
			created_at DATETIME DEFAULT CURRENT_TIMESTAMP
		)`,
```

- [ ] **Step 2: Прогнать тесты store (миграции гоняются в каждом `newTestStore`)**

Run: `CGO_ENABLED=0 "/c/Program Files/Go/bin/go" test ./internal/store/`
Expected: `ok` (существующие тесты зелёные — миграции применились без ошибок).

- [ ] **Step 3: Commit**

```bash
git add internal/store/store.go
git commit -m "feat(threads): add idea-threads tables (threads, points, ideas, notes)"
```

---

### Task 2: Store — нити (CRUD)

**Files:**
- Create: `internal/store/threads.go`
- Test: `internal/store/threads_test.go`

- [ ] **Step 1: Написать падающий тест**

`internal/store/threads_test.go`:

```go
package store

import "testing"

func mkThread(id, project, title string) Thread {
	return Thread{ID: id, ProjectKey: project, Title: title, Status: "active"}
}

func TestThreadCRUD(t *testing.T) {
	s := newTestStore(t)

	if err := s.CreateThread(mkThread("t1", "praktor", "Штаб UX")); err != nil {
		t.Fatalf("create: %v", err)
	}
	if err := s.CreateThread(mkThread("t2", "praktor", "Контроль проектов")); err != nil {
		t.Fatalf("create second: %v", err)
	}

	got, err := s.GetThread("t1")
	if err != nil || got == nil {
		t.Fatalf("get: %v, %+v", err, got)
	}
	if got.Title != "Штаб UX" || got.Status != "active" || got.CreatedAt == "" {
		t.Errorf("got = %+v", got)
	}
	if missing, err := s.GetThread("nope"); err != nil || missing != nil {
		t.Fatalf("get missing: %v, %+v", err, missing)
	}

	all, err := s.ListThreads()
	if err != nil || len(all) != 2 {
		t.Fatalf("list: %v, len=%d want 2", err, len(all))
	}

	got.Summary = "редизайн"
	got.Status = "done"
	got.EndedAt = "2026-07-08"
	if err := s.UpdateThread(*got); err != nil {
		t.Fatalf("update: %v", err)
	}
	got2, _ := s.GetThread("t1")
	if got2.Summary != "редизайн" || got2.Status != "done" || got2.EndedAt == "" {
		t.Errorf("after update = %+v", got2)
	}

	if err := s.DeleteThread("t1"); err != nil {
		t.Fatalf("delete: %v", err)
	}
	if gone, _ := s.GetThread("t1"); gone != nil {
		t.Errorf("still exists: %+v", gone)
	}
}

func TestThreadBranchParent(t *testing.T) {
	s := newTestStore(t)
	if err := s.CreateThread(mkThread("root", "praktor", "Ядро")); err != nil {
		t.Fatalf("create root: %v", err)
	}
	if err := s.CreatePoint(ThreadPoint{ID: "p1", ThreadID: "root", Kind: "pr",
		Title: "PR #3", Repo: "Meta-Psy/praktor", PRNumber: 3, PRState: "merged", Confirmed: true}); err != nil {
		t.Fatalf("create point: %v", err)
	}
	branch := mkThread("br", "praktor", "Штаб UX")
	branch.ParentPointID = "p1"
	if err := s.CreateThread(branch); err != nil {
		t.Fatalf("create branch: %v", err)
	}
	got, _ := s.GetThread("br")
	if got.ParentPointID != "p1" {
		t.Errorf("parent = %q, want p1", got.ParentPointID)
	}
	// удаление точки ветвления не убивает нить (ON DELETE SET NULL)
	if err := s.DeletePoint("p1"); err != nil {
		t.Fatalf("delete point: %v", err)
	}
	got2, _ := s.GetThread("br")
	if got2 == nil || got2.ParentPointID != "" {
		t.Errorf("after point delete = %+v, want parent=''", got2)
	}
}
```

- [ ] **Step 2: Убедиться, что тест падает компиляцией**

Run: `CGO_ENABLED=0 "/c/Program Files/Go/bin/go" test ./internal/store/ -run TestThread -v`
Expected: FAIL — `undefined: Thread` (и `ThreadPoint`/`CreatePoint` — реализуются в Task 3, для компиляции обоих тестов вместе Task 2 и Task 3 коммитятся после зелёного прогона Task 3; если исполняешь строго последовательно — временно заглуши `TestThreadBranchParent` через `t.Skip("Task 3")` и убери Skip в Task 3).

- [ ] **Step 3: Реализация**

`internal/store/threads.go`:

```go
package store

import (
	"database/sql"
	"errors"
	"fmt"
)

// Thread is one line of development inside a project («нить»).
type Thread struct {
	ID            string
	ProjectKey    string
	Title         string
	Summary       string
	Color         string
	Status        string // active|done|dropped
	ParentPointID string // "" = корневая нить
	CreatedAt     string
	EndedAt       string // "" = не завершена
}

func nullStr(s string) any {
	if s == "" {
		return nil
	}
	return s
}

func (s *Store) CreateThread(t Thread) error {
	_, err := s.db.Exec(`
		INSERT INTO threads (id, project_key, title, summary, color, status, parent_point_id, ended_at)
		VALUES (?, ?, ?, ?, ?, ?, ?, ?)`,
		t.ID, t.ProjectKey, t.Title, t.Summary, t.Color, t.Status,
		nullStr(t.ParentPointID), nullStr(t.EndedAt))
	if err != nil {
		return fmt.Errorf("create thread: %w", err)
	}
	return nil
}

func scanThread(row interface{ Scan(...any) error }) (*Thread, error) {
	var t Thread
	var parent, created, ended sql.NullString
	err := row.Scan(&t.ID, &t.ProjectKey, &t.Title, &t.Summary, &t.Color,
		&t.Status, &parent, &created, &ended)
	if err != nil {
		return nil, err
	}
	t.ParentPointID, t.CreatedAt, t.EndedAt = parent.String, created.String, ended.String
	return &t, nil
}

const threadCols = `id, project_key, title, summary, color, status, parent_point_id, created_at, ended_at`

func (s *Store) GetThread(id string) (*Thread, error) {
	t, err := scanThread(s.db.QueryRow(
		`SELECT `+threadCols+` FROM threads WHERE id = ?`, id))
	if errors.Is(err, sql.ErrNoRows) {
		return nil, nil
	}
	if err != nil {
		return nil, fmt.Errorf("get thread: %w", err)
	}
	return t, nil
}

func (s *Store) ListThreads() ([]Thread, error) {
	rows, err := s.db.Query(`SELECT ` + threadCols + ` FROM threads ORDER BY project_key, created_at`)
	if err != nil {
		return nil, fmt.Errorf("list threads: %w", err)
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

func (s *Store) UpdateThread(t Thread) error {
	_, err := s.db.Exec(`
		UPDATE threads SET title = ?, summary = ?, color = ?, status = ?, ended_at = ?
		WHERE id = ?`,
		t.Title, t.Summary, t.Color, t.Status, nullStr(t.EndedAt), t.ID)
	if err != nil {
		return fmt.Errorf("update thread: %w", err)
	}
	return nil
}

func (s *Store) DeleteThread(id string) error {
	_, err := s.db.Exec(`DELETE FROM threads WHERE id = ?`, id)
	if err != nil {
		return fmt.Errorf("delete thread: %w", err)
	}
	return nil
}
```

- [ ] **Step 4: Прогнать (с учётом Skip из Step 2)**

Run: `CGO_ENABLED=0 "/c/Program Files/Go/bin/go" test ./internal/store/ -run TestThreadCRUD -v`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add internal/store/threads.go internal/store/threads_test.go
git commit -m "feat(threads): store CRUD for threads"
```

---

### Task 3: Store — точки (CRUD + входящие + confirm/materialize)

**Files:**
- Modify: `internal/store/threads.go` (дописать в конец)
- Modify: `internal/store/threads_test.go` (дописать; убрать `t.Skip` из `TestThreadBranchParent`, если ставил)

- [ ] **Step 1: Дописать падающие тесты**

Дописать в `internal/store/threads_test.go`:

```go
func TestPointCRUDAndInbox(t *testing.T) {
	s := newTestStore(t)
	_ = s.CreateThread(mkThread("t1", "praktor", "Штаб UX"))

	merged := ThreadPoint{ID: "p1", ThreadID: "t1", Kind: "pr", Title: "PR #24",
		Repo: "Meta-Psy/praktor", PRNumber: 24, PRUrl: "https://github.com/Meta-Psy/praktor/pull/24",
		PRState: "merged", EventDate: "2026-07-07", Position: 1, Confirmed: true}
	planned := ThreadPoint{ID: "p2", ThreadID: "t1", Kind: "planned",
		Title: "чек-лист прода", Position: 2, Confirmed: true}
	suggested := ThreadPoint{ID: "p3", ThreadID: "t1", Kind: "pr", Title: "PR #26",
		Repo: "Meta-Psy/praktor", PRNumber: 26, PRState: "open", Confirmed: false}
	orphan := ThreadPoint{ID: "p4", Kind: "pr", Title: "PR #9",
		Repo: "Meta-Psy/other", PRNumber: 9, PRState: "open", Confirmed: false}
	for _, p := range []ThreadPoint{merged, planned, suggested, orphan} {
		if err := s.CreatePoint(p); err != nil {
			t.Fatalf("create %s: %v", p.ID, err)
		}
	}

	// UNIQUE(repo, pr_number)
	if err := s.CreatePoint(ThreadPoint{ID: "dup", Kind: "pr", Repo: "Meta-Psy/praktor",
		PRNumber: 24, Title: "dup"}); err == nil {
		t.Fatal("duplicate repo+pr_number must fail")
	}

	all, err := s.ListPoints()
	if err != nil || len(all) != 4 {
		t.Fatalf("list: %v, len=%d want 4", err, len(all))
	}

	inbox, err := s.ListInboxPoints()
	if err != nil || len(inbox) != 2 {
		t.Fatalf("inbox: %v, len=%d want 2", err, len(inbox))
	}

	// confirm: p3 в t1
	if err := s.ConfirmPoint("p3", "t1"); err != nil {
		t.Fatalf("confirm: %v", err)
	}
	inbox2, _ := s.ListInboxPoints()
	if len(inbox2) != 1 || inbox2[0].ID != "p4" {
		t.Fatalf("inbox after confirm = %+v", inbox2)
	}

	// правка и удаление
	planned.Title = "чек-лист прода PR#24"
	if err := s.UpdatePoint(planned); err != nil {
		t.Fatalf("update: %v", err)
	}
	if err := s.DeletePoint("p4"); err != nil {
		t.Fatalf("delete: %v", err)
	}
	if left, _ := s.ListPoints(); len(left) != 3 {
		t.Fatalf("after delete len=%d want 3", len(left))
	}

	// каскад: удаление нити убирает её точки
	if err := s.DeleteThread("t1"); err != nil {
		t.Fatalf("delete thread: %v", err)
	}
	if left, _ := s.ListPoints(); len(left) != 0 {
		t.Fatalf("cascade failed, len=%d want 0", len(left))
	}
}

func TestMaterializePoint(t *testing.T) {
	s := newTestStore(t)
	_ = s.CreateThread(mkThread("t1", "praktor", "Контроль проектов"))
	_ = s.CreatePoint(ThreadPoint{ID: "plan", ThreadID: "t1", Kind: "planned",
		Title: "нити идей", Position: 5, Confirmed: true})
	_ = s.CreatePoint(ThreadPoint{ID: "pr", Kind: "pr", Title: "feat: idea threads",
		Repo: "Meta-Psy/praktor", PRNumber: 30, PRUrl: "u", PRState: "open", Confirmed: false})

	if err := s.MaterializePoint("pr", "plan", "t1"); err != nil {
		t.Fatalf("materialize: %v", err)
	}
	pts, _ := s.ListPoints()
	if len(pts) != 1 {
		t.Fatalf("len=%d want 1 (pr-точка слилась в planned)", len(pts))
	}
	got := pts[0]
	if got.ID != "plan" || got.Kind != "pr" || got.PRNumber != 30 ||
		got.PRState != "open" || !got.Confirmed || got.Position != 5 ||
		got.Title != "нити идей" {
		t.Errorf("materialized = %+v", got)
	}
}
```

- [ ] **Step 2: Убедиться, что падает**

Run: `CGO_ENABLED=0 "/c/Program Files/Go/bin/go" test ./internal/store/ -run 'TestPoint|TestMaterialize' -v`
Expected: FAIL — `undefined: ThreadPoint`.

- [ ] **Step 3: Реализация — дописать в `internal/store/threads.go`**

```go
// ThreadPoint is one station on a thread: a PR (точка реализации) or a
// planned future PR. ThreadID == "" means an unassigned suggestion (inbox).
type ThreadPoint struct {
	ID        string
	ThreadID  string
	Kind      string // pr|planned
	Title     string
	Summary   string
	Repo      string // owner/name; "" для planned
	PRNumber  int64  // 0 = нет
	PRUrl     string
	PRState   string // merged|open|closed|""
	EventDate string
	Position  int64
	Confirmed bool
	CreatedAt string
}

func nullInt(n int64) any {
	if n == 0 {
		return nil
	}
	return n
}

const pointCols = `id, thread_id, kind, title, summary, repo, pr_number, pr_url, pr_state, event_date, position, confirmed, created_at`

func (s *Store) CreatePoint(p ThreadPoint) error {
	confirmed := 0
	if p.Confirmed {
		confirmed = 1
	}
	_, err := s.db.Exec(`
		INSERT INTO thread_points (id, thread_id, kind, title, summary, repo, pr_number, pr_url, pr_state, event_date, position, confirmed)
		VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)`,
		p.ID, nullStr(p.ThreadID), p.Kind, p.Title, p.Summary, nullStr(p.Repo),
		nullInt(p.PRNumber), nullStr(p.PRUrl), nullStr(p.PRState), nullStr(p.EventDate),
		p.Position, confirmed)
	if err != nil {
		return fmt.Errorf("create point: %w", err)
	}
	return nil
}

func scanPoint(row interface{ Scan(...any) error }) (*ThreadPoint, error) {
	var p ThreadPoint
	var threadID, repo, prURL, prState, eventDate, created sql.NullString
	var prNumber sql.NullInt64
	var confirmed int
	err := row.Scan(&p.ID, &threadID, &p.Kind, &p.Title, &p.Summary, &repo,
		&prNumber, &prURL, &prState, &eventDate, &p.Position, &confirmed, &created)
	if err != nil {
		return nil, err
	}
	p.ThreadID, p.Repo, p.PRUrl, p.PRState = threadID.String, repo.String, prURL.String, prState.String
	p.EventDate, p.CreatedAt = eventDate.String, created.String
	p.PRNumber = prNumber.Int64
	p.Confirmed = confirmed == 1
	return &p, nil
}

func (s *Store) listPointsWhere(where string, args ...any) ([]ThreadPoint, error) {
	rows, err := s.db.Query(`SELECT `+pointCols+` FROM thread_points `+where, args...)
	if err != nil {
		return nil, fmt.Errorf("list points: %w", err)
	}
	defer func() { _ = rows.Close() }()
	var out []ThreadPoint
	for rows.Next() {
		p, err := scanPoint(rows)
		if err != nil {
			return nil, fmt.Errorf("scan point: %w", err)
		}
		out = append(out, *p)
	}
	return out, rows.Err()
}

func (s *Store) ListPoints() ([]ThreadPoint, error) {
	return s.listPointsWhere(`ORDER BY thread_id, position, created_at`)
}

func (s *Store) ListInboxPoints() ([]ThreadPoint, error) {
	return s.listPointsWhere(`WHERE confirmed = 0 ORDER BY created_at`)
}

func (s *Store) GetPoint(id string) (*ThreadPoint, error) {
	p, err := scanPoint(s.db.QueryRow(`SELECT `+pointCols+` FROM thread_points WHERE id = ?`, id))
	if errors.Is(err, sql.ErrNoRows) {
		return nil, nil
	}
	if err != nil {
		return nil, fmt.Errorf("get point: %w", err)
	}
	return p, nil
}

func (s *Store) UpdatePoint(p ThreadPoint) error {
	_, err := s.db.Exec(`
		UPDATE thread_points SET title = ?, summary = ?, position = ?, event_date = ?
		WHERE id = ?`,
		p.Title, p.Summary, p.Position, nullStr(p.EventDate), p.ID)
	if err != nil {
		return fmt.Errorf("update point: %w", err)
	}
	return nil
}

func (s *Store) DeletePoint(id string) error {
	_, err := s.db.Exec(`DELETE FROM thread_points WHERE id = ?`, id)
	if err != nil {
		return fmt.Errorf("delete point: %w", err)
	}
	return nil
}

// ConfirmPoint assigns an inbox suggestion to a thread.
func (s *Store) ConfirmPoint(id, threadID string) error {
	_, err := s.db.Exec(`UPDATE thread_points SET thread_id = ?, confirmed = 1 WHERE id = ?`,
		threadID, id)
	if err != nil {
		return fmt.Errorf("confirm point: %w", err)
	}
	return nil
}

// MaterializePoint merges a suggested PR point into an existing planned point:
// the planned point inherits the PR fields and becomes kind=pr, the suggestion
// row is removed. Position/title/summary of the planned point are preserved.
func (s *Store) MaterializePoint(prPointID, plannedPointID, threadID string) error {
	tx, err := s.db.Begin()
	if err != nil {
		return fmt.Errorf("begin: %w", err)
	}
	defer func() { _ = tx.Rollback() }()

	// Сначала снести pr-строку, чтобы не споткнуться об UNIQUE(repo, pr_number).
	var repo, prURL, prState, eventDate sql.NullString
	var prNumber sql.NullInt64
	err = tx.QueryRow(`SELECT repo, pr_number, pr_url, pr_state, event_date FROM thread_points WHERE id = ?`,
		prPointID).Scan(&repo, &prNumber, &prURL, &prState, &eventDate)
	if err != nil {
		return fmt.Errorf("materialize read pr: %w", err)
	}
	if _, err := tx.Exec(`DELETE FROM thread_points WHERE id = ?`, prPointID); err != nil {
		return fmt.Errorf("materialize delete pr: %w", err)
	}
	res, err := tx.Exec(`
		UPDATE thread_points SET kind = 'pr', repo = ?, pr_number = ?, pr_url = ?,
			pr_state = ?, event_date = ?, thread_id = ?, confirmed = 1
		WHERE id = ? AND kind = 'planned'`,
		repo, prNumber, prURL, prState, eventDate, threadID, plannedPointID)
	if err != nil {
		return fmt.Errorf("materialize update planned: %w", err)
	}
	if n, _ := res.RowsAffected(); n == 0 {
		return fmt.Errorf("materialize: planned point %s not found", plannedPointID)
	}
	return tx.Commit()
}
```

- [ ] **Step 4: Прогнать все тесты нитей (убрав Skip)**

Run: `CGO_ENABLED=0 "/c/Program Files/Go/bin/go" test ./internal/store/ -run 'TestThread|TestPoint|TestMaterialize' -v`
Expected: PASS (4 теста).

- [ ] **Step 5: Commit**

```bash
git add internal/store/threads.go internal/store/threads_test.go
git commit -m "feat(threads): store points CRUD, inbox, confirm/materialize"
```

---

### Task 4: Store — идеи и заметки

**Files:**
- Modify: `internal/store/threads.go` (дописать)
- Modify: `internal/store/threads_test.go` (дописать)

- [ ] **Step 1: Дописать падающий тест**

```go
func TestIdeasAndNotes(t *testing.T) {
	s := newTestStore(t)
	_ = s.CreateThread(mkThread("t1", "praktor", "Контроль проектов"))
	_ = s.CreateThread(mkThread("t2", "mentis", "Контент-фабрика"))

	if err := s.CreateIdea(Idea{ID: "i1", Title: "Контроль всех проектов", Status: "active"}); err != nil {
		t.Fatalf("create idea: %v", err)
	}
	if err := s.SetIdeaThreads("i1", []string{"t1", "t2"}); err != nil {
		t.Fatalf("set idea threads: %v", err)
	}
	ideas, err := s.ListIdeas()
	if err != nil || len(ideas) != 1 {
		t.Fatalf("list ideas: %v, len=%d", err, len(ideas))
	}
	if len(ideas[0].ThreadIDs) != 2 {
		t.Errorf("thread_ids = %v, want 2", ideas[0].ThreadIDs)
	}

	// замена связей
	if err := s.SetIdeaThreads("i1", []string{"t2"}); err != nil {
		t.Fatalf("replace: %v", err)
	}
	ideas, _ = s.ListIdeas()
	if len(ideas[0].ThreadIDs) != 1 || ideas[0].ThreadIDs[0] != "t2" {
		t.Errorf("after replace = %v", ideas[0].ThreadIDs)
	}

	// каскад: удаление нити чистит связь
	_ = s.DeleteThread("t2")
	ideas, _ = s.ListIdeas()
	if len(ideas[0].ThreadIDs) != 0 {
		t.Errorf("after thread delete = %v", ideas[0].ThreadIDs)
	}

	if err := s.DeleteIdea("i1"); err != nil {
		t.Fatalf("delete idea: %v", err)
	}
	if ideas, _ = s.ListIdeas(); len(ideas) != 0 {
		t.Errorf("ideas left = %d", len(ideas))
	}

	// заметки
	if err := s.CreateNote(ThreadNote{ID: "n1", ThreadID: "t1", Body: "решение: сначала карта", Source: "chat"}); err != nil {
		t.Fatalf("create note: %v", err)
	}
	notes, err := s.ListNotes("t1")
	if err != nil || len(notes) != 1 || notes[0].Body != "решение: сначала карта" {
		t.Fatalf("notes: %v, %+v", err, notes)
	}
}
```

- [ ] **Step 2: Убедиться, что падает** (`undefined: Idea`)

Run: `CGO_ENABLED=0 "/c/Program Files/Go/bin/go" test ./internal/store/ -run TestIdeasAndNotes -v`

- [ ] **Step 3: Реализация — дописать в `internal/store/threads.go`**

```go
// Idea is a cross-project connection between threads («сквозная идея»).
type Idea struct {
	ID        string
	Title     string
	Summary   string
	Status    string // active|done|dropped
	CreatedAt string
	ThreadIDs []string
}

func (s *Store) CreateIdea(i Idea) error {
	_, err := s.db.Exec(`INSERT INTO ideas (id, title, summary, status) VALUES (?, ?, ?, ?)`,
		i.ID, i.Title, i.Summary, i.Status)
	if err != nil {
		return fmt.Errorf("create idea: %w", err)
	}
	return nil
}

func (s *Store) UpdateIdea(i Idea) error {
	_, err := s.db.Exec(`UPDATE ideas SET title = ?, summary = ?, status = ? WHERE id = ?`,
		i.Title, i.Summary, i.Status, i.ID)
	if err != nil {
		return fmt.Errorf("update idea: %w", err)
	}
	return nil
}

func (s *Store) DeleteIdea(id string) error {
	_, err := s.db.Exec(`DELETE FROM ideas WHERE id = ?`, id)
	if err != nil {
		return fmt.Errorf("delete idea: %w", err)
	}
	return nil
}

func (s *Store) SetIdeaThreads(ideaID string, threadIDs []string) error {
	tx, err := s.db.Begin()
	if err != nil {
		return fmt.Errorf("begin: %w", err)
	}
	defer func() { _ = tx.Rollback() }()
	if _, err := tx.Exec(`DELETE FROM idea_threads WHERE idea_id = ?`, ideaID); err != nil {
		return fmt.Errorf("clear idea threads: %w", err)
	}
	for _, tid := range threadIDs {
		if _, err := tx.Exec(`INSERT INTO idea_threads (idea_id, thread_id) VALUES (?, ?)`,
			ideaID, tid); err != nil {
			return fmt.Errorf("link idea thread: %w", err)
		}
	}
	return tx.Commit()
}

func (s *Store) ListIdeas() ([]Idea, error) {
	rows, err := s.db.Query(`SELECT id, title, summary, status, created_at FROM ideas ORDER BY created_at`)
	if err != nil {
		return nil, fmt.Errorf("list ideas: %w", err)
	}
	defer func() { _ = rows.Close() }()
	var out []Idea
	// Индексы, не указатели: append может реаллоцировать слайс.
	idx := map[string]int{}
	for rows.Next() {
		var i Idea
		var created sql.NullString
		if err := rows.Scan(&i.ID, &i.Title, &i.Summary, &i.Status, &created); err != nil {
			return nil, fmt.Errorf("scan idea: %w", err)
		}
		i.CreatedAt = created.String
		i.ThreadIDs = []string{}
		out = append(out, i)
		idx[i.ID] = len(out) - 1
	}
	if err := rows.Err(); err != nil {
		return nil, err
	}
	links, err := s.db.Query(`SELECT idea_id, thread_id FROM idea_threads`)
	if err != nil {
		return nil, fmt.Errorf("list idea links: %w", err)
	}
	defer func() { _ = links.Close() }()
	for links.Next() {
		var ideaID, threadID string
		if err := links.Scan(&ideaID, &threadID); err != nil {
			return nil, fmt.Errorf("scan idea link: %w", err)
		}
		if n, ok := idx[ideaID]; ok {
			out[n].ThreadIDs = append(out[n].ThreadIDs, threadID)
		}
	}
	return out, links.Err()
}

// ThreadNote is a fixed decision attached to a thread.
type ThreadNote struct {
	ID        string
	ThreadID  string
	Body      string
	Source    string // manual|chat
	CreatedAt string
}

func (s *Store) CreateNote(n ThreadNote) error {
	_, err := s.db.Exec(`INSERT INTO thread_notes (id, thread_id, body, source) VALUES (?, ?, ?, ?)`,
		n.ID, n.ThreadID, n.Body, n.Source)
	if err != nil {
		return fmt.Errorf("create note: %w", err)
	}
	return nil
}

func (s *Store) ListNotes(threadID string) ([]ThreadNote, error) {
	rows, err := s.db.Query(`SELECT id, thread_id, body, source, created_at
		FROM thread_notes WHERE thread_id = ? ORDER BY created_at DESC`, threadID)
	if err != nil {
		return nil, fmt.Errorf("list notes: %w", err)
	}
	defer func() { _ = rows.Close() }()
	var out []ThreadNote
	for rows.Next() {
		var n ThreadNote
		var created sql.NullString
		if err := rows.Scan(&n.ID, &n.ThreadID, &n.Body, &n.Source, &created); err != nil {
			return nil, fmt.Errorf("scan note: %w", err)
		}
		n.CreatedAt = created.String
		out = append(out, n)
	}
	return out, rows.Err()
}
```

- [ ] **Step 4: Прогнать весь пакет store**

Run: `CGO_ENABLED=0 "/c/Program Files/Go/bin/go" test ./internal/store/`
Expected: `ok` — все тесты пакета зелёные.

- [ ] **Step 5: Commit**

```bash
git add internal/store/threads.go internal/store/threads_test.go
git commit -m "feat(threads): store ideas, idea-thread links, thread notes"
```

---

### Task 5: API — /api/threads/*

**Files:**
- Create: `internal/web/api_threads.go`
- Test: `internal/web/api_threads_test.go`
- Modify: `internal/web/api.go` (блок регистрации маршрутов, после `/api/intake`)

- [ ] **Step 1: Написать падающие тесты**

`internal/web/api_threads_test.go`:

```go
package web

import (
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"

	"github.com/mtzanidakis/praktor/internal/store"
)

func seedThread(t *testing.T, st *store.Store, id, project, title string) {
	t.Helper()
	if err := st.CreateThread(store.Thread{ID: id, ProjectKey: project, Title: title, Status: "active"}); err != nil {
		t.Fatalf("seed thread: %v", err)
	}
}

func TestThreadsMap(t *testing.T) {
	st := newTestStoreForWeb(t)
	srv := &Server{store: st}
	seedThread(t, st, "t1", "praktor", "Штаб UX")
	_ = st.CreatePoint(store.ThreadPoint{ID: "p1", ThreadID: "t1", Kind: "pr", Title: "PR #24",
		Repo: "Meta-Psy/praktor", PRNumber: 24, PRState: "merged", Confirmed: true})
	_ = st.CreateIdea(store.Idea{ID: "i1", Title: "Контроль", Status: "active"})
	_ = st.SetIdeaThreads("i1", []string{"t1"})

	req := httptest.NewRequest(http.MethodGet, "/api/threads/map", nil)
	rec := httptest.NewRecorder()
	srv.handleThreadsMap(rec, req)

	if rec.Code != http.StatusOK {
		t.Fatalf("status = %d, body=%s", rec.Code, rec.Body.String())
	}
	var resp threadsMapResponse
	if err := json.Unmarshal(rec.Body.Bytes(), &resp); err != nil {
		t.Fatalf("decode: %v", err)
	}
	if len(resp.Threads) != 1 || len(resp.Points) != 1 || len(resp.Ideas) != 1 {
		t.Fatalf("map = %d/%d/%d, want 1/1/1", len(resp.Threads), len(resp.Points), len(resp.Ideas))
	}
	if resp.Threads[0].Title != "Штаб UX" || resp.Points[0].PRNumber != 24 ||
		len(resp.Ideas[0].ThreadIDs) != 1 {
		t.Errorf("map content = %+v", resp)
	}
}

func TestThreadCreateValidation(t *testing.T) {
	st := newTestStoreForWeb(t)
	srv := &Server{store: st}

	// без title — 400
	req := httptest.NewRequest(http.MethodPost, "/api/threads",
		strings.NewReader(`{"project_key":"praktor"}`))
	rec := httptest.NewRecorder()
	srv.createThread(rec, req)
	if rec.Code != http.StatusBadRequest {
		t.Fatalf("no-title status = %d, want 400", rec.Code)
	}

	// валидный — 200 c id
	req = httptest.NewRequest(http.MethodPost, "/api/threads",
		strings.NewReader(`{"project_key":"praktor","title":"Нити идей"}`))
	rec = httptest.NewRecorder()
	srv.createThread(rec, req)
	if rec.Code != http.StatusOK {
		t.Fatalf("create status = %d, body=%s", rec.Code, rec.Body.String())
	}
	var created threadAPI
	_ = json.Unmarshal(rec.Body.Bytes(), &created)
	if created.ID == "" || created.Status != "active" {
		t.Errorf("created = %+v", created)
	}
}

func TestThreadUpdateAndDelete(t *testing.T) {
	st := newTestStoreForWeb(t)
	srv := &Server{store: st}
	seedThread(t, st, "t1", "praktor", "Штаб UX")

	req := httptest.NewRequest(http.MethodPut, "/api/threads/t1",
		strings.NewReader(`{"title":"Штаб UX v2","status":"done"}`))
	req.SetPathValue("id", "t1")
	rec := httptest.NewRecorder()
	srv.updateThread(rec, req)
	if rec.Code != http.StatusOK {
		t.Fatalf("update status = %d, body=%s", rec.Code, rec.Body.String())
	}
	got, _ := st.GetThread("t1")
	if got.Title != "Штаб UX v2" || got.Status != "done" || got.EndedAt == "" {
		t.Errorf("after update = %+v (status=done должен ставить ended_at)", got)
	}

	// bad status — 400
	req = httptest.NewRequest(http.MethodPut, "/api/threads/t1",
		strings.NewReader(`{"title":"x","status":"bogus"}`))
	req.SetPathValue("id", "t1")
	rec = httptest.NewRecorder()
	srv.updateThread(rec, req)
	if rec.Code != http.StatusBadRequest {
		t.Fatalf("bogus status = %d, want 400", rec.Code)
	}

	req = httptest.NewRequest(http.MethodDelete, "/api/threads/t1", nil)
	req.SetPathValue("id", "t1")
	rec = httptest.NewRecorder()
	srv.deleteThread(rec, req)
	if rec.Code != http.StatusOK {
		t.Fatalf("delete status = %d", rec.Code)
	}
	if gone, _ := st.GetThread("t1"); gone != nil {
		t.Error("thread survived delete")
	}
}

func TestPointEndpoints(t *testing.T) {
	st := newTestStoreForWeb(t)
	srv := &Server{store: st}
	seedThread(t, st, "t1", "praktor", "Контроль проектов")

	// создать planned-точку
	req := httptest.NewRequest(http.MethodPost, "/api/threads/t1/points",
		strings.NewReader(`{"title":"нити идей","position":3}`))
	req.SetPathValue("id", "t1")
	rec := httptest.NewRecorder()
	srv.createPlannedPoint(rec, req)
	if rec.Code != http.StatusOK {
		t.Fatalf("create point = %d, body=%s", rec.Code, rec.Body.String())
	}
	var planned pointAPI
	_ = json.Unmarshal(rec.Body.Bytes(), &planned)
	if planned.Kind != "planned" || planned.ThreadID != "t1" {
		t.Errorf("planned = %+v", planned)
	}

	// inbox + confirm с материализацией
	_ = st.CreatePoint(store.ThreadPoint{ID: "sugg", Kind: "pr", Title: "feat: threads",
		Repo: "Meta-Psy/praktor", PRNumber: 30, PRState: "open", Confirmed: false})
	req = httptest.NewRequest(http.MethodGet, "/api/threads/inbox", nil)
	rec = httptest.NewRecorder()
	srv.threadsInbox(rec, req)
	var inbox []pointAPI
	_ = json.Unmarshal(rec.Body.Bytes(), &inbox)
	if len(inbox) != 1 || inbox[0].ID != "sugg" {
		t.Fatalf("inbox = %+v", inbox)
	}

	req = httptest.NewRequest(http.MethodPost, "/api/points/sugg/confirm",
		strings.NewReader(`{"thread_id":"t1","materialize_point_id":"`+planned.ID+`"}`))
	req.SetPathValue("id", "sugg")
	rec = httptest.NewRecorder()
	srv.confirmPoint(rec, req)
	if rec.Code != http.StatusOK {
		t.Fatalf("confirm = %d, body=%s", rec.Code, rec.Body.String())
	}
	pts, _ := st.ListPoints()
	if len(pts) != 1 || pts[0].Kind != "pr" || pts[0].PRNumber != 30 || pts[0].Title != "нити идей" {
		t.Errorf("after materialize = %+v", pts)
	}
}

func TestNotesAndIdeas(t *testing.T) {
	st := newTestStoreForWeb(t)
	srv := &Server{store: st}
	seedThread(t, st, "t1", "praktor", "Штаб UX")

	req := httptest.NewRequest(http.MethodPost, "/api/threads/t1/notes",
		strings.NewReader(`{"body":"решение: карта первой","source":"chat"}`))
	req.SetPathValue("id", "t1")
	rec := httptest.NewRecorder()
	srv.createThreadNote(rec, req)
	if rec.Code != http.StatusOK {
		t.Fatalf("note = %d, body=%s", rec.Code, rec.Body.String())
	}
	notes, _ := st.ListNotes("t1")
	if len(notes) != 1 || notes[0].Source != "chat" {
		t.Errorf("notes = %+v", notes)
	}

	req = httptest.NewRequest(http.MethodPost, "/api/ideas",
		strings.NewReader(`{"title":"Контроль","thread_ids":["t1"]}`))
	rec = httptest.NewRecorder()
	srv.createIdea(rec, req)
	if rec.Code != http.StatusOK {
		t.Fatalf("idea = %d, body=%s", rec.Code, rec.Body.String())
	}
	ideas, _ := st.ListIdeas()
	if len(ideas) != 1 || len(ideas[0].ThreadIDs) != 1 {
		t.Errorf("ideas = %+v", ideas)
	}
}
```

- [ ] **Step 2: Убедиться, что падает** (`undefined: threadsMapResponse` и т.д.)

Run: `CGO_ENABLED=0 "/c/Program Files/Go/bin/go" test ./internal/web/ -run 'TestThreads|TestThread|TestPoint|TestNotes' -v`

- [ ] **Step 3: Реализация**

`internal/web/api_threads.go`:

```go
package web

import (
	"encoding/json"
	"net/http"
	"time"

	"github.com/google/uuid"
	"github.com/mtzanidakis/praktor/internal/store"
)

type threadAPI struct {
	ID            string `json:"id"`
	ProjectKey    string `json:"project_key"`
	Title         string `json:"title"`
	Summary       string `json:"summary,omitempty"`
	Color         string `json:"color,omitempty"`
	Status        string `json:"status"`
	ParentPointID string `json:"parent_point_id,omitempty"`
	CreatedAt     string `json:"created_at,omitempty"`
	EndedAt       string `json:"ended_at,omitempty"`
}

type pointAPI struct {
	ID        string `json:"id"`
	ThreadID  string `json:"thread_id,omitempty"`
	Kind      string `json:"kind"`
	Title     string `json:"title"`
	Summary   string `json:"summary,omitempty"`
	Repo      string `json:"repo,omitempty"`
	PRNumber  int64  `json:"pr_number,omitempty"`
	PRUrl     string `json:"pr_url,omitempty"`
	PRState   string `json:"pr_state,omitempty"`
	EventDate string `json:"event_date,omitempty"`
	Position  int64  `json:"position"`
	Confirmed bool   `json:"confirmed"`
}

type ideaAPI struct {
	ID        string   `json:"id"`
	Title     string   `json:"title"`
	Summary   string   `json:"summary,omitempty"`
	Status    string   `json:"status"`
	ThreadIDs []string `json:"thread_ids"`
}

type threadsMapResponse struct {
	Threads []threadAPI `json:"threads"`
	Points  []pointAPI  `json:"points"`
	Ideas   []ideaAPI   `json:"ideas"`
}

func toThreadAPI(t store.Thread) threadAPI {
	return threadAPI{ID: t.ID, ProjectKey: t.ProjectKey, Title: t.Title, Summary: t.Summary,
		Color: t.Color, Status: t.Status, ParentPointID: t.ParentPointID,
		CreatedAt: t.CreatedAt, EndedAt: t.EndedAt}
}

func toPointAPI(p store.ThreadPoint) pointAPI {
	return pointAPI{ID: p.ID, ThreadID: p.ThreadID, Kind: p.Kind, Title: p.Title,
		Summary: p.Summary, Repo: p.Repo, PRNumber: p.PRNumber, PRUrl: p.PRUrl,
		PRState: p.PRState, EventDate: p.EventDate, Position: p.Position, Confirmed: p.Confirmed}
}

func toIdeaAPI(i store.Idea) ideaAPI {
	return ideaAPI{ID: i.ID, Title: i.Title, Summary: i.Summary, Status: i.Status, ThreadIDs: i.ThreadIDs}
}

func validThreadStatus(s string) bool { return s == "active" || s == "done" || s == "dropped" }

// handleThreadsMap is GET /api/threads/map — the whole mega-map in one JSON.
func (s *Server) handleThreadsMap(w http.ResponseWriter, r *http.Request) {
	threads, err := s.store.ListThreads()
	if err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	points, err := s.store.ListPoints()
	if err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	ideas, err := s.store.ListIdeas()
	if err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	resp := threadsMapResponse{Threads: []threadAPI{}, Points: []pointAPI{}, Ideas: []ideaAPI{}}
	for _, t := range threads {
		resp.Threads = append(resp.Threads, toThreadAPI(t))
	}
	for _, p := range points {
		resp.Points = append(resp.Points, toPointAPI(p))
	}
	for _, i := range ideas {
		resp.Ideas = append(resp.Ideas, toIdeaAPI(i))
	}
	jsonResponse(w, resp)
}

// createThread is POST /api/threads.
func (s *Server) createThread(w http.ResponseWriter, r *http.Request) {
	var body struct {
		ProjectKey    string `json:"project_key"`
		Title         string `json:"title"`
		Summary       string `json:"summary"`
		Color         string `json:"color"`
		ParentPointID string `json:"parent_point_id"`
	}
	if err := json.NewDecoder(r.Body).Decode(&body); err != nil {
		jsonError(w, "invalid request body", http.StatusBadRequest)
		return
	}
	if body.ProjectKey == "" || body.Title == "" {
		jsonError(w, "project_key and title are required", http.StatusBadRequest)
		return
	}
	t := store.Thread{ID: uuid.New().String(), ProjectKey: body.ProjectKey, Title: body.Title,
		Summary: body.Summary, Color: body.Color, Status: "active", ParentPointID: body.ParentPointID}
	if err := s.store.CreateThread(t); err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	jsonResponse(w, toThreadAPI(t))
}

// updateThread is PUT /api/threads/{id}. status=done проставляет ended_at.
func (s *Server) updateThread(w http.ResponseWriter, r *http.Request) {
	existing, err := s.store.GetThread(r.PathValue("id"))
	if err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	if existing == nil {
		jsonError(w, "thread not found", http.StatusNotFound)
		return
	}
	var body struct {
		Title   string `json:"title"`
		Summary string `json:"summary"`
		Color   string `json:"color"`
		Status  string `json:"status"`
	}
	if err := json.NewDecoder(r.Body).Decode(&body); err != nil {
		jsonError(w, "invalid request body", http.StatusBadRequest)
		return
	}
	if body.Title != "" {
		existing.Title = body.Title
	}
	existing.Summary = body.Summary
	if body.Color != "" {
		existing.Color = body.Color
	}
	if body.Status != "" {
		if !validThreadStatus(body.Status) {
			jsonError(w, "status must be active|done|dropped", http.StatusBadRequest)
			return
		}
		if body.Status != "active" && existing.Status == "active" {
			existing.EndedAt = time.Now().UTC().Format("2006-01-02")
		}
		if body.Status == "active" {
			existing.EndedAt = ""
		}
		existing.Status = body.Status
	}
	if err := s.store.UpdateThread(*existing); err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	jsonResponse(w, toThreadAPI(*existing))
}

// deleteThread is DELETE /api/threads/{id}.
func (s *Server) deleteThread(w http.ResponseWriter, r *http.Request) {
	if err := s.store.DeleteThread(r.PathValue("id")); err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	jsonResponse(w, map[string]string{"status": "deleted"})
}

// createPlannedPoint is POST /api/threads/{id}/points — planned-точки только.
func (s *Server) createPlannedPoint(w http.ResponseWriter, r *http.Request) {
	threadID := r.PathValue("id")
	th, err := s.store.GetThread(threadID)
	if err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	if th == nil {
		jsonError(w, "thread not found", http.StatusNotFound)
		return
	}
	var body struct {
		Title    string `json:"title"`
		Summary  string `json:"summary"`
		Position int64  `json:"position"`
	}
	if err := json.NewDecoder(r.Body).Decode(&body); err != nil {
		jsonError(w, "invalid request body", http.StatusBadRequest)
		return
	}
	if body.Title == "" {
		jsonError(w, "title is required", http.StatusBadRequest)
		return
	}
	p := store.ThreadPoint{ID: uuid.New().String(), ThreadID: threadID, Kind: "planned",
		Title: body.Title, Summary: body.Summary, Position: body.Position, Confirmed: true}
	if err := s.store.CreatePoint(p); err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	jsonResponse(w, toPointAPI(p))
}

// updatePoint is PUT /api/points/{id}.
func (s *Server) updatePoint(w http.ResponseWriter, r *http.Request) {
	existing, err := s.store.GetPoint(r.PathValue("id"))
	if err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	if existing == nil {
		jsonError(w, "point not found", http.StatusNotFound)
		return
	}
	var body struct {
		Title    string `json:"title"`
		Summary  string `json:"summary"`
		Position *int64 `json:"position"`
	}
	if err := json.NewDecoder(r.Body).Decode(&body); err != nil {
		jsonError(w, "invalid request body", http.StatusBadRequest)
		return
	}
	if body.Title != "" {
		existing.Title = body.Title
	}
	existing.Summary = body.Summary
	if body.Position != nil {
		existing.Position = *body.Position
	}
	if err := s.store.UpdatePoint(*existing); err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	jsonResponse(w, toPointAPI(*existing))
}

// deletePoint is DELETE /api/points/{id}.
func (s *Server) deletePoint(w http.ResponseWriter, r *http.Request) {
	if err := s.store.DeletePoint(r.PathValue("id")); err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	jsonResponse(w, map[string]string{"status": "deleted"})
}

// threadsInbox is GET /api/threads/inbox — неподтверждённые точки.
func (s *Server) threadsInbox(w http.ResponseWriter, r *http.Request) {
	points, err := s.store.ListInboxPoints()
	if err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	out := []pointAPI{}
	for _, p := range points {
		out = append(out, toPointAPI(p))
	}
	jsonResponse(w, out)
}

// confirmPoint is POST /api/points/{id}/confirm.
func (s *Server) confirmPoint(w http.ResponseWriter, r *http.Request) {
	id := r.PathValue("id")
	var body struct {
		ThreadID           string `json:"thread_id"`
		MaterializePointID string `json:"materialize_point_id"`
	}
	if err := json.NewDecoder(r.Body).Decode(&body); err != nil {
		jsonError(w, "invalid request body", http.StatusBadRequest)
		return
	}
	if body.ThreadID == "" {
		jsonError(w, "thread_id is required", http.StatusBadRequest)
		return
	}
	if th, err := s.store.GetThread(body.ThreadID); err != nil || th == nil {
		jsonError(w, "thread not found", http.StatusNotFound)
		return
	}
	if body.MaterializePointID != "" {
		if err := s.store.MaterializePoint(id, body.MaterializePointID, body.ThreadID); err != nil {
			jsonError(w, err.Error(), http.StatusInternalServerError)
			return
		}
	} else if err := s.store.ConfirmPoint(id, body.ThreadID); err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	jsonResponse(w, map[string]string{"status": "confirmed"})
}

// createThreadNote is POST /api/threads/{id}/notes.
func (s *Server) createThreadNote(w http.ResponseWriter, r *http.Request) {
	threadID := r.PathValue("id")
	if th, err := s.store.GetThread(threadID); err != nil || th == nil {
		jsonError(w, "thread not found", http.StatusNotFound)
		return
	}
	var body struct {
		Body   string `json:"body"`
		Source string `json:"source"`
	}
	if err := json.NewDecoder(r.Body).Decode(&body); err != nil {
		jsonError(w, "invalid request body", http.StatusBadRequest)
		return
	}
	if body.Body == "" {
		jsonError(w, "body is required", http.StatusBadRequest)
		return
	}
	if body.Source == "" {
		body.Source = "manual"
	}
	n := store.ThreadNote{ID: uuid.New().String(), ThreadID: threadID,
		Body: body.Body, Source: body.Source}
	if err := s.store.CreateNote(n); err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	jsonResponse(w, map[string]string{"id": n.ID, "status": "created"})
}

// createIdea is POST /api/ideas.
func (s *Server) createIdea(w http.ResponseWriter, r *http.Request) {
	var body struct {
		Title     string   `json:"title"`
		Summary   string   `json:"summary"`
		ThreadIDs []string `json:"thread_ids"`
	}
	if err := json.NewDecoder(r.Body).Decode(&body); err != nil {
		jsonError(w, "invalid request body", http.StatusBadRequest)
		return
	}
	if body.Title == "" {
		jsonError(w, "title is required", http.StatusBadRequest)
		return
	}
	i := store.Idea{ID: uuid.New().String(), Title: body.Title, Summary: body.Summary, Status: "active"}
	if err := s.store.CreateIdea(i); err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	if len(body.ThreadIDs) > 0 {
		if err := s.store.SetIdeaThreads(i.ID, body.ThreadIDs); err != nil {
			jsonError(w, err.Error(), http.StatusInternalServerError)
			return
		}
	}
	i.ThreadIDs = body.ThreadIDs
	jsonResponse(w, toIdeaAPI(i))
}

// updateIdea is PUT /api/ideas/{id} (title/summary/status/thread_ids).
func (s *Server) updateIdea(w http.ResponseWriter, r *http.Request) {
	id := r.PathValue("id")
	var body struct {
		Title     string    `json:"title"`
		Summary   string    `json:"summary"`
		Status    string    `json:"status"`
		ThreadIDs *[]string `json:"thread_ids"`
	}
	if err := json.NewDecoder(r.Body).Decode(&body); err != nil {
		jsonError(w, "invalid request body", http.StatusBadRequest)
		return
	}
	if body.Status != "" && !validThreadStatus(body.Status) {
		jsonError(w, "status must be active|done|dropped", http.StatusBadRequest)
		return
	}
	if body.Title == "" {
		jsonError(w, "title is required", http.StatusBadRequest)
		return
	}
	if body.Status == "" {
		body.Status = "active"
	}
	if err := s.store.UpdateIdea(store.Idea{ID: id, Title: body.Title,
		Summary: body.Summary, Status: body.Status}); err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	if body.ThreadIDs != nil {
		if err := s.store.SetIdeaThreads(id, *body.ThreadIDs); err != nil {
			jsonError(w, err.Error(), http.StatusInternalServerError)
			return
		}
	}
	jsonResponse(w, map[string]string{"status": "updated"})
}

// deleteIdea is DELETE /api/ideas/{id}.
func (s *Server) deleteIdea(w http.ResponseWriter, r *http.Request) {
	if err := s.store.DeleteIdea(r.PathValue("id")); err != nil {
		jsonError(w, err.Error(), http.StatusInternalServerError)
		return
	}
	jsonResponse(w, map[string]string{"status": "deleted"})
}
```

- [ ] **Step 4: Зарегистрировать маршруты в `internal/web/api.go`** (после блока `/api/intake`, тем же стилем):

```go
	// Idea threads (см. _specs/2026-07-17-praktor-idea-threads-design.md)
	mux.HandleFunc("GET /api/threads/map", s.handleThreadsMap)
	mux.HandleFunc("GET /api/threads/inbox", s.threadsInbox)
	mux.HandleFunc("POST /api/threads", s.createThread)
	mux.HandleFunc("PUT /api/threads/{id}", s.updateThread)
	mux.HandleFunc("DELETE /api/threads/{id}", s.deleteThread)
	mux.HandleFunc("POST /api/threads/{id}/points", s.createPlannedPoint)
	mux.HandleFunc("POST /api/threads/{id}/notes", s.createThreadNote)
	mux.HandleFunc("PUT /api/points/{id}", s.updatePoint)
	mux.HandleFunc("DELETE /api/points/{id}", s.deletePoint)
	mux.HandleFunc("POST /api/points/{id}/confirm", s.confirmPoint)
	mux.HandleFunc("POST /api/ideas", s.createIdea)
	mux.HandleFunc("PUT /api/ideas/{id}", s.updateIdea)
	mux.HandleFunc("DELETE /api/ideas/{id}", s.deleteIdea)
```

- [ ] **Step 5: Прогнать тесты web**

Run: `CGO_ENABLED=0 "/c/Program Files/Go/bin/go" test ./internal/web/ -run 'TestThreads|TestThread|TestPoint|TestNotes' -v`
Expected: PASS (5 тестов).

- [ ] **Step 6: Commit**

```bash
git add internal/web/api_threads.go internal/web/api_threads_test.go internal/web/api.go
git commit -m "feat(threads): REST API for threads, points, ideas, notes"
```

---

### Task 6: Финальная верификация фазы

**Files:** нет (проверки)

- [ ] **Step 1: Полный тестовый прогон + сборка**

```bash
CGO_ENABLED=0 "/c/Program Files/Go/bin/go" test ./internal/... && \
CGO_ENABLED=0 "/c/Program Files/Go/bin/go" build ./cmd/praktor && \
CGO_ENABLED=0 "/c/Program Files/Go/bin/go" vet ./internal/store/ ./internal/web/
```

Expected: все пакеты `ok`, сборка без ошибок, vet молчит. golangci-lint отсутствует на машине — пометить в отчёте «lint не прогнан».

- [ ] **Step 2: Живой smoke через curl** (гейтвей поднимать не обязательно — достаточно тестов; если поднят локально: `curl -u "x:$pw" localhost:8080/api/threads/map` → `{"threads":[],"points":[],"ideas":[]}`).

- [ ] **Step 3: Push ветки + PR (создаёт контролёр, merge — только Alex)**

```bash
git push -u origin feature/idea-threads
gh pr create --title "feat: idea threads phase 1 — store + REST API" --body "Фаза 1 спеки _specs/2026-07-17-praktor-idea-threads-design.md: таблицы threads/thread_points/ideas/idea_threads/thread_notes, store CRUD (+inbox/confirm/materialize), REST /api/threads/*. WS-событие и GitHub-синк — фаза 2.

🤖 Generated with [Claude Code](https://claude.com/claude-code)"
```

---

## Отклонение от спеки (осознанное)

- `PUT /api/ideas/{id}/threads` из спеки слит в `PUT /api/ideas/{id}` (поле `thread_ids`) —
  один маршрут вместо двух, семантика та же.

## Из спеки НЕ входит в Фазу 1 (не делать)

- GitHub-синк, эвристика привязки, WS-событие `thread_updated` — Фаза 2.
- `GET /api/threads/tips`, `GET /api/threads/{id}/context` — Фазы 3 и 5 (потребители появятся там).
- UI, раскладка, импорт из portfolio.json — Фазы 3–5.
