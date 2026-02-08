# ステップ3
クエリについてまとめました。

## 1. よく見られているエピソードを知りたいです。エピソード視聴数トップ3のエピソードタイトルと視聴数を取得してください。

```
  SELECT
         e.episode_title "エピソードタイトル",
         w.watch_count "視聴数"
    FROM watch_kpi w
         INNER JOIN program_slots p
                 ON w.program_slot_id = p.id
         INNER JOIN episodes e
                 ON p.episode_id = e.id
ORDER BY w.watch_count DESC
     LIMIT 3;
```

```
+-----------------------------+-----------+
| エピソードタイトル             | 視聴数     |
+-----------------------------+-----------+
| 呪術廻戦 #1                  |         3 |
| 呪術廻戦 #2                  |         2 |
| 鬼滅の刃 #1                  |         2 |
+-----------------------------+-----------+
```

- - -

## 2. よく見られているエピソードの番組情報やシーズン情報も合わせて知りたいです。エピソード視聴数トップ3の番組タイトル、シーズン数、エピソード数、エピソードタイトル、視聴数を取得してください。

```
  SELECT
         p.program_title "番組タイトル",
         s.season_count "シーズン数",
         e.episode_count "エピソード数",
         e.episode_title "エピソードタイトル",
         w.watch_count "視聴数"
    FROM watch_kpi w
         INNER JOIN program_slots ps
                 ON w.program_slot_id = ps.id
         INNER JOIN episodes e
                 ON ps.episode_id = e.id
         INNER JOIN seasons s
                 ON e.season_id = s.id
         INNER JOIN programs p
                 ON s.program_id = p.id
ORDER BY w.watch_count DESC
     LIMIT 3;
```

```
+------------------------+-----------------+--------------------+-----------------------------+-----------+
| 番組タイトル             | シーズン数        | エピソード数         | エピソードタイトル             | 視聴数     |
+------------------------+-----------------+--------------------+-----------------------------+-----------+
| 呪術廻戦 第一期          |               1 |                  1 | 呪術廻戦 #1                   |         3 |
| 呪術廻戦 第一期          |               1 |                  2 | 呪術廻戦 #2                   |         2 |
| 鬼滅の刃 第一期          |               1 |                  1 | 鬼滅の刃 #1                   |         2 |
+------------------------+-----------------+--------------------+-----------------------------+-----------+
```

- - -

## 3. 本日の番組表を表示するために、本日、どのチャンネルの、何時から、何の番組が放送されるのかを知りたいです。本日放送される全ての番組に対して、チャンネル名、放送開始時刻(日付+時間)、放送終了時刻、シーズン数、エピソード数、エピソードタイトル、エピソード詳細を取得してください。なお、番組の開始時刻が本日のものを本日放送される番組とみなすものとします。

```
  SELECT
         c.channel_name "チャンネル名",
         ps.start_time "放送開始時刻",
         ps.end_time "放送終了時刻",
         s.season_count "シーズン数",
         e.episode_count "エピソード数",
         e.episode_title "エピソードタイトル",
         e.episode_detail "エピソード詳細"
    FROM program_slots ps
         INNER JOIN channels c
                 ON ps.channel_id = c.id
         INNER JOIN episodes e
                 ON ps.episode_id = e.id
         INNER JOIN seasons s
                 ON e.season_id = s.id
         INNER JOIN programs p
                 ON s.program_id = p.id
   WHERE ps.start_time LIKE CONCAT(CURRENT_DATE, '%')
ORDER BY ps.start_time;
```

- - -

## 4. ドラマというチャンネルがあったとして、ドラマのチャンネルの番組表を表示するために、本日から一週間分、何日の何時から何の番組が放送されるのかを知りたいです。ドラマのチャンネルに対して、放送開始時刻、放送終了時刻、シーズン数、エピソード数、エピソードタイトル、エピソード詳細を本日から一週間分取得してください。


ドラマを仮に「ドラマ1」とする
```
  SELECT
         ps.start_time "放送開始時刻",
         ps.end_time "放送終了時刻",
         s.season_count "シーズン数",
         e.episode_count "エピソード数",
         e.episode_title "エピソードタイトル",
         e.episode_detail "エピソード詳細"
    FROM program_slots ps
         INNER JOIN channels c
                 ON ps.channel_id = c.id
         INNER JOIN episodes e
                 ON ps.episode_id = e.id
         INNER JOIN seasons s
                 ON e.season_id = s.id
         INNER JOIN programs p
                 ON s.program_id = p.id
   WHERE c.channel_name = "ドラマ1"
         AND ps.start_time >= CURRENT_DATE
         AND ps.start_time <  DATE_ADD(CURRENT_DATE, INTERVAL 7 DAY)
ORDER BY ps.start_time;
```

```
+---------------------+---------------------+-----------------+--------------------+-----------------------------+-----------------------------+
| 放送開始時刻        | 放送終了時刻        | シーズン数      | エピソード数       | エピソードタイトル          | エピソード詳細              |
+---------------------+---------------------+-----------------+--------------------+-----------------------------+-----------------------------+
| 2026-02-07 22:00:00 | 2026-02-07 23:00:00 |               1 |                  1 | ドクターX #1                | 私、失敗しないので          |
| 2026-02-08 22:00:00 | 2026-02-08 23:00:00 |               1 |                  1 | ドクターX #1                | 私、失敗しないので          |
| 2026-02-11 22:00:00 | 2026-02-11 23:00:00 |               1 |                  1 | ドクターX #1                | 私、失敗しないので          |
+---------------------+---------------------+-----------------+--------------------+-----------------------------+-----------------------------+
```

- - -

## 5. (advanced) 直近一週間で最も見られた番組が知りたいです。直近一週間に放送された番組の中で、エピソード視聴数合計トップ2の番組に対して、番組タイトル、視聴数を取得してください。

```
  SELECT
         p.program_title "番組タイトル",
         SUM(wk.watch_count) "視聴数"
    FROM watch_kpi wk
         INNER JOIN program_slots ps
                 ON wk.program_slot_id = ps.id
         INNER JOIN episodes e
                 ON ps.episode_id = e.id
         INNER JOIN seasons s
                 ON e.season_id = s.id
         INNER JOIN programs p
                 ON s.program_id = p.id
   WHERE ps.start_time >= CURRENT_DATE - INTERVAL 7 DAY
GROUP BY p.program_title
ORDER BY SUM(wk.watch_count) DESC
   LIMIT 2;
```

```
+------------------------+-----------+
| 番組タイトル             | 視聴数     |
+------------------------+-----------+
| 呪術廻戦 第一期          |         5 |
| 鬼滅の刃 第一期          |         2 |
+------------------------+-----------+
```

- - -

## 6. (advanced) ジャンルごとの番組の視聴数ランキングを知りたいです。番組の視聴数ランキングはエピソードの平均視聴数ランキングとします。ジャンルごとに視聴数トップの番組に対して、ジャンル名、番組タイトル、エピソード平均視聴数を取得してください。

```
SELECT
         g.genre_name,
         p.program_title,
         AVG(wk.watch_count) AS avg_watch_count
    FROM watch_kpi wk
         INNER JOIN program_slots ps
                 ON wk.program_slot_id = ps.id
         INNER JOIN episodes e
                 ON ps.episode_id = e.id
         INNER JOIN seasons s
                 ON e.season_id = s.id
         INNER JOIN programs p
                 ON s.program_id = p.id
         INNER JOIN program_genres pg
                 ON p.id = pg.program_id
         INNER JOIN genres g
                 ON pg.genre_id = g.id
GROUP BY
         g.genre_name,
         p.program_title
```
