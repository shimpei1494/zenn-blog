---
title: "【FastAPI】Dependsで使うyieldの後処理"
emoji: "⏱️"
type: "tech"
topics: ["fastapi", "python", "sqlalchemy", "sse"]
published: false
---

## はじめに

```python
from fastapi import Depends, FastAPI

app = FastAPI()


def get_message():
    yield "ready"
    print("後処理")


@app.get("/status")
def read_status(message: str = Depends(get_message)):
    return {"status": message}
```

このコードを動かして `GET /status` を呼ぶと、`print("後処理")` はいつ実行されるでしょうか。レスポンスを送る前でしょうか。それとも、送り終えた後でしょうか。

正常に処理が進んだ場合、答えは **レスポンスを送り終えた後** です。`yield` を使う依存関数では、`Depends()` の `scope` を省略するとデフォルトの `scope="request"` が適用されます。

この順序を見落とすと、後処理で失敗してもクライアントには成功レスポンスが届くことがあります。たとえば、タスク作成APIでDBへの保存を確定する処理（コミット）を `yield` の後に置くと、`201 Created` を送った後でコミットに失敗することがあります。

**後処理の成否をレスポンスに反映したい場合は、`scope="function"` を指定します。** この設定ではレスポンスを送る前に `yield` の続きが実行されるため、コミットに失敗したときはエラーレスポンスを返せます。

## 今回の環境

- FastAPI 0.121.0 以降（サンプルは 0.128.0 で確認）
- SQLAlchemy 2.0 系（サンプルは 2.0.46 で確認）
- SQLite（コミット失敗を再現するサンプルで使用）

## 依存関数の `yield` はどう動く？

Pythonの `yield` は、値を渡したところで関数の実行を一時停止し、後からその続きへ戻れる仕組みです。FastAPIはエンドポイントを呼び出す前に依存関数を `yield` まで実行し、そこで受け取った値をエンドポイントの引数に渡します。冒頭の例なら、`read_status()` の `message` に `"ready"` が入ります。依存関数が値を渡すのは1回で、FastAPIは後処理のタイミングで `yield` の続きから実行します。 [Pythonの `yield` の仕様](https://docs.python.org/3/reference/expressions.html#yield-expressions)・[FastAPIの `yield` を使う依存関数](https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/)

たとえば、次のタスク作成APIは `yield session` でエンドポイントにDBセッションを渡します。コードのコメントに付けた番号は、正常時の流れを示した図の各手順に対応しています。

```python
def get_write_session():
    with SessionLocal.begin() as session:  # ① セッションを用意
        yield session                     # ② 渡して一時停止
        # ④ ここから再開。with を抜ける際にコミットしてセッションを閉じる


WriteSession = Annotated[Session, Depends(get_write_session, scope="function")]


@app.post("/tasks", status_code=201)
def create_task(session: WriteSession):  # ③ 同じセッションを受け取る
    return insert_task(session)
```

```html-embed
<figure class="yield-flow" aria-label="リクエストを受けてから依存関数の後片付けが終わるまでの流れ">
  <figcaption><code>POST /tasks</code> を受信</figcaption>
  <div class="flow-steps">
    <div class="flow-step">
      <span class="flow-number">①</span>
      <div><strong>セッションを用意</strong><code>SessionLocal.begin()</code></div>
    </div>
    <div class="flow-arrow" aria-hidden="true"></div>
    <div class="flow-step flow-yield">
      <span class="flow-number">②</span>
      <div><strong>渡して一時停止</strong><code>yield session</code></div>
    </div>
    <div class="flow-arrow" aria-hidden="true"></div>
    <div class="flow-step">
      <span class="flow-number">③</span>
      <div><strong>同じセッションで処理</strong><code>create_task(session)</code></div>
    </div>
  </div>
  <p class="flow-return">エンドポイントが値を返した後</p>
  <div class="flow-scopes">
    <div class="flow-scope">
      <strong><code>scope="function"</code></strong>
      <div class="flow-event flow-cleanup">④ 再開して後片付け</div>
      <span class="flow-down" aria-hidden="true">↓</span>
      <div class="flow-event">レスポンスを送信</div>
    </div>
    <div class="flow-scope">
      <strong><code>scope="request"</code></strong>
      <div class="flow-event">レスポンスを送り終える</div>
      <span class="flow-down" aria-hidden="true">↓</span>
      <div class="flow-event flow-cleanup">④ 再開して後片付け</div>
    </div>
  </div>
</figure>
<style>
  .yield-flow {
    --bg: #f1f5f9;
    --surface: #ffffff;
    --text: #15283a;
    --muted: #485c70;
    --line: #bac9d8;
    --accent: #174d86;
    --accent-bg: #e2efff;
    --accent-line: #6b9dd4;
    margin: 0;
    padding: 16px;
    background: var(--bg);
    color: var(--text);
    font: 14px/1.45 system-ui, sans-serif;
  }
  [data-theme="dark"] .yield-flow {
    --bg: #141e2a;
    --surface: #1d2b39;
    --text: #e8f0f8;
    --muted: #b9cadd;
    --line: #506277;
    --accent: #b5d7ff;
    --accent-bg: #233c59;
    --accent-line: #648cb7;
  }
  .yield-flow code { font: 13px/1.45 ui-monospace, monospace; }
  .yield-flow figcaption { margin: 0 0 10px; font-weight: 700; }
  .flow-steps, .flow-scopes {
    display: grid;
    gap: 8px;
  }
  .flow-steps {
    grid-template-columns: minmax(0, 1fr) auto minmax(0, 1fr) auto minmax(0, 1fr);
  }
  .flow-scopes { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .flow-step, .flow-scope {
    border: 1px solid var(--line);
    border-radius: 8px;
    background: var(--surface);
  }
  .flow-step {
    display: flex;
    align-items: flex-start;
    gap: 6px;
    padding: 10px;
  }
  .flow-step code, .flow-scope code { overflow-wrap: anywhere; }
  .flow-step code { display: block; margin-top: 2px; color: var(--muted); }
  .flow-number { color: var(--accent); font-weight: 700; }
  .flow-arrow, .flow-down { align-self: center; color: var(--muted); }
  .flow-arrow::before { content: "→"; }
  .flow-return {
    margin: 12px 0 8px;
    text-align: center;
    color: var(--muted);
    font-weight: 600;
  }
  .flow-scope { padding: 9px 8px; text-align: center; }
  .flow-scope > strong { display: block; margin-bottom: 7px; }
  .flow-scope > strong code { font-weight: 700; }
  .flow-event {
    display: grid;
    place-items: center;
    min-height: 42px;
    box-sizing: border-box;
    padding: 4px;
    border: 1px solid var(--line);
    border-radius: 5px;
    font-size: 13px;
  }
  .flow-yield, .flow-cleanup {
    border-color: var(--accent-line);
    background: var(--accent-bg);
    color: var(--accent);
  }
  .flow-cleanup { font-weight: 700; }
  .flow-down { display: block; line-height: 18px; }
  @media (max-width: 680px) {
    .yield-flow { padding: 10px; }
    .flow-steps { grid-template-columns: 1fr; gap: 0; }
    .flow-step { padding: 7px 9px; }
    .flow-arrow { text-align: center; line-height: 16px; }
    .flow-arrow::before { content: "↓"; }
  }
</style>
```

コード例では `WriteSession` に `scope="function"` を指定しているので、図の左側の順序で処理が進みます。`Depends()` の `scope` を省略した場合は、右側の順序になります。

## コミット前に成功レスポンスを返してしまうケース

1回のリクエストで複数のDB更新をまとめて確定したいときは、各処理に同じセッションを渡し、図の④でコミットできます。上のコードではSQLAlchemyの `sessionmaker` で作った `SessionLocal` を使っています。

`SessionLocal.begin()` の `with` ブロックを正常に抜けるとコミットし、例外が発生するとロールバックします。どちらの場合もセッションを閉じます。このブロックを抜けるのは、FastAPIが依存関数を `yield` の続きから再開した後です。 [SQLAlchemyの `sessionmaker.begin()`](https://docs.sqlalchemy.org/en/20/orm/session_api.html#sqlalchemy.orm.sessionmaker.begin)

### `flush()` が成功しても `commit()` に失敗する場合

`flush()` は保留中の変更を `INSERT` などのSQLとしてDBに送る処理です。変更が確定するのはコミット時です。たとえばPostgreSQLは、検査を遅延させた外部キー制約をコミット時にチェックします。そのため、存在しない親レコードを参照する `INSERT` が成功しても、コミットに失敗することがあります。 [SQLAlchemyの `flush()`](https://docs.sqlalchemy.org/en/20/orm/session_api.html#sqlalchemy.orm.Session.flush)・[PostgreSQLの遅延制約](https://www.postgresql.org/docs/current/sql-set-constraints.html)

デフォルトの `scope="request"` ではコミットより先に `201 Created` を送ります。その後でコミットに失敗しても、送信済みのステータスは変えられません。`scope="function"` なら送信前にコミットを試みるため、失敗したときは例外ハンドラーでエラーレスポンスを返せます。 [FastAPIの依存関数と例外処理](https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/#execution-of-dependencies-with-yield)

:::details SQLiteでコミット失敗を再現する
SQLiteでも `DEFERRABLE INITIALLY DEFERRED` を指定すると、外部キーの検査をコミット時まで遅らせられます。次のコードでは存在しないプロジェクトID `999` を参照するタスクを作り、スコープの異なる2つのルートで結果を比べます。 [SQLiteの遅延外部キー制約](https://www.sqlite.org/foreignkeys.html#fk_deferred)

```python:main.py
from typing import Annotated

from fastapi import Depends, FastAPI, Request
from fastapi.responses import JSONResponse
from sqlalchemy import ForeignKey, create_engine, event
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column, sessionmaker
from sqlalchemy.pool import StaticPool

app = FastAPI()
engine = create_engine(
    "sqlite://",
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)
SessionLocal = sessionmaker(engine)


@event.listens_for(engine, "connect")
def enable_foreign_keys(connection, _):
    connection.execute("PRAGMA foreign_keys=ON")


class Base(DeclarativeBase):
    pass


class Project(Base):
    __tablename__ = "projects"
    id: Mapped[int] = mapped_column(primary_key=True)


class Task(Base):
    __tablename__ = "tasks"
    id: Mapped[int] = mapped_column(primary_key=True)
    project_id: Mapped[int] = mapped_column(
        ForeignKey("projects.id", deferrable=True, initially="DEFERRED")
    )


Base.metadata.create_all(engine)


def get_write_session():
    with SessionLocal.begin() as session:
        yield session


@app.exception_handler(IntegrityError)
async def handle_integrity_error(request: Request, exc: IntegrityError):
    return JSONResponse(status_code=409, content={"detail": "DB constraint violation"})


def insert_task(session: Session):
    task = Task(project_id=999)
    session.add(task)
    session.flush()
    print("flush OK")
    return {"id": task.id}


@app.post("/tasks/function", status_code=201)
def create_task_function(
    session: Annotated[Session, Depends(get_write_session, scope="function")],
):
    return insert_task(session)


@app.post("/tasks/request", status_code=201)
def create_task_request(
    session: Annotated[Session, Depends(get_write_session)],
):
    return insert_task(session)
```

```bash
pip install 'fastapi>=0.121.0' 'sqlalchemy>=2.0,<2.1' uvicorn
uvicorn main:app
```

別のターミナルから順番にリクエストを送ります。

```bash
curl -i -X POST http://127.0.0.1:8000/tasks/function
curl -i -X POST http://127.0.0.1:8000/tasks/request
```

| ルート | クライアントが受け取るステータス | サーバー側の処理 |
| --- | --- | --- |
| `/tasks/function` | `409 Conflict` | `flush OK` の後でコミットに失敗し、例外ハンドラーがレスポンスを返す |
| `/tasks/request` | `201 Created` | `flush OK` の後に `201` を送信してからコミットに失敗する |

どちらのルートでもコミットに失敗するため、タスクは保存されません。このサンプルでは `IntegrityError` をHTTPレスポンスに変換するときのステータスを `409` にしています。
:::

:::message
業務上のエラーで更新を取り消したい場合は、`raise HTTPException(...)` などで例外を送出します。更新後に `return JSONResponse(status_code=400, ...)` でエラーレスポンスを返しても、エンドポイントの処理は正常に終了するため、この構成ではコミットします。
:::

## SSE配信の `yield` と依存関数の `yield`

SSE（Server-Sent Events）ではサーバーがイベントを少しずつ送ります。`StreamingResponse` を使う例では、`yield` で渡す値がレスポンスの本文になります。冒頭の例と同じ `app` に、次のルートを追加できます。

```python
from fastapi.responses import StreamingResponse


def event_stream():
    yield "data: first\n\n"
    yield "data: second\n\n"


@app.get("/events")
def read_events():
    return StreamingResponse(event_stream(), media_type="text/event-stream")
```

`read_events()` が戻ると、`StreamingResponse` は `event_stream()` が返したジェネレーターからイベントを順に取り出します。1つ目の `yield` の続きが実行されるのは、配信中に次のイベントを取り出すときです。SSE配信でも、`Depends()` の `scope` が決めるのは、依存関数を後処理のために再開するタイミングです。 [FastAPIの `StreamingResponse`](https://fastapi.tiangolo.com/advanced/custom-response/#streamingresponse)

### SSE配信でのスコープの選び方

配信が数十秒続くこともあるので、配信中に同じDBセッションが必要かどうかで、セッションを渡す依存関数の `scope` を選びます。

- 配信前にだけDBを使うなら `scope="function"` を指定します。たとえば、エンドポイントでDBからプロンプトを文字列として取り出し、その文字列をジェネレーターに渡してLLMの応答を配信する場合です。依存関数は配信を始める前にセッションを閉じられます。
- 配信中も同じセッションを使うなら `scope="request"` を指定します。たとえば、ジェネレーターがDBの行を少しずつ読みながらイベントを送る場合、配信中もセッションを使えます。トランザクションが開いている間はDB接続も保持されます。

[FastAPIのストリーミング時の挙動](https://fastapi.tiangolo.com/advanced/advanced-dependencies/#dependencies-with-yield-and-streamingresponse-technical-details)

エンドポイント内でDBを読み、外部APIの呼び出しを `await` してから `StreamingResponse` を返す場合、`scope="function"` でも依存関数の後処理はエンドポイントが値を返した後です。外部APIの応答を待つ間にDB接続をプールへ返したい場合は、APIを呼び出す前に読み取り用の `with` ブロックを抜けるなどして、トランザクションを終えておきます。 [SQLAlchemyのセッションとDB接続](https://docs.sqlalchemy.org/en/20/orm/session_basics.html#what-does-the-session-do)

## まとめ

- `yield` を使う依存関数では `scope="request"` がデフォルトです。後処理はレスポンスの送信完了後に実行されます。
- `yield` の後でDB更新をコミットし、その成否をHTTPステータスに反映したいなら `scope="function"` を指定します。
- SSEで配信前にDB処理が終わるなら `scope="function"`、配信中も同じセッションが必要なら `scope="request"` です。

## 補足1 FastAPIのバージョンによる違い

- **0.106.0より前**は、レスポンスを送り終えた後に `yield` の後処理が実行されていました。
- **0.106.0** では、後処理をレスポンスの送信前に移しました。DB接続などのリソースを、レスポンスを送り終えるまで保持し続けるのを避けるためです。この順序では、後処理で起きた例外もレスポンスに反映できました。 [FastAPI 0.106.0のリリースノート](https://fastapi.tiangolo.com/release-notes/#01060-2023-12-25)
- **0.118.0** では、後処理をレスポンスの送信完了後に戻しました。SSEなどで `StreamingResponse` を使う場合、配信が終わるまで依存関数が渡したDBセッションなどを使えるようにするためです。 [FastAPIのストリーミング時の挙動](https://fastapi.tiangolo.com/advanced/advanced-dependencies/#dependencies-with-yield-and-streamingresponse-technical-details)
- **0.121.0** で `scope="function"` が追加され、レスポンスの送信前に後処理を実行する順序も選べるようになりました。省略時は `scope="request"` で、後処理は送信完了後です。 [FastAPIの `yield` と `scope` の解説](https://fastapi.tiangolo.com/advanced/advanced-dependencies/#dependencies-with-yield-and-scope)

## 補足2 依存関数で複数回 `yield` するとどうなる？

`Depends()` で使う依存関数は、1回の実行で `yield` にちょうど1回到達する必要があります。たとえば、次の関数を `Depends(get_value)` で依存関数として使うとどうなるでしょうか。 [FastAPIの `yield` を使う依存関数](https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/)

```python
def get_value():
    yield "A"
    yield "B"
    yield "C"
```

最初に `"A"` がエンドポイントの引数に渡ります。エンドポイントが正常に値を返し、FastAPIが後処理のために依存関数を再開すると、2つ目の `yield` に達したところで `RuntimeError: generator didn't stop` が発生します。デフォルトの `scope="request"` で `200 OK` を返すルートなら、このエラーが出るのは送信を終えた後です。

SSEの配信用ジェネレーターは、`StreamingResponse` が次のデータを取り出すたびに続きから実行されます。たとえば `"data: A\n\n"`、`"data: B\n\n"`、`"data: C\n\n"` を順に `yield` すれば、3つのイベントを配信できます。 [FastAPIの `StreamingResponse` の解説](https://fastapi.tiangolo.com/advanced/custom-response/#streamingresponse)
