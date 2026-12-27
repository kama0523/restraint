# プロジェクト要件

## 1. 概要

### アプリ名

つづく貯金（package名は`gambling`）。根拠：`README.md`、`app/layout.tsx`、`app/login/page.tsx`、`package.json`。

### 目的

自炊・運動・読書などを続けたい個人が、習慣の達成を記録し、達成ごとに設定した金額を積み上げて成果を実感できるようにする。毎日の継続を難しく感じる問題に対し、貯金相当額・目標進捗・履歴の可視化で支援する。金額は記録上の貯金額であり、銀行への入金や決済処理はない。

根拠：`README.md`、`app/(app)/page.tsx`、`app/(app)/actions.ts`。

### 主な利用者

習慣を継続し、欲しいものや旅行などへの貯金を記録したい個人（READMEの説明）。現在はSupabaseに作成済みのアカウントが必要で、READMEは管理画面でのユーザー作成を案内する。年齢層、公開範囲、実際の利用者数は要確認。

### 調査範囲・状態判定

- 調査日：2026-10-14（日本時間）。コード・SQL・型・README・設定を静的に確認。
- Supabase Dashboard・実DB・本番画面にはアクセスしていない。テーブルの記載はリポジトリ上の定義であり、実DBへの適用確認ではない。
- 環境変数の値は読んでいない。コードにある変数名は`NEXT_PUBLIC_SUPABASE_URL`、`NEXT_PUBLIC_SUPABASE_ANON_KEY`（`lib/supabase/server.ts`、`lib/supabase/proxy.ts`）。
- `verified`：対象機能についてテストまたは具体的な操作結果を確認できる。`implemented`：UI・処理が接続されているが動作検証の証拠はない。`in_progress`：一部実装のみ。`not_started`：必要性が明記された将来機能で実装なし。`unknown`：判断できない。
- 利用者からアプリが動作中と説明されているが、機能別の確認手順・結果は不明。前の作業でlint・型検査を含むbuildは成功しているが、これを各機能の動作検証とは扱わない。
- 自動テストファイル・テスト用スクリプト・ローカルIssue資料・明示的なTODO/FIXMEは確認できない。外部Issue管理は未確認。本作業ではテストやビルドを新規実行していない。
- `project-spec.md`は過去の静的調査資料。そこにある提案・受入条件は検証結果や承認済み開発予定とは扱わず、本書では現在のコードを根拠にする。
- 集計：現在の機能は14件（すべて`implemented`）、追加・改善候補として部分実装1件（F-15、採用は要確認）、`verified`は0件。

### 画面・バックエンド構成

Next.js 16.2.9 App Router / React 19.2.4 / TypeScript / Tailwind CSS 4 / Supabase。エントリーとなる共通レイアウトは`app/layout.tsx`。`(app)`はURLに含まれないRoute Group。

| URL | 画面 | 根拠 |
|---|---|---|
| `/login` | メール・パスワードのログイン | `app/login/page.tsx` |
| `/` | 今日の達成、累計、継続日数、目標、簡易グラフ | `app/(app)/page.tsx` |
| `/settings` | 習慣・目標の管理、ログアウト | `app/(app)/settings/page.tsx` |
| `/settings?onboarding=1` | 最初の習慣を登録する表示モード | `app/(app)/settings/page.tsx` |
| `/calendar?month=YYYY-MM` | 月別カレンダーと日別内訳。指定なしは今月 | `app/(app)/calendar/page.tsx` |
| `/chart` | 累計の詳細グラフ・全目標一覧 | `app/(app)/chart/page.tsx` |

独自の`/api/*`・Route Handlerは確認できない。取得はServer Componentsから`lib/data.ts`、更新はServer ActionsからSupabase SDKを利用する。主なActionは`signIn`、`signOut`、`toggleHabitToday`、`addHabit`、`deleteHabit`、`addGoal`、`deleteGoal`。外部連携はSupabase認証・データAPI。現在のCloudflare設定・依存関係は削除済みで、利用中のホスティングは要確認。

## 2. 現在の機能

### F-01 ログイン

- 説明: 登録済みのメール・パスワードで認証する。
- 状態: implemented
- 根拠:
  - `app/login/page.tsx`
  - `app/login/actions.ts`
  - `lib/supabase/server.ts`
- 現在確認できること: `/login`のフォームが`signIn`へ接続され、成功時は`/`、失敗時はエラー付き`/login`へ移動する。
- 不足または要確認: 実アカウントでの成功・失敗操作は未確認。新規登録・パスワード再設定のUIはなく、今後必要かは要確認。

### F-02 セッション更新・画面アクセス制御

- 説明: Cookieを使って認証状態を確認し、保護対象画面へのアクセスを制御する。
- 状態: implemented
- 根拠:
  - `middleware.ts`
  - `lib/supabase/proxy.ts`
  - `lib/supabase/server.ts`
- 現在確認できること: `auth.getUser`を呼び、未認証なら`/login`、認証済みでログイン画面を開くと`/`へ移動する。静的リソースはmatcherの対象外。
- 不足または要確認: セッション期限切れ・更新・リダイレクト時のCookie維持は未確認。middlewareとexperimental-edge設定の今後の扱いは要確認。

### F-03 ログアウト

- 説明: 通常の設定画面から認証セッションを終了する。
- 状態: implemented
- 根拠:
  - `app/(app)/settings/page.tsx`
  - `app/(app)/actions.ts`
- 現在確認できること: フォームが`signOut`を呼び、Supabaseログアウト後に`/login`へ移動する。
- 不足または要確認: 返却エラーを検査していない。初回設定モードにはログアウト欄がない。実際のセッション終了は未確認。

### F-04 最初の習慣の設定

- 説明: 有効な習慣がない利用者を習慣登録へ案内する。
- 状態: implemented
- 根拠:
  - `app/(app)/page.tsx`
  - `app/(app)/settings/page.tsx`
  - `app/(app)/settings/_components/habits-form.tsx`
  - `app/(app)/settings/actions.ts`
- 現在確認できること: ホームで有効習慣0件なら`/settings?onboarding=1`へ移動し、登録後はホームへ戻る。全習慣無効化後も同じ条件で案内される。
- 不足または要確認: 取得エラーも空配列として扱うため、障害と未登録を区別できない。実操作は未確認。

### F-05 複数習慣の追加・一覧

- 説明: 習慣名と達成時の貯金額を複数登録する。
- 状態: implemented
- 根拠:
  - `app/(app)/settings/_components/habits-form.tsx`
  - `app/(app)/settings/actions.ts`
  - `lib/data.ts`
  - `lib/types.ts`
- 現在確認できること: 自由入力・6種類の候補名、名前1〜50文字、初期金額500円、画面の金額刻み100円。Actionは非負の有限数を整数に丸めて`habits`へ保存。有効習慣を作成順で表示し追加成功・入力不備・保存失敗の表示がある。
- 不足または要確認: Actionと画面の許容金額単位が異なる。習慣編集・復元・色変更のUIはない。実保存は未確認。

### F-06 習慣の削除と履歴保持

- 説明: 習慣を一覧から無効化し、過去の記録を保持する。
- 状態: implemented
- 根拠:
  - `app/(app)/settings/actions.ts`
  - `app/(app)/settings/_components/habits-form.tsx`
  - `lib/data.ts`
- 現在確認できること: `deleteHabit`は`habits.is_active=false`にする。記録取得は有効状態で絞らず、無効習慣の記録も集計・内訳に残る。
- 不足または要確認: 無効化の返却エラー未検査。当日記録済み習慣を無効化するとホームから取消できない。実データの保持は未検証。

### F-07 当日の達成記録・取消

- 説明: 習慣をタップして当日記録を保存し、再タップで取り消す。
- 状態: implemented
- 根拠:
  - `app/(app)/_components/today-choice.tsx`
  - `app/(app)/actions.ts`
  - `lib/date.ts`
  - `supabase/schema.sql`
- 現在確認できること: 有効な所有習慣を確認し、日本時間の当日で`habit_records`を追加・削除する。記録時の`habits.amount`を保存し、処理中は記録ボタンを無効化。同習慣・同日に一意制約がある。
- 不足または要確認: 書込エラーの表示・並行操作・部分失敗の検証なし。過去日編集処理はない。

### F-08 累計額・当日額の表示

- 説明: 達成記録の保存金額を集計する。
- 状態: implemented
- 根拠:
  - `app/(app)/page.tsx`
  - `lib/data.ts`
  - `lib/types.ts`
- 現在確認できること: 全記録の`amount`を累計に、日本時間の当日記録を当日額に合算。同日の複数習慣を合算し、無効習慣の履歴も含む。
- 不足または要確認: 実DBと画面の集計一致、取得障害時の表示は未検証。

### F-09 継続日数の表示

- 説明: 少なくとも1件の達成記録がある連続日数を表示する。
- 状態: implemented
- 根拠:
  - `lib/streak.ts`
  - `lib/date.ts`
  - `app/(app)/page.tsx`
- 現在確認できること: 同日の複数記録は1日。今日未記録なら昨日を起点として遡り、未記録日で停止。0円の記録も記録日として含む。
- 不足または要確認: 日付境界・連続と途切れのケースを検証したテストなし。旧抑制アプリ由来のコメントが残る。

### F-10 貯金目標の追加・一覧・削除

- 説明: 任意の目標名と金額を複数登録する。
- 状態: implemented
- 根拠:
  - `app/(app)/settings/_components/goals-form.tsx`
  - `app/(app)/settings/actions.ts`
  - `lib/data.ts`
- 現在確認できること: 画面は1円以上の整数入力。Actionは正の有限数を丸めて`savings_goals`へ保存。金額順で表示し未達成扱いの目標には削除ボタンがある。
- 不足または要確認: 削除Action自体は達成状態を制限せず返却エラーも未検査。目標金額のDB正数CHECKなし。小数の直接入力時の丸めは要確認。

### F-11 目標進捗・達成保存・追加案内

- 説明: 累計から目標の進捗と残額を計算し、達成日時を保存する。
- 状態: implemented
- 根拠:
  - `app/(app)/_components/goal-section.tsx`
  - `app/(app)/actions.ts`
  - `lib/data.ts`
  - `app/(app)/settings/page.tsx`
  - `app/(app)/settings/_components/goals-form.tsx`
  - `app/(app)/chart/page.tsx`
- 現在確認できること: ホームは達成日時未設定の最小目標を表示。記録切替時に到達した目標へ日時保存。最大の未達成目標に90%以上到達すると次目標の追加を案内。設定の概算日数は残額を有効習慣の平均設定額（丸め値）で割って切り上げ、平均0なら省略する。
- 不足または要確認: ホームは日時だけ、設定・詳細は日時または累計到達で達成判定する。到達済み目標の追加時には日時保存せず、取消で累計が下がっても日時は戻さない。統一ルール・概算日数の意味は要確認。

### F-12 貯金推移の簡易・詳細グラフ

- 説明: 記録日の累計額と目標線をSVGで表示する。
- 状態: implemented
- 根拠:
  - `app/(app)/_components/savings-chart.tsx`
  - `app/(app)/chart/page.tsx`
  - `app/(app)/chart/_components/detail-chart.tsx`
  - `lib/data.ts`
- 現在確認できること: 日単位で合算して累計を描く。簡易グラフはマウス・タッチで日付と額を表示し詳細へのリンクがある。簡易は達成済みと次目標、詳細は全目標の線を描く。空記録では説明を表示。記録日を等間隔に配置し欠損日は補完しない。
- 不足または要確認: 目標線の達成色は日時を参照するため目標一覧の判定と異なる場合がある。`/chart`の再検証は更新Actionsに明示されない。実表示・更新は未確認。

### F-13 月別カレンダー・日別内訳

- 説明: 月ごとの達成数・金額と選択日の達成内容を閲覧する。
- 状態: implemented
- 根拠:
  - `app/(app)/calendar/page.tsx`
  - `app/(app)/calendar/_components/calendar-grid.tsx`
  - `lib/calendar.ts`
  - `lib/data.ts`
- 現在確認できること: 今月または指定月を日曜始まりで表示。前後月へ移動し、日付選択で習慣名・保存金額を確認して閉じられる。未記録日は説明、当日は強調。閲覧専用。
- 不足または要確認: monthクエリの入力検証なし。月移動・不正月・無効習慣の履歴の表示は未検証。

### F-14 モバイル表示・共通ナビゲーション・PWA

- 説明: モバイル向けレイアウト、画面切替、ホーム画面追加の構成を提供する。
- 状態: implemented
- 根拠:
  - `app/layout.tsx`
  - `app/(app)/layout.tsx`
  - `app/(app)/_components/bottom-nav.tsx`
  - `app/_components/register-sw.tsx`
  - `public/manifest.json`
  - `public/sw.js`
- 現在確認できること: 今日・記録・設定の下部ナビ、safe area余白、日本語・円表示。manifestはstandaloneで`/`を起動。Service Workerは成功GETをキャッシュし通信失敗時に一致キャッシュを返す。
- 不足または要確認: 実端末でのインストール・表示は未確認。登録失敗を表示しない。キャッシュの対象制限・ユーザー分離・ログアウト時消去なし。未キャッシュ時の代替画面、オフライン書込同期はない。

## 3. 今後追加・改善する機能

コードに部分実装があるものだけを候補として記載する。採用予定・優先順位は不明で、作業が現在進行中であることも意味しない。既存機能の問題は各機能の「不足または要確認」と第5節に記載する。必要性が明記された未着手機能を確認できなかったため、`not_started`の項目は作らない。

### F-15 目標達成のお祝い表示

- 説明: 新規達成した目標をモーダルで知らせる表示の部分実装。
- 状態: in_progress
- 関連する既存実装:
  - `app/(app)/_components/goal-section.tsx`
  - `app/(app)/page.tsx`
  - `app/(app)/actions.ts`
- 期待する状態: 既存コンポーネント上は、新規達成IDに一致する目標について名前・金額を表示し、ボタンで閉じられる。現行仕様として採用するかは要確認。
- 不足しているもの: ホームが`newlyAchievedIds={[]}`を常に渡しており、新規達成IDを渡す経路がない。表示タイミング・再表示ルール・採用の決定と動作確認が不足。

## 4. データベース

SQLにはスキーマ名を省略した6つのアプリテーブル定義がある。以下はSupabaseの既定配置を前提に`public.*`と表記するが、実際のschema/search_pathと存在はDashboard未確認。現在の画面が直接クエリするのは`habits`、`habit_records`、`savings_goals`の3つ。旧形式の3つは現行アプリから直接利用されず、定義・移行用途として記載する。FK参照先としてSupabase管理の`auth.users`も確認できるが、アプリ定義6テーブルの件数には含めない。

「必須」はSQLのNOT NULLまたは主キーを意味し、フォームで入力が必須かとは異なる。実DBがSQLどおりかは要確認。

### public.habits

- 用途: 習慣名・達成時金額・有効状態。
- 関連する機能: F-04〜F-08、F-11、F-13
- 根拠:
  - `supabase/schema.sql`
  - `supabase/migrations/004_multiple_habits.sql`
  - `lib/types.ts`
  - `lib/data.ts`
  - `app/(app)/settings/actions.ts`

| カラム | 用途 | 必須か |
|---|---|---|
| id | uuid、識別子、自動生成 | 必須 |
| user_id | uuid、所有ユーザー | 必須 |
| name | text、習慣名、1〜50文字 | 必須 |
| amount | integer、達成時金額、初期500、0以上 | 必須 |
| color | text、色情報、初期emerald | 必須 |
| is_active | boolean、有効状態、初期true | 必須 |
| created_at | timestamptz、作成日時、初期now | 必須 |

- 主キー・関係・RLS・不明点: 主キー`id`。外部キー`user_id → auth.users.id`（ON DELETE CASCADE）。1習慣に複数のhabit_records。RLS有効、所有者のSELECT/INSERT/UPDATE/DELETEを許可。名前の重複制約なし。colorは取得されるが変更・色分けUIの用途は要確認。

### public.habit_records

- 用途: 習慣ごとの達成日と記録時点の金額。
- 関連する機能: F-06〜F-09、F-11〜F-13
- 根拠:
  - `supabase/schema.sql`
  - `supabase/migrations/004_multiple_habits.sql`
  - `lib/types.ts`
  - `lib/data.ts`
  - `app/(app)/actions.ts`

| カラム | 用途 | 必須か |
|---|---|---|
| id | uuid、識別子、自動生成 | 必須 |
| habit_id | uuid、達成した習慣 | 必須 |
| user_id | uuid、所有ユーザー | 必須 |
| date | date、達成日 | 必須 |
| amount | integer、記録時金額、0以上 | 必須 |
| created_at | timestamptz、作成日時、初期now | 必須 |

- 主キー・関係・RLS・不明点: 主キー`id`。FKは`habit_id → habits.id`、`user_id → auth.users.id`（ともにCASCADE）。`unique(habit_id,date)`、user_id/date索引。RLS有効、所有者のSELECT/INSERT/DELETE、UPDATEポリシーなし。habit_id側とuser_id側の所有者一致を保証するDB条件はない。Actionでは所有習慣を確認する。

### public.savings_goals

- 用途: 貯金目標と達成日時。
- 関連する機能: F-10〜F-12、F-15
- 根拠:
  - `supabase/schema.sql`
  - `lib/types.ts`
  - `lib/data.ts`
  - `app/(app)/settings/actions.ts`

| カラム | 用途 | 必須か |
|---|---|---|
| id | uuid、識別子、自動生成 | 必須 |
| user_id | uuid、所有ユーザー | 必須 |
| target_amount | integer、目標金額 | 必須 |
| title | text、目標名 | 任意（NULL可） |
| achieved_at | timestamptz、達成日時 | 任意（NULL可） |
| created_at | timestamptz、作成日時、初期now | 必須 |

- 主キー・関係・RLS・不明点: 主キー`id`、FK`user_id → auth.users.id`（CASCADE）。習慣・記録への直接FKなし。RLS有効、所有者のSELECT/INSERT/UPDATE/DELETE。user_id/target_amount索引。DBの正数CHECKなし。達成日時を解除する処理なし。

### public.settings

- 用途: 旧積立・抑制設定。004移行が初期習慣作成に参照する。
- 関連する機能: 現行画面で直接利用なし。F-05・F-07の移行入力。
- 根拠:
  - `supabase/schema.sql`
  - `supabase/migrations/002_extended_settings.sql`
  - `supabase/migrations/003_daily_amount_default.sql`
  - `supabase/migrations/004_multiple_habits.sql`

| カラム | 用途 | 必須か |
|---|---|---|
| user_id | uuid、所有者、1ユーザー最大1行 | 必須（PK） |
| weekly_amount | integer、旧週額、新規初期3500 | 必須 |
| daily_amount | integer、旧日額、新規初期500 | 任意（NULL可） |
| savings_basis | text、weekly/daily、新規初期daily | 必須 |
| updated_at | timestamptz、更新日時、初期now | 必須 |
| addiction_label | text、旧対象行動。002で追加 | 任意（NULL可） |
| pledge | text、旧誓い。002で追加 | 任意（NULL可） |
| alternative_actions | text、旧代替行動。002で追加 | 任意（NULL可） |
| urge_timer_minutes | integer、旧タイマー分数、初期20。002で追加 | 任意（NULL可） |

- 主キー・関係・RLS・不明点: 主キー兼FK`user_id → auth.users.id`（CASCADE）。RLS有効、所有者のSELECT/INSERT/UPDATE、DELETEポリシーなし。002追加カラムはschema.sql単体にはない。既存環境は追加方法・003適用により初期値が異なる可能性があり要確認。旧設定の現行用途は移行以外不明。

### public.daily_records

- 用途: 旧形式の日次記録。004移行がwent以外をhabit_recordsへ移す。
- 関連する機能: 現行画面で直接利用なし。F-07の移行入力。
- 根拠:
  - `supabase/schema.sql`
  - `supabase/migrations/004_multiple_habits.sql`

| カラム | 用途 | 必須か |
|---|---|---|
| id | uuid、識別子、自動生成 | 必須 |
| user_id | uuid、所有ユーザー | 必須 |
| date | date、記録日 | 必須 |
| status | text、avoided/resisted/went | 必須 |
| daily_amount | integer、旧日額、初期0 | 必須 |
| memo | text、メモ | 任意（NULL可） |
| created_at | timestamptz、作成日時、初期now | 必須 |
| updated_at | timestamptz、更新日時、初期now | 必須 |

- 主キー・関係・RLS・不明点: 主キー`id`、FK`user_id → auth.users.id`（CASCADE）、unique(user_id,date)、user_id/date索引。1日次記録にregret_notes最大1件。RLS有効、所有者のSELECT/INSERT/UPDATE/DELETE。移行元データがあるか不明。対象習慣のない利用者の記録は004のJOINに一致しない。

### public.regret_notes

- 用途: 旧後悔メモ。SQLコメントはwentの日次記録向けと説明する。
- 関連する機能: 現行の画面・Actionで利用を確認できない。
- 根拠:
  - `supabase/schema.sql`
  - `supabase/migrations/002_extended_settings.sql`

| カラム | 用途 | 必須か |
|---|---|---|
| id | uuid、識別子、自動生成 | 必須 |
| daily_record_id | uuid、対応日次記録、一意 | 必須 |
| user_id | uuid、所有ユーザー | 必須 |
| amount_spent | integer、使用額、初期0 | 必須 |
| amount_lost | integer、損失額、初期0 | 必須 |
| reason | text、理由、許容値制約あり | 必須 |
| reason_detail | text、理由詳細 | 任意（NULL可） |
| feeling | text、気持ち | 任意（NULL可） |
| next_action | text、次の行動 | 任意（NULL可） |
| free_memo | text、自由メモ | 任意（NULL可） |
| created_at | timestamptz、作成日時、初期now | 必須 |

- 主キー・関係・RLS・不明点: 主キー`id`。FK`daily_record_id → daily_records.id`、`user_id → auth.users.id`（CASCADE）。RLS有効、所有者のSELECT/INSERT/UPDATE/DELETE。理由はschemaで暇/ストレス/給料日/誘われた/その他、002で不安/衝動的に/周りに流された/習慣を追加。親のstatus=wentと所有者一致を保証する制約はない。保持目的・現行利用は要確認。

### auth.users（Supabase管理、参照のみ）

- 用途: ログイン用ユーザー。F-01〜F-03、およびデータ所有者に関連。
- 根拠: `supabase/schema.sql`、`app/login/actions.ts`、`lib/supabase/server.ts`。
- 確認できるカラム: 外部キー参照先の`id`のみ。完全なカラム構成・必須条件・RLS・認証設定はリポジトリから不明。認証入力のemail/passwordから内部スキーマを推測しない。

### 移行・データ分離の比較ポイント

- `002`はsettings追加カラムと理由の許容値拡張、`003`は旧初期値変更、`004`は複数習慣テーブル作成と旧記録移行。
- 全アプリテーブルにRLS有効化と`auth.uid() = user_id`のポリシー定義がある。実DBでの適用・直接データAPI経由の拒否動作は未検証。
- 現行取得・更新ではログインユーザー確認とuser_id条件がある（`lib/data.ts`、両Actions）。RLS適用だけでhabit_recordsと親習慣の所有者一致まで保証する定義ではない。
- schemaと004は同名ポリシーを作成するため、実行順・再実行条件に注意が必要。新規環境と既存環境の適用済み履歴は要確認。
- TypeScriptにはHabit、HabitRecord、HabitRecordWithHabit、SavingsGoalを定義。旧3テーブルの現行型はない。型の存在だけで実DB一致とは判断しない。

## 5. 要確認事項

- 各機能の具体的な操作確認結果・テストの証拠がない。人間は確認日、環境、操作手順、期待結果、実結果、対象機能IDを追記する。これが揃った機能だけをverifiedへ変更する。
- Supabaseの実テーブル配置、カラム・制約・RLS、適用済みmigrationとSQLの差分は不明。旧3テーブルの実在、保全方針、移行漏れの有無を確認する。
- 目標の達成判定がホームと設定・詳細で異なる。追加時の判定、取消時に達成を維持するか、達成済み削除を許すかの仕様を人間が決める（F-10、F-11）。
- F-15のお祝い表示を採用するか、表示タイミング・再表示ルールを決める。部分実装は将来の採用を保証しない。
- 書込・削除・ログアウトの返却エラー未検査、取得失敗を空データ扱いする箇所の利用者向け表示方針が未決定（各Action、ホーム・設定・カレンダー）。並行操作・部分失敗も未検証。
- 無効化済み習慣の当日記録を訂正できなくなる現状を許容するか、復元・編集が必要かは要確認。READMEは設定額変更時の履歴保持を説明するが、編集UIはない。
- 設定額の許容単位・上限、Actionの丸め、DB正数制約、monthクエリ検証の受入条件は要確認。
- 目標の概算日数を平均設定額で計算する意図は不明。説明・計算方法の合意が必要。
- PWAの実端末対応、オフライン閲覧範囲、キャッシュ対象、ログアウト・アカウント切替時のキャッシュの扱いは要確認。オフライン記録同期は実装されていないが、必要な将来機能とは断定しない。
- 他ユーザーのデータアクセス拒否を実DBで確認する必要がある。親子のuser_id一致制約、キャッシュ経由の情報表示についても未検証。
- 更新後の詳細グラフの鮮度、期間を跨ぐ日付処理、モバイルレイアウトは未検証。
- 旧設定のpledge/alternative_actions/urge_timer_minutes、regret_notes、習慣colorの現行用途は不明。旧スキーマの存在からタイマー・後悔メモ等を現行機能には数えない。
- 現在のホスティング、配備・バックアップ・運用手順は不明。Cloudflareは利用していないとの利用者説明がある。
- `.env.local.example`はローカルにあるがGit追跡対象ではなく、READMEのコピー手順が新規チェックアウトで使えるか要確認。値は読んでいない。
- 外部Issue管理、未公開ロードマップ、今後の機能の採否・優先順位・締切は不明。人間が確定した要件だけを第3節へ追記する。
- 既存`project-spec.md`との文書運用（どちらを更新の基準とするか）は要確認。本書の機能IDは独立したF-01〜F-15で、旧文書のID番号と同一とは限らない。
