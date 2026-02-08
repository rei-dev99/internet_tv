## ステップ3-3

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
 WHERE ps.start_time >= CURRENT_DATE
   AND ps.start_time < CURRENT_DATE + INTERVAL 1 DAY
 ORDER BY ps.start_time;
```

## ステップ6

```
WITH program_avg AS (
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
         INNER JOIN program_to_genres pg
                 ON p.id = pg.program_id
         INNER JOIN genres g
                 ON pg.genre_id = g.id
GROUP BY
         g.genre_name,
         p.program_title
),
ranked AS (
  SELECT
         *,
         ROW_NUMBER() OVER (
           PARTITION BY genre_name
           ORDER BY avg_watch_count DESC
         ) AS rn
    FROM program_avg
)
SELECT
       genre_name        AS "ジャンル名",
       program_title     AS "番組タイトル",
       avg_watch_count   AS "エピソード平均視聴数"
  FROM ranked
 WHERE rn = 1;
```