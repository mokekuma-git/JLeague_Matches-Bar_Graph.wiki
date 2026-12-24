# 調査: 世界各国のサッカーDB 試合結果スキーマ比較

> **調査日**: 2026-02-26（**更新**: 2026-12-24 に §2.11「Jリーグデータサイト」を追記）
>
> **目的**: 主要なサッカーデータソースの試合結果スキーマを比較し、フラットCSVやJSONスキーマを設計する際の判断材料を整理する

---

## 1. 比較観点の全体像

### 比較対象の概要表

| ソース | 種別 | 構造の粒度 | PK表現 | status表現 | 備考 |
| --- | --- | --- | --- | --- | --- |
| Football-Data.org API v4 | 商用API | ネストJSON | `score.penalties` | 英語Enum | 最もバランスが良い |
| API-Football v3 | 商用API | ネストJSON | `score.penalty` | 長文+短縮コード | 状態表現が最も豊富 |
| Sportmonks v3 | 商用API | 正規化JSON/RDB型 | `scores[]` type=PEN | `state_id` | 最も正規化度が高い |
| StatsBomb Open Data | OSS JSON | 分析向けJSON | なし | `available/scheduled` | 試合運用より分析寄り |
| football-data.co.uk | 無料CSV | フラットCSV | なし | なし | リーグ戦向けの典型CSV |
| football.csv / OpenFootball | OSS CSV | 極小CSV | 不明/吸収 | なし | 人間可読性重視 |
| martj42/international_results | OSS CSV | フラットCSV + 別CSV | `shootouts.csv` 分離 | なし | 代表戦向け |
| JFA JSON API | 公式API | ネストJSON | 得点値なし、延長フラグあり | 日本語文字列 | 日本サッカー公式の一次ソース |
| Kaggle European Soccer DB | SQLite | 完全RDB | なし | なし | 選手配置まで保持 |
| Jリーグ公式 HTML | HTMLスクレイピング | 半構造化HTML | status文字列に埋め込み | 日本語文字列 | 国内リーグ公式の一次ソース |
| Jリーグデータサイト | HTMLスクレイピング | 1試合1行のHTML表 | スコア文字列に埋め込み | 専用列なし | 1992年以降の公式記録 |

### 比較観点ごとの要約

| 観点 | 主流 | 例外 | フラットCSV設計上の含意 |
| --- | --- | --- | --- |
| 命名規則 | `snake_case` と `camelCase` の二極 | CSV系は略語/Title Caseもある | `snake_case` は十分一般的 |
| 得点保持 | `home/away` 別カラム or JSONキー | `"1-3"` 文字列もある | `home_goal` / `away_goal` 型は扱いやすい |
| PK表現 | 専用フィールド分離 | 別ファイル分離 / status埋め込み | 専用列化は実務上有効 |
| status表現 | Enum / 短縮コード | 日本語文字列 / 分析可否のみ | 一次ソース準拠の文字列表現も成立する |
| 節表現 | `matchday` / `round` / `match_week` | `section_no` は日本語由来 | 大会文化に依存する語彙差がある |
| 会場表現 | `venue` / `stadium` | venue_id型もある | 文字列保持でも実用可能 |

### 主要な発見

- `snake_case` は API 以外では多数派で、フラットCSVにも採用しやすい
- PK戦の扱いは「専用フィールド」「別ファイル」「status埋め込み」の3系統がある
- JFA JSON と Jリーグ公式HTMLは、日本語statusや節名など日本系一次ソース特有の癖を持つ
- 「同節内の表示順」のような補助情報は一般ソースにはほぼ存在せず、利用側で補完する前提になりやすい
- 国際標準の日付は ISO 8601 だが、日本系一次ソースは `YYYY/MM/DD` 系を使うことがある

---

## 2. ソース別スキーマ調査

### 2.1 Football-Data.org API v4（欧州中心・商用）

最も構造化されたAPI。Match リソースは深いネスト構造を持つ。

```text
Match
├── id: Integer
├── utcDate: ISO 8601 (YYYY-MM-DDTHH:MM:SSZ)
├── status: Enum (SCHEDULED, TIMED, IN_PLAY, PAUSED, FINISHED,
│                  SUSPENDED, POSTPONED, CANCELLED, AWARDED)
├── minute: Integer
├── injuryTime: Integer
├── attendance: Integer
├── venue: String
├── matchday: Integer
├── stage: Enum (REGULAR_SEASON, GROUP_STAGE, SEMI_FINALS, FINAL ...)
├── group: Enum (GROUP_A ... GROUP_L) | null
├── lastUpdated: ISO 8601
├── area: {id, name, code, flag}
├── competition: {id, name, code, type, emblem}
├── season: {id, startDate, endDate, currentMatchday, winner}
├── homeTeam: {id, name, shortName, tla, crest, coach, leagueRank, ...}
├── awayTeam: (同上)
├── score
│   ├── winner: Enum (HOME, AWAY, DRAW)
│   ├── duration: Enum (REGULAR, EXTRA_TIME, PENALTY_SHOOTOUT)
│   ├── fullTime: {home: Int, away: Int}
│   ├── halfTime: {home: Int, away: Int}
│   ├── extraTime: {home: Int, away: Int} | null
│   └── penalties: {home: Int, away: Int} | null
├── goals: [{minute, type, team, scorer, assist, score}]
├── bookings: [{minute, team, player, card}]
├── substitutions: [{minute, team, playerOut, playerIn}]
├── referees: [{id, name, type, nationality}]
└── odds: {homeWin, draw, awayWin}
```

**特徴:**

- スコアを `fullTime` / `halfTime` / `extraTime` / `penalties` に分離
- `duration` で決着方法を明示
- `status` は英語大文字Enum
- `matchday` は整数
- `venue` は文字列のみ

### 2.2 API-Football（API-Sports）v3（世界最大規模・商用）

860以上のリーグをカバー。fixtureレスポンスの構造:

```text
response[]
├── fixture
│   ├── id: Integer
│   ├── referee: String | null
│   ├── timezone: String
│   ├── date: ISO 8601
│   ├── timestamp: Unix timestamp
│   ├── periods: {first: timestamp, second: timestamp}
│   ├── venue: {id, name, city}
│   └── status
│       ├── long: String
│       ├── short: String (NS,1H,HT,2H,ET,P,FT,AET,PEN,BT,SUSP,INT,PST,CANC,ABD,AWD,WO,LIVE)
│       └── elapsed: Integer | null
├── league: {id, name, country, logo, flag, season, round}
├── teams
│   ├── home: {id, name, logo, winner: Boolean|null}
│   └── away: {id, name, logo, winner: Boolean|null}
├── goals: {home: Int|null, away: Int|null}
└── score
    ├── halftime: {home: Int|null, away: Int|null}
    ├── fulltime: {home: Int|null, away: Int|null}
    ├── extratime: {home: Int|null, away: Int|null}
    └── penalty: {home: Int|null, away: Int|null}
```

**Status短縮コードの例:**

| Code | 意味 | Jリーグ公式相当 |
| --- | --- | --- |
| `NS` | Not Started | `ＶＳ` |
| `FT` | Match Finished | `試合終了` |
| `AET` | After Extra Time | `試合終了` |
| `PEN` | Penalties | `試合終了(X PK Y)` |
| `CANC` | Cancelled | `試合中止` |
| `PST` | Postponed | 延期 |
| `AWD` | Awarded | 没収/裁定 |

**特徴:**

- `venue` がオブジェクトで比較的リッチ
- `goals` と `score` が分かれている
- statusの粒度が非常に細かい
- `league.round` は文字列
- `teams.*.winner` で勝者を直接持てる

### 2.3 Sportmonks Football API v3（欧州中心・商用）

正規化されたRDB的設計。エンティティ間はIDで参照。

```text
Fixture
├── id: Integer
├── sport_id: Integer
├── league_id: Integer
├── season_id: Integer
├── stage_id: Integer
├── group_id: Integer | null
├── aggregate_id: Integer | null
├── round_id: Integer | null
├── state_id: Integer
├── venue_id: Integer | null
├── name: String | null
├── starting_at: DateTime
├── result_info: String | null
├── leg: String
├── details: String | null
├── length: Integer | null
└── include で scores, participants, events, statistics 等を展開
```

**Scores:**

```text
scores[]
├── fixture_id
├── type_id (1ST_HALF, 2ND_HALF, ET, PENALTIES 等)
├── participant_id
├── score: {goals, participant}
└── description
```

**特徴:**

- もっとも正規化度が高い
- `state_id` や `venue_id` など参照前提
- スコアが配列化され、チーム×時間帯で分解される
- `result_info` は説明文の逃げ道として機能

### 2.4 StatsBomb Open Data（分析向け・OSS JSON）

イベントデータが本体だが、matches JSONも十分使える。

```text
Match
├── match_id
├── match_date
├── kick_off
├── competition
├── season
├── home_team
├── away_team
├── home_score
├── away_score
├── match_status: "available" | "scheduled"
├── match_week
├── competition_stage
├── stadium
├── referee
├── last_updated
└── metadata
```

**特徴:**

- `home_score` / `away_score` はフラット
- PK/延長の分離なし
- `match_status` は配信可否に近い2値
- snake_case命名

### 2.5 football-data.co.uk（賭博データ中心・無料CSV）

最もフラットなCSV形式。

```csv
Div,Date,Time,HomeTeam,AwayTeam,FTHG,FTAG,FTR,HTHG,HTAG,HTR,Referee,...
```

| カラム | 意味 | 備考 |
| --- | --- | --- |
| `Div` | リーグ区分 | `E0`, `SP1` 等 |
| `Date` | 日付 | `dd/mm/yy` or `dd/mm/yyyy` |
| `Time` | 時刻 | `HH:MM` |
| `HomeTeam` | ホーム | PascalCase |
| `AwayTeam` | アウェイ | PascalCase |
| `FTHG` / `FTAG` | フルタイム得点 | goals系語彙 |
| `FTR` | 勝敗結果 | `H` / `D` / `A` |
| `HTHG` / `HTAG` | 前半得点 | |
| `HTR` | 前半結果 | |

**特徴:**

- `FTR` のような冗長だが便利な結果カラムあり
- PK/延長カラムはなし
- 略語カラムが多い
- 賭博/統計カラムが豊富

### 2.6 football.csv / OpenFootball（OSS CSV仕様）

最もミニマルなCSV仕様。

```csv
Team 1,FT,HT,Team 2
Arsenal,1-3,1-1,Aston Villa
```

| カラム | 意味 |
| --- | --- |
| `Team 1` | ホーム |
| `Team 2` | アウェイ |
| `FT` | フルタイムスコア |
| `HT` | ハーフタイムスコア |
| `Score` | FT/ET/PK不明時の汎用スコア |
| `Date` / `Time` | 日付 / 時刻 |
| `Round` / `Matchday` | 節 |

**特徴:**

- スコアが `"1-3"` の1文字列
- Home/Awayが慣習依存
- 人間可読性を優先

### 2.7 martj42/international_results（代表戦OSS CSV）

1872年以降の代表戦データ。

```csv
date,home_team,away_team,home_score,away_score,tournament,city,country,neutral
```

**補助ファイル:**

- `shootouts.csv` にPK戦情報を分離
- 結合キーは `date + home_team + away_team`

**特徴:**

- PKを別ファイルで保持
- `home_score` / `away_score` には延長戦得点を含む
- `neutral` がある
- 歴史データとしては扱いやすいが、1ファイル完結ではない

### 2.8 JFA JSON API（日本サッカー協会公式）

代表戦や国際大会の日程・結果をJSONで提供する、日本サッカー協会の一次ソース。

```json
{
  "matchScheduleList": {
    "competitionName": "...",
    "matchSchedule": [
      {
        "matchTypeName": "第1節",
        "matchNumber": "1",
        "matchDateJpn": "2022/11/20",
        "matchTimeJpn": "19:00",
        "venue": "Al Bayt Stadium",
        "homeTeamName": "カタール",
        "awayTeamName": "エクアドル",
        "matchStatus": "試合終了",
        "score": {
          "homeWinFlag": false,
          "awayWinFlag": true,
          "homeScore": "0",
          "awayScore": "2",
          "homeTeamScore1st": "0",
          "awayTeamScore1st": "0",
          "homeTeamScore2nd": "0",
          "awayTeamScore2nd": "2",
          "exMatch": false
        }
      }
    ]
  }
}
```

**JFA JSONの主なキー:**

| JFA JSON | 意味 | 備考 |
| --- | --- | --- |
| `matchDateJpn` | 試合日 | |
| `matchTypeName` | 節・ラウンド名 | `"第1節"` のような文字列 |
| `matchTimeJpn` | 開始時刻 | |
| `venue` | 会場名 | |
| `homeTeamName` | ホームチーム名 | |
| `awayTeamName` | アウェイチーム名 | |
| `matchStatus` | 試合状態 | 日本語 |
| `score.homeScore` | ホーム得点 | |
| `score.awayScore` | アウェイ得点 | |
| `score.exMatch` | 延長戦フラグ | 得点値ではなく真偽値 |

**特徴:**

- 節名が `"第1節"` の文字列
- statusが日本語
- 前後半スコアを持つ
- 延長は `exMatch` フラグで表現
- PK得点数は持たない

### 2.9 Kaggle European Soccer Database（分析用SQLite）

Matchテーブル中心のRDB。

| カラム | 型 | 備考 |
| --- | --- | --- |
| `id` | INTEGER | PK |
| `country_id` | INTEGER | FK |
| `league_id` | INTEGER | FK |
| `season` | TEXT | `"2008/2009"` |
| `stage` | INTEGER | 節番号 |
| `date` | TEXT | `YYYY-MM-DD HH:MM:SS` |
| `home_team_goal` | INTEGER | |
| `away_team_goal` | INTEGER | |
| `home_player_{1-11}` | INTEGER | FK |
| `away_player_{1-11}` | INTEGER | FK |
| `home_player_X{1-11}` | REAL | 座標 |
| `home_player_Y{1-11}` | REAL | 座標 |

**特徴:**

- 完全なRDB構造
- 選手配置まで保持
- PK/延長はなし

### 2.10 Jリーグ公式（jleague.jp）HTML

国内リーグ公式サイト上で公開されているHTMLベースの一次ソース。

**URLパターン:** `https://www.jleague.jp/match/section/{category}/{section_no}/`

| 要素 | CSSクラス | 取得できる意味 |
| --- | --- | --- |
| `<section>` | `matchlistWrap` | 試合リストのまとまり |
| `<h4>` | テキスト | 試合日 |
| `<h5>` | テキスト | 節・ラウンド名 |
| `<th>` | `groupHead` | グループ名 |
| `<td>` | `stadium` | 開始時刻・会場名 |
| `<td>` | `clubName leftside` | ホームチーム名 |
| `<td>` | `point leftside` | ホーム得点 |
| `<td>` | `point rightside` | アウェイ得点 |
| `<td>` | `clubName rightside` | アウェイチーム名 |
| `<td>` | `status` | 試合状態 |

**ネイティブstatusの例:**

- `試合終了`
- `試合終了(5 PK 4)`
- `ＶＳ`

**特徴:**

- 構造化APIではなくHTML依存
- PK得点はstatus文字列から正規表現で抽出
- 同節内の表示順を示す専用フィールドは見当たらない
- `group` は `groupHead` がある時のみ存在

### 2.11 Jリーグデータサイト（data.j-league.or.jp）

Jリーグの公式記録を検索できるサイト。日程・結果の検索画面 (SFMS01) は、1試合1行のHTML表を返す。

**URLパターン:** `https://data.j-league.or.jp/SFMS01/search?competition_years={シーズン}&competition_frame_ids={大会}`

1回の検索で表示できるのは最大1,500件。1シーズンの全大会をまとめて検索すると超えることがあるため、大会を指定して検索する。

**シーズンの指定 (`competition_years`):**

選択肢は1992年以降。通常は西暦をそのまま使うが、2026年は3つに分かれている。

| 値 | 対象 |
| --- | --- |
| `1992`〜`2025` | 各年のシーズン |
| `20261` | 2026特別 (2026年前半の百年構想リーグ) |
| `1026` | 2026Ｊユース (2026年のＪユースカップ) |
| `2026` | 2026/27シーズン |

**大会の指定 (`competition_frame_ids`):**

2026年12月時点で31種類ある。主なものは次のとおり。

| 値 | 大会 |
| --- | --- |
| `1` / `2` / `3` | Ｊ１ / Ｊ２ / Ｊ３リーグ |
| `35` / `36` | Ｊ１百年構想リーグ / Ｊ２・Ｊ３百年構想リーグ |
| `11` | リーグカップ (ルヴァンカップ) |
| `40` | U-21 Ｊリーグ |
| `50` / `60` | Ｊユースカップ / Ｊユースリーグ |
| `12` / `30` | チャンピオンシップ / 明治安田生命チャンピオンシップ |
| `20` / `28` | Ｊ１昇格プレーオフ / Ｊ１参入プレーオフ |
| `33` | Ｊ２昇格プレーオフ |
| `13` / `26` | Ｊ１・Ｊ２入れ替え戦 / Ｊ２・Ｊ３入れ替え戦 |
| `17` | Ｊ１参入決定戦 |
| `21` / `29` | Ｊ２・ＪＦＬ入れ替え戦 / Ｊ３・ＪＦＬ入れ替え戦 |

**表の列:** シーズン、大会、節、試合日、K/O時刻、ホーム、スコア、アウェイ、スタジアム、入場者数、インターネット中継・TV放送

**スコア欄の表記:**

| 表記の例 | 意味 |
| --- | --- |
| `2-1` | 90分または延長戦を含む結果 |
| `1-1(PK4-5)`、`1-1 (PK4-5)` | PK戦の結果。括弧の前の空白は、ある場合とない場合がある |
| `1-0  (みなし)` | みなし開催 |
| `3-0 (没収)` | 没収試合 |
| `中止` | 中止 |
| `vs` | 結果が未掲載 |

**特徴:**

- 試合ごとに `match_card_id` があり、試合詳細 (`https://data.j-league.or.jp/SFMS02/?match_card_id={id}`) へのリンクから取得できる。開催前の試合には付いていないことがある
- 延長戦の得点の内訳は一覧に載らない
- グループ名の列はなく、大会名の末尾に含まれる (例: `明治安田Ｊ１百年構想 EASTグループ`)
- 節は `第１節第１日` のように、節と日目を合わせた全角の文字列
- 試合中の経過は反映されない (2026年9月に確認。開始から26分たっても全試合が `vs` のまま)

---

## 3. 横断比較

### カラム対応比較表

| 概念 | フラットCSV案 | Football-Data.org | API-Football | Sportmonks | StatsBomb | football-data.co.uk | martj42 | JFA JSON |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 日付 | `match_date` | `utcDate` | `fixture.date` | `starting_at` | `match_date` | `Date` | `date` | `matchDateJpn` |
| 時刻 | `start_time` | `utcDate`内 | `date`内 | `starting_at`内 | `kick_off` | `Time` | - | `matchTimeJpn` |
| ホーム | `home_team` | `homeTeam.name` | `teams.home.name` | participants | `home_team.team_name` | `HomeTeam` | `home_team` | `homeTeamName` |
| アウェイ | `away_team` | `awayTeam.name` | `teams.away.name` | participants | `away_team.team_name` | `AwayTeam` | `away_team` | `awayTeamName` |
| ホーム得点 | `home_goal` | `score.fullTime.home` | `goals.home` | scores | `home_score` | `FTHG` | `home_score` | `score.homeScore` |
| アウェイ得点 | `away_goal` | `score.fullTime.away` | `goals.away` | scores | `away_score` | `FTAG` | `away_score` | `score.awayScore` |
| PK得点 | `home_pk_score` 等 | `score.penalties` | `score.penalty` | scores type=PEN | - | - | 別CSV | - |
| status | `status` | `status` | `fixture.status.long` | `state_id` | `match_status` | - | - | `matchStatus` |
| 節 | `section_no` | `matchday` | `league.round` | `round_id` | `match_week` | - | - | `matchTypeName` |
| 会場 | `stadium` | `venue` | `fixture.venue.name` | `venue_id` | `stadium.name` | - | - | `venue` |
| グループ | `group` | `group` | round内 | `group_id` | `team_group` | - | - | URL/文脈依存 |

### 命名規則の比較

| ソース | 命名規則 | 例 |
| --- | --- | --- |
| フラットCSV案 | `snake_case` | `match_date`, `home_goal` |
| Football-Data.org | `camelCase` | `utcDate`, `homeTeam` |
| API-Football | `camelCase` | `fixture.date`, `goals.home` |
| Sportmonks | `snake_case` | `starting_at`, `state_id` |
| StatsBomb | `snake_case` | `match_date`, `home_score` |
| football-data.co.uk | PascalCase / 略語 | `HomeTeam`, `FTHG` |
| football.csv | Title Case | `Team 1`, `FT` |
| martj42 | `snake_case` | `home_team`, `home_score` |
| JFA JSON | `camelCase` | `matchDateJpn`, `homeTeamName` |
| Kaggle EU | `snake_case` | `home_team_goal`, `match_api_id` |

**整理:** `snake_case` は API 以外でかなり一般的。汎用CSV設計でも採用しやすい。

### 「得点」語彙の比較

| ソース | ホーム得点名 | 語彙 |
| --- | --- | --- |
| フラットCSV案 | `home_goal` | `goal` |
| API-Football | `goals.home` | `goals` |
| StatsBomb | `home_score` | `score` |
| football-data.co.uk | `FTHG` | `goals` |
| martj42 | `home_score` | `score` |
| JFA JSON | `score.homeScore` | `score` |
| Kaggle EU | `home_team_goal` | `goal` |

**整理:** `score` と `goal` が二大勢力。`goal` 系語彙も十分一般的。

### status表現の比較

| 状態 | Jリーグ公式 | Football-Data.org | API-Football | JFA |
| --- | --- | --- | --- | --- |
| 未実施 | `ＶＳ` | `SCHEDULED` / `TIMED` | `NS` | 空/開始前 |
| 試合中 | 速報文字列 | `IN_PLAY` / `PAUSED` | `1H` / `HT` / `2H` / `ET` / `P` | - |
| 終了 | `試合終了` | `FINISHED` | `FT` / `AET` / `PEN` | `試合終了` |
| 中止 | `試合中止` | `CANCELLED` | `CANC` | `試合中止` |
| 延期 | - | `POSTPONED` | `PST` | - |
| 裁定 | - | `AWARDED` | `AWD` / `WO` | - |

**整理:** 日本系ソースは日本語文字列、海外APIはEnum/短縮コードが主流。

### PK戦表現の比較

| ソース | 方法 | 詳細 |
| --- | --- | --- |
| Jリーグ公式 | status埋め込み + 別カラム化 | `試合終了(5 PK 4)` から抽出 |
| Football-Data.org | 構造分離 | `score.penalties` |
| API-Football | 構造分離 | `score.penalty` + `PEN` |
| Sportmonks | 正規化 | scores配列内の type=PENALTIES |
| martj42 | 別ファイル | `shootouts.csv` |
| JFA JSON | フラグのみ | `exMatch` のみ、PK得点値なし |

### 日付形式の比較

| ソース | 形式 | 例 |
| --- | --- | --- |
| 日本系CSV案 | `YYYY/MM/DD` | `2026/02/15` |
| Football-Data.org | ISO 8601 | `2026-02-15T14:00:00Z` |
| API-Football | ISO 8601 | `2026-02-15T14:00:00+00:00` |
| StatsBomb | `YYYY-MM-DD` | `2026-02-15` |
| football-data.co.uk | `dd/mm/yy` | `15/02/26` |
| martj42 | `YYYY-MM-DD` | `2026-02-15` |
| JFA JSON | `YYYY/MM/DD` | `2026/02/15` |

### 汎用ソースに少ない補助カラム

| カラム | 他ソースでの対応 | 評価 |
| --- | --- | --- |
| `match_index_in_section` | ほぼなし | 利用側で補助的に付与する情報 |
| `status`（日本語保持） | 各ソース固有 | 日本系一次ソースでは自然 |
| `home_pk_score` / `away_pk_score` | `penalties.home/away` 等 | API系と概念整合 |

---

## 4. スキーマ設計上の示唆

### 判断表

| 項目 | ランク | 方針 | 根拠 |
| --- | --- | --- | --- |
| `snake_case` | A | 有力 | 国際比較でも十分一般的 |
| `home_goal` / `away_goal` | A | 有力 | `goal` 系語彙として自然 |
| `home_pk_score` / `away_pk_score` | A | 有力 | API系に対応しつつ日本系ソースとも整合しやすい |
| `match_date` の `YYYY/MM/DD` | B | 文脈依存 | 日本系ソース準拠だが国際標準はISO |
| 延長戦スコア列 | B | あると便利 | API系では明示保持される |
| statusの標準化 | B | 文脈依存 | Enum化は有効だが一次ソース依存も強い |
| 勝敗結果カラム | C | 用途次第 | 冗長だがCSV単体の可読性は上がる |
| 前後半スコア列 | C | 用途次第 | 一部ソースでは豊富だが必須ではない |
| `neutral` | C | 大会依存 | 代表戦には有効 |
| 審判 / 観客数 / ラインアップ | D | 用途限定 | スキーマの主目的次第 |
| ベッティングオッズ | D | 用途限定 | 試合結果中心スキーマでは外せる |

### ランク定義

- `A`: 多くの用途でそのまま採用しやすい項目
- `B`: 文脈次第で設計判断が必要な項目
- `C`: ユースケースがある場合に追加を検討する項目
- `D`: 一般化しづらく、用途限定になりやすい項目

### 見送り

| 項目 | 理由 |
| --- | --- |
| statusの全面英語Enum化 | 日本語一次ソースを中心に扱う場合は変換コストが高い |
| スコアのネストJSON化 | CSV中心設計と相性が悪い |
| `venue_id` の導入 | 会場マスタ管理コストが大きい |
| `FTR` 相当の勝敗結果カラム | 計算で導出可能で冗長になりやすい |
| ISO 8601 への即時全面移行 | 既存データや周辺利用への影響が大きい |

---

## 5. 調査から確認できる設計上の事実

### フラットCSV設計で妥当と言える点

- `snake_case` 命名は StatsBomb, Sportmonks, martj42, Kaggle など複数ソースで確認できる
- `home_goal` / `away_goal` のような home/away 分離は、多くのAPI・CSVで標準的
- PK得点の専用保持は Football-Data.org, API-Football, Sportmonks で確認できる
- JFA JSON や Jリーグ公式HTMLのように、日本語statusをそのまま持つ一次ソースも実在する
- 一方で、`match_index_in_section` のような表示補助情報は一般ソースにはほぼ見当たらない

### 将来比較すると有益な論点

- 延長戦スコアを独立列で保持するか
- statusを列挙型に寄せるか、一次ソース文字列を維持するか
- 日付をISO 8601へ寄せるか、地域慣行を残すか

### 語彙の国際対応表

| 概念 | 候補A | 候補B | 候補C | 推奨 |
| --- | --- | --- | --- | --- |
| 得点 | `goal` | `score` | `goals` | `goal` / `score` の二極 |
| 節 | `section_no` | `matchday` | `round` / `match_week` | 大会文化依存 |
| 会場 | `stadium` | `venue` | - | `venue` / `stadium` 両方あり |
| 試合状態 | `status` | `state` | `match_status` | `status` が無難 |
| 日付 | `match_date` | `date` | `utcDate` | 文脈依存 |
| PK得点 | `home_pk_score` | `penalties_home` | `home_penalty` | 専用列化は有効 |
| 延長スコア | `home_score_ex` | `extra_time_home` | `home_et_score` | 未確定 |

---

## 6. 情報源

### API・JSON系

- Football-Data.org API v4: <https://docs.football-data.org/general/v4/match.html>
- API-Football v3: <https://api-sports.io/documentation/football/v3>
- Sportmonks Football API v3: <https://docs.sportmonks.com/football/endpoints-and-entities/entities/fixture>
- StatsBomb Open Data: <https://github.com/statsbomb/open-data>
- JFA JSON API: <https://www.jfa.jp/national_team/samuraiblue/worldcup_2022/groupA/match/schedule.json>

### CSV・OSS・DB系

- football-data.co.uk: <https://www.football-data.co.uk/notes.txt>
- football.csv / OpenFootball: <https://footballcsv.github.io/spec/>
- martj42/international_results: <https://github.com/martj42/international_results>
- Kaggle European Soccer Database: <https://www.kaggle.com/datasets/abdelrhmanragab/european-soccer-database>

### 公式HTMLソース

- Jリーグ公式: <https://www.jleague.jp/match/section/>
- Jリーグデータサイト 日程・結果: <https://data.j-league.or.jp/SFMS01/>

### 一次資料として当たりたい論点別リンク

#### 汎用APIの標準形

- Football-Data.org の Match リソース
- API-Football の fixture schema
- Sportmonks の fixture / scores schema

#### 日本系一次ソースとの整合

- JFA JSON API
- Jリーグ公式HTML

#### CSV設計の比較対象

- football-data.co.uk
- football.csv / OpenFootball
- martj42/international_results

#### PK・延長の表現方法

- Football-Data.org の `score.penalties` / `score.extraTime`
- API-Football の `score.penalty` / `score.extratime`
- martj42 の `shootouts.csv`
- Jリーグ公式HTMLの status文字列

### このメモでの扱い

- API / JSON / CSV / HTML を同列には扱わず、「構造設計の参考」という視点で比較する
- 一次ソースへの近さでは、JFA JSON と Jリーグ公式HTMLを重視する
- 国際標準の観点では、Football-Data.org / API-Football / Sportmonks を優先的な比較基準とする
- KaggleやStatsBombは分析用データとして参照し、ライブ運用スキーマの標準とは分けて考える
- 実装ファイルやローカル型定義には依存せず、公開ソースから確認できる事実だけを残す

---

## 7. 今後追加・確認したい事項

- JFA JSONにPK決着大会の実例を追加し、`exMatch` の意味が延長のみかPK含むかを再確認する
- Jリーグ公式HTMLの statusバリエーションを追加収集する
- `section_no` と `matchday` / `round` の語彙差を、日本語大会と海外大会の文化差として整理する
- 日付形式 `YYYY/MM/DD` と ISO 8601 の使い分けを、一次ソース文化の違いとして補足する
- PK情報を status文字列に埋め込む方式の実例を、他ソースにもないか追加調査する
