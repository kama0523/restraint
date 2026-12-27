# プロジェクト概要

## この文書の位置付け

- 調査日：2026-10-08（日本時間）。現在のリポジトリを静的に調査した後付けの仕様・要件整理。
- 根拠：`README.md`、`app/`、`lib/`、`supabase/`、PWA・ビルド・配備設定。
- 「確定」は現在のコードから機能の存在・振る舞いを確認できることを表す。動作試験合格や本番での完成を表さない。
- 「要確認」は仕様の選択が必要、実装の接続が欠ける、または環境依存で確認できない項目を表す。
- 完了条件は今後の進捗管理で使う受入条件であり、本調査で達成を検証したものではない。
- 実DB、Supabase管理画面、稼働中の画面は未確認。DBはSQL上の定義を記載する。秘密情報の値は記載しない。
- 初回調査ではアプリコード・DB・外部環境は変更していない。
- 2026-10-14追記：利用者から未使用と確認された配備設定・依存関係の削除に合わせ、外部連携と要確認事項を更新した。

## アプリの目的

「つづく貯金」は、続けたい習慣に達成時の貯金額を設定し、毎日の達成を記録することで、行動の継続と貯金相当額の積み重ねを可視化するアプリである。表示金額は記録上の金額であり、銀行への入金や決済を実行しない（`README.md`、`app/(app)/actions.ts`）。

## 想定ユーザー

自炊、運動、読書、早起きなどの習慣を継続し、目標のための貯金記録を付けたい個人（READMEの説明に基づく）。利用にはSupabaseに登録済みのアカウントが必要。一般利用者向けの新規登録画面はなく、READMEでは管理画面でのユーザー作成を案内している。

## 主な利用シーン

1. 登録済みのメールアドレス・パスワードでログインする。
2. 最初の習慣と達成時の金額を設定する。
3. 必要に応じて複数の習慣と貯金目標を追加する。
4. 今日できた習慣をタップし、誤った記録はもう一度タップして取り消す。
5. 累計額・今日の金額・継続日数・目標進捗を確認する。
6. グラフや月別カレンダーで達成履歴を振り返る。

主要機能は認証、初回設定、習慣の追加・非表示化、当日の記録・取消、集計、目標管理、グラフ、カレンダー、PWAである。日本語表示・円表示・日本時間の日付を採用する。

# プロジェクトのゴール

登録済みユーザーが自分の習慣と達成時の金額を設定し、当日の達成を記録・取り消しでき、その結果を貯金の累計額・当日額・継続日数・目標進捗・グラフ・カレンダーで一貫して確認できる状態を、このプロジェクトの完成状態とする。習慣を一覧から削除しても過去の達成履歴と記録時点の金額が保持され、他ユーザーの情報を閲覧・変更できないことを含む。

モバイル向けの画面とPWAの起動導線が利用でき、必要な認証・DB・配備設定の下で上記の操作が成立することも含む。ただし、PWAのオフライン範囲、目標達成の扱いなど、以下の要確認事項にある未決定部分は、方針を確認してから完成判定に用いる。

このゴールは既存実装の範囲を文章化したもの。新規登録、パスワード再設定、習慣の編集・復元、過去日の記録編集、実送金などは現在の利用画面・処理から確認できず、完成条件に追加しない。

# 機能要件

## 各機能

進捗管理で参照できるよう、暫定機能IDを付与する。独自の`/api/*`や`route.ts`は存在せず、更新処理はNext.js Server Actions、取得処理は`lib/data.ts`経由でSupabaseへアクセスする。「関連API」にはこの実際の処理名を記載する。

### F01 ログイン・認証状態による遷移

- 機能ID：F01
- 状態：確定
- 機能名：ログイン・認証状態による遷移
- 概要：登録済みユーザーがメールアドレス・パスワードでログインし、認証状態に応じて画面へのアクセスを制御する。
- 関連する画面：`/login`、アプリ内の全画面。
- 関連するAPI：`signIn`、Supabase `auth.signInWithPassword` / `auth.getUser`、`updateSession`。
- 関連するDBテーブル：Supabase管理の`auth.users`。
- 根拠：`app/login/page.tsx`、`app/login/actions.ts`、`middleware.ts`、`lib/supabase/proxy.ts`、`lib/supabase/server.ts`。
- 完了条件：
  - ログイン画面でメールアドレスとパスワードを入力できる。
  - 正しい認証情報でホームへ進める。習慣未登録の場合は初回設定へ進める。
  - 誤った情報ではログインできず、画面に認証エラーを表示する。
  - 未認証の利用者が保護対象画面にアクセスするとログイン画面へ移動する。
  - ログイン済みでログイン画面にアクセスするとホームへ移動する。
  - セッションが有効な間、画面移動でも認証状態を維持できる。

### F02 ログアウト

- 機能ID：F02
- 状態：確定
- 機能名：ログアウト
- 概要：通常の設定画面からセッションを終了する。
- 関連する画面：`/settings`、`/login`。
- 関連するAPI：`signOut`、Supabase `auth.signOut`。
- 関連するDBテーブル：Supabase認証（アプリ独自テーブルの更新なし）。
- 根拠：`app/(app)/actions.ts`、`app/(app)/settings/page.tsx`。
- 完了条件：
  - 通常の設定画面でログアウトを実行できる。
  - 正常終了後にログイン画面へ移動する。
  - ログアウト後、保護対象画面を認証なしで利用できない。

### F03 最初の習慣の設定

- 機能ID：F03
- 状態：確定
- 機能名：初回設定
- 概要：有効な習慣がない場合、最初の習慣名と金額を登録する画面へ案内する。初回ログインに限らず、全習慣が無効になった場合も対象。
- 関連する画面：`/` → `/settings?onboarding=1`。
- 関連するAPI：`getHabits`、`addHabit`。
- 関連するDBテーブル：`habits`。
- 根拠：`app/(app)/page.tsx`、`app/(app)/settings/page.tsx`、`app/(app)/settings/_components/habits-form.tsx`。
- 完了条件：
  - 有効な習慣がないユーザーがホームを開くと初回設定へ案内される。
  - 習慣名と金額を入力し、「これで始める」で保存できる。
  - 保存成功後にホームへ移動し、登録した習慣を記録できる。
  - 入力不備・保存失敗を表示できる。
  - 初回設定表示では貯金目標とログアウトのセクションが表示されない（現状の表示仕様。導線の妥当性はQ14）。

### F04 習慣の追加・一覧表示

- 機能ID：F04
- 状態：確定
- 機能名：習慣の追加・一覧表示
- 概要：複数の習慣名と達成時の金額を登録し、有効な習慣を作成順で表示する。
- 関連する画面：`/settings`、`/`。
- 関連するAPI：`addHabit`、`getHabits`。
- 関連するDBテーブル：`habits`。
- 根拠：`app/(app)/settings/actions.ts`、`app/(app)/settings/_components/habits-form.tsx`、`lib/data.ts`。
- 完了条件：
  - 自由入力または「自炊・運動・読書・早起き・勉強・家事」の候補で習慣名を指定できる。
  - 空白を除いた1〜50文字の名前と0円以上の金額で習慣を保存できる。
  - 複数の習慣を追加し、設定・ホームに名前と金額を表示できる。
  - 通常追加後に成功メッセージを表示し、入力不備やDB保存失敗を表示できる。
- 金額の現状：初期値500円、画面の入力刻み100円。Server Actionは有限の非負数を受け付け整数へ四捨五入する。許容単位の一致はQ07。

### F05 習慣の削除（無効化）と履歴保持

- 機能ID：F05
- 状態：確定
- 機能名：習慣の削除（無効化）
- 概要：設定画面の「削除」は物理削除ではなく`is_active=false`への更新。過去の履歴は保持する。
- 関連する画面：`/settings`、`/`、`/calendar`、`/chart`。
- 関連するAPI：`deleteHabit`、`getHabits`、`getHabitRecords`。
- 関連するDBテーブル：`habits`、`habit_records`。
- 根拠：`app/(app)/settings/actions.ts`、`lib/data.ts`。
- 完了条件：
  - 習慣を削除すると設定・ホームの有効習慣一覧から消える。
  - 削除した習慣は新たな当日の達成記録の対象にならない。
  - 削除前の記録と金額は累計・グラフ・カレンダーに残る。
  - 全習慣を削除した後にホームを開くと初回設定へ進む。
- 復元・編集のUIはない。当日記録済み習慣を無効化すると、その記録の取消導線もなくなる（Q09）。

### F06 当日の達成記録・取り消し

- 機能ID：F06
- 状態：確定
- 機能名：当日の達成記録・取り消し
- 概要：有効な習慣をタップして当日の達成を保存し、再タップで削除する。記録時点の習慣の金額を履歴へ保存する。
- 関連する画面：`/`。
- 関連するAPI：`toggleHabitToday`、`getHabitRecords`。
- 関連するDBテーブル：`habits`、`habit_records`、達成判定時の`savings_goals`。
- 根拠：`app/(app)/actions.ts`、`app/(app)/_components/today-choice.tsx`、`lib/date.ts`。
- 完了条件：
  - 今日の各習慣に達成状態と設定金額が表示される。
  - 未記録の習慣をタップするとチェックが付き、当日額・累計額へ記録時の金額が加算される。
  - 記録済みの習慣をタップするとチェックと記録が消え、当日額・累計額からその記録の金額が減る。
  - 同日に複数の習慣を記録でき、同一習慣・同一日の記録は重複しない。
  - 再表示後も保存済み状態を確認できる。
  - 処理中は習慣の記録ボタンが無効になる。
  - 記録日にはサーバーのタイムゾーンに依存しない日本時間の当日を使う。
- 過去日・未来日を指定する記録APIや画面はない。書込失敗・並行操作の扱いはQ05。

### F07 貯金額・継続日数の集計

- 機能ID：F07
- 状態：確定
- 機能名：貯金額・継続日数の集計
- 概要：ユーザーの全達成記録の保存金額を合算し、累計額・当日額・連続記録日数を表示する。
- 関連する画面：`/`（累計は設定・詳細グラフでも利用）。
- 関連するAPI：`getHabitRecords`、ローカル計算`currentStreak`。
- 関連するDBテーブル：`habit_records`。
- 根拠：`app/(app)/page.tsx`、`lib/streak.ts`、`lib/date.ts`。
- 完了条件：
  - 累計は全記録の`amount`の合計、当日額は日本時間の当日の記録合計と一致する。
  - 同日に複数の達成があっても継続日数は1日として数える。
  - 1件以上の記録がある連続日を数える。今日が未記録なら昨日を起点とし、途中の未記録日で停止する。
  - 0円の習慣でも達成記録があれば継続日数へ含まれる。
  - 記録追加・取消後の表示が保存データと一致する。

### F08 貯金目標の登録・一覧・削除

- 機能ID：F08
- 状態：確定
- 機能名：貯金目標の登録・一覧・削除
- 概要：任意の目標名と目標金額を複数登録し、金額の昇順で表示する。画面では未達成扱いの目標のみ削除できる。
- 関連する画面：`/settings`、`/`、`/chart`。
- 関連するAPI：`addGoal`、`deleteGoal`、`getSavingsGoals`。
- 関連するDBテーブル：`savings_goals`。
- 根拠：`app/(app)/settings/actions.ts`、`app/(app)/settings/_components/goals-form.tsx`、`lib/data.ts`。
- 完了条件：
  - 1円以上の整数金額と任意の名前で目標を追加できる。
  - 名前を省略しても金額を使った代替表示で識別できる。
  - 複数目標が金額の昇順で表示される。
  - 入力不備・DB保存失敗を表示できる。
  - 設定画面で未達成扱いの目標を削除し、ホーム・設定の一覧へ反映できる。
- 達成済み目標には画面の削除ボタンがないが、`deleteGoal`自体には達成済み削除を禁止する条件がない（Q08）。編集画面はない。

### F09 目標進捗・達成判定

- 機能ID：F09
- 状態：要確認
- 機能名：目標進捗・達成判定
- 概要：累計額に対する進捗と残額を表示し、当日の記録切替時に到達した目標へ達成日時を保存する。画面間で達成判定の条件が異なる。
- 関連する画面：`/`、`/settings`、`/chart`。
- 関連するAPI：`toggleHabitToday`、`markGoalAchieved`、`getSavingsGoals`。
- 関連するDBテーブル：`savings_goals`、`habit_records`、概算日数の計算に`habits`。
- 根拠：`app/(app)/actions.ts`、`lib/data.ts`、`app/(app)/_components/goal-section.tsx`、`app/(app)/settings/_components/goals-form.tsx`、`app/(app)/chart/page.tsx`。
- 完了条件（現在の接続済み処理から整理）：
  - ホームで達成日時未設定のうち最小金額の目標を表示し、進捗率は最大100%、残額は最低0円で表示する。
  - 目標がなければ設定への案内を表示する。
  - 未達成の最大金額の目標に90%以上到達すると、次の目標追加を案内する。
  - 当日の記録切替後、累計が到達した未達成目標に達成日時を保存し、ホームで達成済みのバッジを表示する。
  - 設定・詳細グラフで目標ごとの金額、達成表示、未達成の進捗・残額を確認できる。
  - 設定で未達成目標の概算日数を確認できる。計算は`ceil(残額 / 有効習慣の設定額の平均値を四捨五入した値)`。平均0円なら日数を表示しない。
- 最終的な完了判定には、到達済み目標の追加時と記録取消時の達成状態についてQ01の合意が必要。概算日数の意味はQ10。

### F10 貯金推移グラフ

- 機能ID：F10
- 状態：確定
- 機能名：貯金推移グラフ
- 概要：記録を日単位で合算し、記録日の累計をSVG折れ線・面で表示する。
- 関連する画面：`/`、`/chart`。
- 関連するAPI：`getHabitRecords`、`getSavingsGoals`。
- 関連するDBテーブル：`habit_records`、`savings_goals`。
- 根拠：`app/(app)/_components/savings-chart.tsx`、`app/(app)/chart/page.tsx`、`app/(app)/chart/_components/detail-chart.tsx`。
- 完了条件：
  - 記録がある場合、日付順の累計金額をグラフに表示できる。
  - 記録がない場合は説明を表示し、空のグラフを描かない。
  - ホームのグラフでマウス・タッチにより記録日と累計額を確認できる。
  - ホームに達成済み目標と次の未達成目標の線を、表示範囲内で重ねられる。
  - 記録があるホームから「詳しく見る」で詳細画面へ進める。
  - 詳細グラフで全目標の線と目標一覧を確認し、ホームへ戻れる。
- 横軸は記録日の点を等間隔に配置し、記録のない日は補完しない。詳細グラフにはツールチップや期間切替操作はない。

### F11 月別カレンダー・日別内訳

- 機能ID：F11
- 状態：確定
- 機能名：月別カレンダー・日別内訳
- 概要：指定月の達成数・合計金額と、選択日の達成習慣・保存金額を確認する。
- 関連する画面：`/calendar`、`/calendar?month=YYYY-MM`。
- 関連するAPI：`getHabitRecords`（月初以上、翌月初未満）、`buildMonthGrid`、`shiftMonth`。
- 関連するDBテーブル：`habit_records`、`habits`。
- 根拠：`app/(app)/calendar/page.tsx`、`app/(app)/calendar/_components/calendar-grid.tsx`、`lib/calendar.ts`。
- 完了条件：
  - 月指定がなければ日本時間の今月を表示する。
  - 前月・翌月へ移動できる。週は日曜始まりで当日を強調する。
  - 記録のある日に達成件数と保存金額の合計を表示する。
  - 日付を選択すると習慣名と記録金額の一覧を表示し、閉じることができる。
  - 未記録日には達成記録がない旨を表示する。
  - 無効化した習慣も過去の内訳に表示する。
- カレンダーは閲覧専用。月指定の入力検証はQ06。

### F12 共通ナビゲーション・モバイル表示

- 機能ID：F12
- 状態：確定
- 機能名：共通ナビゲーション・モバイル表示
- 概要：ログイン画面以外に下部ナビゲーションを表示し、今日・記録・設定を切り替える。
- 関連する画面：`/`、`/calendar`、`/settings`、`/chart`。
- 関連するAPI：なし（Next.jsの画面遷移）。
- 関連するDBテーブル：なし。
- 根拠：`app/(app)/layout.tsx`、`app/(app)/_components/bottom-nav.tsx`、`app/layout.tsx`、`app/globals.css`。
- 完了条件：
  - 下部の今日・記録・設定から対応画面に移動できる。
  - 対応するRouteでは現在のタブが強調される。`/chart`はどのタブも選択表示されない。
  - スマートフォンの表示幅で主要操作を利用でき、固定ナビゲーションが画面末尾の内容を隠さない。
  - 日本語・円の表示と、端末のsafe areaを考慮した余白を確認できる。

### F13 PWA起動・キャッシュ閲覧

- 機能ID：F13
- 状態：要確認
- 機能名：PWA起動・キャッシュ閲覧
- 概要：マニフェスト・アイコン・Service Workerを備え、GET通信成功時にキャッシュし、通信失敗時に一致するキャッシュを返す。
- 関連する画面：アプリ全体、起動URL`/`。
- 関連するAPI：ブラウザのService Worker / Cache API、`/sw.js`、`/manifest.json`。
- 関連するDBテーブル：直接利用なし。
- 根拠：`app/layout.tsx`、`app/_components/register-sw.tsx`、`public/manifest.json`、`public/sw.js`、`public/icons/`、`public/apple-touch-icon.png`。
- 完了条件（起動部分）：
  - 対応ブラウザ・配信環境でマニフェストとアイコンを取得できる。
  - ホーム画面へ追加し、アプリ名・アイコンでstandalone表示として起動できる。
  - Service Workerが登録される。
- オフライン閲覧の受入範囲はQ03で確定する。キャッシュ未取得の画面へのフォールバック、オフライン書込・後日同期の処理はない。

### F14 ユーザーごとのデータ分離

- 機能ID：F14
- 状態：確定
- 機能名：ユーザーごとのデータ分離
- 概要：取得・更新処理のユーザー条件とDBのRow Level Security（RLS）により所有データを分離する。
- 関連する画面：ログイン後の全画面。
- 関連するAPI：`getHabits`、`getHabitRecords`、`getSavingsGoals`、すべての更新Server Actions。
- 関連するDBテーブル：`habits`、`habit_records`、`savings_goals`、旧テーブルの`settings`、`daily_records`、`regret_notes`。
- 根拠：`lib/data.ts`、`app/(app)/actions.ts`、`app/(app)/settings/actions.ts`、`supabase/schema.sql`。
- 完了条件：
  - 別のユーザーでログインすると、そのユーザー自身の習慣・記録・目標だけが表示される。
  - 他ユーザーのIDを指定しても、他人の習慣・記録・目標を変更できない。
  - SQL定義どおりのRLSが実DBで有効で、権限外の読み書きが拒否される。
- 実DBの適用状況、習慣と記録の所有者整合性、ブラウザキャッシュについてはQ03・Q04・Q13。

### F15 目標達成のお祝い表示（接続未確認）

- 機能ID：F15
- 状態：要確認
- 機能名：目標達成のお祝い表示
- 概要：目標達成モーダルのコンポーネントはあるが、ホームから渡す`newlyAchievedIds`は常に空配列。現在の利用導線では表示されない。
- 関連する画面：ホーム内モーダル（独立Routeなし）。
- 関連するAPI：表示に必要な新規達成IDの連携はない。
- 関連するDBテーブル：表示情報の出所は`savings_goals`。
- 根拠：`app/(app)/_components/goal-section.tsx`、`app/(app)/page.tsx`。
- 完了条件（必要機能として採用するか要確認）：
  - 新たな目標達成をユーザーがモーダルで確認できる。
  - 達成した目標名・金額を確認し、ボタンで閉じられる。
- Q02で必要性と表示タイミングが決まるまでは完成必須機能として扱わない。

# 画面要件

`(app)`はRoute GroupでありURLに含まれない。独立した画面Routeは5つ、設定画面に初回設定の表示モードがある。

| 画面名 | URL / Route | 目的 | 主な表示内容 | 主な操作 | 関連機能 | 根拠 |
| --- | --- | --- | --- | --- | --- | --- |
| ログイン | `/login`、`?error=...` | 認証 | アプリ名、メール・パスワード入力、エラー | ログイン | F01 | `app/login/page.tsx` |
| 今日・ホーム | `/` | 今日の記録と全体の確認 | 累計額、当日額、継続日数、習慣チェック、目標進捗、貯金グラフ | 達成・取消、習慣追加へ移動、目標設定へ移動、グラフ詳細・カレンダーへ移動 | F03〜F07、F09、F10、F12、F15 | `app/(app)/page.tsx` |
| 設定 | `/settings` | 習慣・目標の管理 | 有効習慣一覧、追加フォーム、目標一覧・追加フォーム、エラー・追加成功表示 | 習慣追加・無効化、目標追加・未達成目標削除、ログアウト | F02、F04、F05、F08、F09、F12 | `app/(app)/settings/page.tsx` |
| 最初の習慣を登録 | `/settings?onboarding=1` | 最初の習慣の設定 | 初回向けの説明、習慣一覧・登録フォーム。目標・ログアウト欄は非表示 | 習慣登録、候補名の選択 | F03、F04、F12 | 設定ページと`habits-form.tsx` |
| 記録・カレンダー | `/calendar`、`?month=YYYY-MM` | 月別・日別の振り返り | 月、曜日、達成件数・金額、当日強調、選択日の内訳 | 前月・翌月移動、日付選択、内訳を閉じる | F11、F12 | `app/(app)/calendar/page.tsx` |
| 貯金の歩み・詳細 | `/chart` | 累計推移と全目標の確認 | 折れ線、金額・日付軸、目標線、目標一覧・達成状態・残額 | ホームへ戻る、下部ナビゲーション | F09、F10、F12 | `app/(app)/chart/page.tsx` |

設定の表示用クエリは`habit_error=1/db`、`habit_saved=1`、`goal_error=1/db`。モーダルや日別内訳は画面内表示で、独立したRouteではない。専用のエラー画面、管理画面、登録画面はリポジトリ内に確認できない。

# データ要件

## 現在のデータの扱い

現在の画面・Server Actionsが直接読み書きするアプリテーブルは`habits`、`habit_records`、`savings_goals`。TypeScriptモデルは`lib/types.ts`。保存金額は整数で、画面では円として扱う。記録の`date`は日付型、作成・達成日時は`timestamptz`。

### habits

- 用途：ユーザーが続けたい習慣と達成時の設定金額。
- 主なカラム：`id uuid`（PK、自動生成）、`user_id uuid`（必須）、`name text`（必須、1〜50文字）、`amount integer`（必須、初期500、0以上）、`color text`（必須、初期`emerald`）、`is_active boolean`（必須、初期true）、`created_at timestamptz`（初期now）。
- 関係：`user_id → auth.users.id`、1習慣に複数の`habit_records`。
- 補足：習慣名の重複を禁止する制約なし。削除UIは無効化。`color`の編集画面はない。
- 根拠：`supabase/schema.sql`、`004_multiple_habits.sql`、`lib/types.ts`。

### habit_records

- 用途：習慣ごとの達成日と記録時点の金額を保持する。
- 主なカラム：`id uuid`（PK）、`habit_id uuid`（必須FK）、`user_id uuid`（必須FK）、`date date`（必須）、`amount integer`（必須、0以上）、`created_at timestamptz`（初期now）。
- 関係：`habit_id → habits.id`、`user_id → auth.users.id`。親習慣・ユーザーの物理削除時はcascade。
- 制約：`unique(habit_id, date)`。`(user_id, date desc)`の索引。
- 補足：習慣の設定金額を後から変更しても保存済み金額は変わらないデータ設計だが、現在のUIには設定金額の編集がない。
- 根拠：`supabase/schema.sql`、`004_multiple_habits.sql`、`app/(app)/actions.ts`。

### savings_goals

- 用途：複数の貯金目標と達成日時。
- 主なカラム：`id uuid`（PK）、`user_id uuid`（必須FK）、`target_amount integer`（必須）、`title text`（任意）、`achieved_at timestamptz`（任意）、`created_at timestamptz`（初期now）。
- 関係：`user_id → auth.users.id`。習慣・記録への直接FKはなく、ユーザーの全記録の累計と比較する。
- 補足：`(user_id, target_amount asc)`の索引。DBには目標金額の正数CHECKがない。達成日時は一度保存すると取消によって戻さない。
- 根拠：`supabase/schema.sql`、`lib/data.ts`、`app/(app)/settings/actions.ts`。

### settings（旧設定）

- 用途：旧バージョンのユーザーごとの積立・抑制設定。現在の画面での直接利用なし。移行SQLが参照する。
- 主なカラム：`user_id uuid`（PK兼FK）、`weekly_amount integer`（必須、初期3500）、`daily_amount integer`（NULL可、初期500）、`savings_basis text`（必須、`weekly/daily`、新規作成時初期daily）、`updated_at timestamptz`。
- `002_extended_settings.sql`で追加：`addiction_label text`、`pledge text`、`alternative_actions text`、`urge_timer_minutes integer`（初期20）。これらは新規用`schema.sql`には含まれない。
- 関係：`user_id → auth.users.id`、1ユーザーにつき最大1行。`004`が`addiction_label`等から初期習慣を作成する。
- 根拠：`supabase/schema.sql`、マイグレーション`002`、`003`、`004`。

### daily_records（旧記録）

- 用途：旧形式の日次記録。現在の画面での直接利用なし。複数習慣移行の入力データとして残る。
- 主なカラム：`id uuid`（PK）、`user_id uuid`（必須FK）、`date date`、`status text`（`avoided/resisted/went`）、`daily_amount integer`（必須、初期0）、`memo text`、`created_at/updated_at timestamptz`。
- 関係：`user_id → auth.users.id`、`unique(user_id, date)`。`regret_notes`が参照する。
- 補足：`004`は`went`以外の記録を最初の習慣の`habit_records`へ移行する。対象習慣のないユーザーは移行対象行を作れない。
- 根拠：`supabase/schema.sql`、`004_multiple_habits.sql`。

### regret_notes（旧後悔メモ）

- 用途：旧形式の後悔メモ。SQLコメントでは`status=went`の記録用だが、現在の画面・処理に利用箇所はない。
- 主なカラム：`id uuid`（PK）、`daily_record_id uuid`（必須、一意FK）、`user_id uuid`（必須FK）、`amount_spent/amount_lost integer`（必須、初期0）、`reason text`（必須）、`reason_detail`、`feeling`、`next_action`、`free_memo`（text）、`created_at timestamptz`。
- 関係：`daily_record_id → daily_records.id`（各記録に最大1件）、`user_id → auth.users.id`。親削除時cascade。
- reason：schemaでは`暇/ストレス/給料日/誘われた/その他`。`002`適用後は`不安/衝動的に/周りに流された/習慣`も許可する。
- 補足：親記録が`went`であることや、親と子の`user_id`一致を保証する制約はSQL内にない。
- 根拠：`supabase/schema.sql`、`002_extended_settings.sql`。

### auth.users（外部管理）

- 用途：Supabase Authenticationのユーザー。READMEでは管理画面からアカウントを作成する。
- 主なカラム：FK参照先の`id`を確認。認証入力としてemail/passwordを使うが、内部スキーマ全体・パスワード保存形式はこのプロジェクト内に定義されず不明。
- 関係：上記すべてのアプリテーブルが`user_id`で参照。ユーザー削除は子テーブルへcascade。
- 根拠：各SQL、`app/login/actions.ts`、`README.md`。

## RLSと移行

- `habits`・`savings_goals`・`daily_records`・`regret_notes`：所有者のSELECT/INSERT/UPDATE/DELETEを許可。
- `habit_records`：所有者のSELECT/INSERT/DELETEを許可。UPDATEポリシーなし。
- `settings`：所有者のSELECT/INSERT/UPDATEを許可。DELETEポリシーなし。
- 判定は`auth.uid() = user_id`。現在の更新処理でもユーザーを取得し、対象に所有者条件を付ける。
- 新規環境のREADME手順は`schema.sql`。旧環境は`002 → 003 → 004`を案内。実際の適用済み履歴は不明。
- `003`は旧初期値に一致する設定を更新する。`004`は旧設定から習慣を作り、旧成功記録を移す。旧テーブルは削除しない。
- SQLには同名ポリシーを再作成する箇所があり、任意の順序・繰り返し実行に対して安全とは限らない（Q04）。

# 外部連携

| サービス・API | 用途 | プロジェクト内の利用箇所 | 確認範囲 |
| --- | --- | --- | --- |
| Supabase Authentication | パスワード認証、ユーザー確認、ログアウト、Cookie経由のセッション更新 | `app/login/actions.ts`、`app/(app)/actions.ts`、各ページ・設定Actions、`lib/supabase/server.ts`、`lib/supabase/proxy.ts` | SDK呼出を確認。ユーザー登録状況・認証設定は不明 |
| Supabase PostgreSQL / データAPI / RLS | 習慣・履歴・目標の保存と取得、所有者制御 | `lib/data.ts`、両Actions、`supabase/schema.sql`、`supabase/migrations/` | `.from(...)`のSDK呼出とSQL定義を確認。実DBは未接続 |
| ブラウザ Service Worker / Cache API | PWA登録、GETレスポンスのキャッシュと通信失敗時の再利用 | `app/_components/register-sw.tsx`、`public/sw.js` | ブラウザAPIであり外部SaaSではない。端末での動作は未確認 |

Supabase接続に必要な変数は`NEXT_PUBLIC_SUPABASE_URL`と`NEXT_PUBLIC_SUPABASE_ANON_KEY`（`lib/supabase/`、`.env.local.example`）。値は本書へ転記しない。OpenAI、Firebase、Google API、決済・銀行APIの呼び出しは調査対象コード内に確認できない。

技術設定はNext.js 16.2.9 / React 19.2.4 / TypeScript / Tailwind CSS 4（`package.json`）。ローカル品質確認としてREADMEはlint・型確認・buildを案内するが、テストスクリプトやアプリの自動テストファイルは確認できない。本調査では実行していない。

# 要確認事項

以下は未確認・矛盾・残存実装の整理であり、仕様の追加や修正指示ではない。

| ID | 確認できた事実・根拠 | 確認が必要な内容 | 関連機能 |
| --- | --- | --- | --- |
| Q01 | ホームは`achieved_at`のみで達成を判断するが、設定・詳細の目標一覧は`achieved_at`または累計到達で判断する。達成保存は`toggleHabitToday`時のみ。追加時・閲覧時には保存しない。一度達成すると取消で累計が下がっても日時を解除しない（`actions.ts`、`goal-section.tsx`、`goals-form.tsx`、`chart/page.tsx`） | 累計未満の目標を追加した直後の扱い、達成取消の有無、画面間で共通にする判定は何か | F08、F09、F10 |
| Q02 | お祝いモーダルは実装済みだが`newlyAchievedIds={[]}`固定で表示対象を渡していない（ホーム、`goal-section.tsx`） | 現行仕様に必要なのか、残存コンポーネントなのか。必要なら表示タイミング・再表示ルール | F15 |
| Q03 | Service Workerは成功したGETを対象制限なしでキャッシュし、失敗時に再利用する。キャッシュは`kinpachi-v1`でユーザー別でなく、ログアウト時に削除しない。POST記録の同期はない（`public/sw.js`、`signOut`） | オフラインで保証する閲覧範囲、個人別画面のキャッシュ範囲、別アカウント利用時の扱い。実端末での表示漏れや古い状態の再表示は未検証 | F01、F02、F13、F14 |
| Q04 | 新規用schemaには`002`の追加カラムがない。schemaに習慣ポリシーがある一方、`004`も同名ポリシーを作る。schema自体もポリシー作成は再実行で重複し得る | 実DBのスキーマ・適用済み履歴、新規／旧環境ごとの正しい適用経路、移行対象ユーザー・記録の保全。既存環境が過去にどのschemaを使ったか不明 | F03〜F14 |
| Q05 | ホーム・設定・カレンダーの取得エラーを`catch(() => [])`で空データ扱いにする。習慣切替の挿入・削除、習慣無効化、目標削除、ログアウトで返却エラーを検査しない。詳細グラフの記録取得だけはcatchなし（各page、Actions） | 通信・DB失敗時に何を利用者へ伝えるか。ホームがDB障害を習慣未登録と扱う問題、並行操作や保存失敗時の整合性をどう判定するか | F01〜F11 |
| Q06 | `month`を検証せず日付計算・DB検索に渡す（`calendar/page.tsx`、`lib/calendar.ts`） | 不正形式や範囲外の月を指定した場合の表示・遷移 | F11 |
| Q07 | 習慣の入力は`step=100`だがActionは任意の非負数を四捨五入する。目標Actionは正数判定後に丸めるため、直接呼出の小数が0になる場合がある。DBの`target_amount`に正数CHECKなし | 許容する金額単位・範囲、入力画面・Action・DBで一致させる条件 | F04、F08、F09 |
| Q08 | 画面では達成扱いの目標を削除できないが、`deleteGoal`は達成状態を検査しない（`goals-form.tsx`、設定Actions） | 達成済み目標を削除できないことが仕様なのか、表示上の制限なのか | F08 |
| Q09 | 習慣を無効化しても記録は残り、ホームから当日記録の取消ができなくなる。復元画面なし（`deleteHabit`、`getHabits`、`TodayChoice`） | 当日記録済みの習慣を削除した後の訂正を許容するか。現在の制約を仕様として採用するか | F05、F06 |
| Q10 | 「約○日」は1日当たりの実績・全習慣の合計ではなく、設定金額の平均値で計算する（設定page、`goals-form.tsx`） | この計算が意図した見込み日数なのか。1日何件の達成を想定する表示なのか | F09 |
| Q11 | READMEは後から習慣設定額を変えた場合の履歴保持を説明するが、習慣名・金額の編集UI・Actionはない。`color`は型・SQL・取得にあるが色変更UIや色別表示なし | 編集を将来構想として説明しているのか、現行仕様に必要なのか。colorの用途 | F04、F05、F06 |
| Q12 | `settings`・`daily_records`・`regret_notes`に現行アプリの直接呼出なし。schemaコメントは抑制積立、`lib/streak.ts`コメントは旧成功状態、package名`gambling`、キャッシュ名`kinpachi-v1`。READMEのモデル一覧は`regret_notes`を省略 | 旧機能・データの保持期間と用途、名称の残存を許容するか。旧後悔メモ・タイマー等を現行機能には数えない | データ要件、F13 |
| Q13 | `habit_records`は`habit_id`と`user_id`を個別FKで持つが、両所有者の一致を保証する複合制約・RLS条件はない。Actionは所有習慣を確認する（SQL、`toggleHabitToday`） | Supabaseへの直接書込を含めた所有者整合性。実DBに追加制約があるか不明 | F06、F14 |
| Q14 | 初回設定表示はURLクエリだけで切り替わり、ログアウト欄がなく、下部ナビゲーションは残る（設定page、app layout） | 初回設定中の離脱・ログアウト導線は現在の表示でよいか。手動でクエリを付けた場合も同じ表示でよいか | F02、F03、F12 |
| Q15 | Next.js 16.2.9に対しルートは`middleware.ts`、`runtime: experimental-edge`。同梱ガイドはmiddlewareを非推奨・proxyへの名称変更と説明（`node_modules/next/dist/docs/01-app/01-getting-started/16-proxy.md`、同`03-api-reference/03-file-conventions/proxy.md`） | 現構成でのビルド・認証更新。非推奨であることだけで動作不能とは断定しない | F01、外部連携 |
| Q16 | ローカルに`.env.local.example`は存在するが、`git ls-files .env.local.example`には出ず、`.gitignore`は`.env*`を除外する。READMEはこのファイルのコピーを要求する | 新規チェックアウトでもREADMEの設定手順を実施できるか | 外部連携 |
| Q17 | 現在のホスティング先と配備手順はリポジトリから確認できない | 現在の稼働先、環境変数の配備設定、配備手順、採用する運用確認条件 | 外部連携 |
| Q18 | 記録切替・目標追加削除の再検証対象に`/chart`がなく、操作処理は複数DB呼出をトランザクションでまとめていない（両Actions） | 画面移動後の最新表示、途中失敗時の目標と記録の整合性を実環境で確認する必要がある | F06、F08〜F10 |

現状の完成率は本書だけでは算出しない。確定機能の完了条件を実際に確認し、要確認機能の採否・振る舞いを決めた後に、進捗管理アプリへ検証結果を登録する。
