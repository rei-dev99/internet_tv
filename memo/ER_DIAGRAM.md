# ER図
```mermaid
erDiagram
  users ||--o{ watch : "ユーザーは番組を視聴する"
  program_slot ||--o{ watch : "視聴される"
  programs ||--o{ program_to_genre : "番組は複数のジャンルを持つ"
  genres ||--o{ program_to_genre : "ジャンルは複数の番組を持つ"
  channels ||--o{ program_slot : "チャンネルは複数の番組枠を持つ"
  programs ||--o{ seasons : "番組はシーズンを持つ"
  seasons ||--o{ episodes : "シーズンはエピソードを持つ"
  episodes ||--o{ program_slot : "エピソードが放送される"
  program_slot ||--|| watch_kpi : "番組枠ごとの視聴数を集計"


  users {
    bigint id PK
    varchar name
    varchar email
  }

  channels {
    bigint id PK
    varchar channel_name
  }

  programs {
    bigint id PK
    varchar program_title
    text program_detail
  }

  seasons {
    bigint id PK
    bigint program_id FK
    integer season_count
  }

  episodes {
    bigint id PK
    bigint season_id FK
    integer episode_count
    varchar episode_title
    text episode_detail
    integer video_time
    datetime release_date
  }

  program_slot {
    bigint id PK
    bigint channel_id FK
    bigint episode_id FK
    time start_time
    time end_time
  }

  genres {
    bigint id PK
    varchar genre_name
  }

  program_to_genre {
    bigint program_id FK
    bigint genre_id FK
  }

  watch {
    bigint user_id FK
    bigint program_slot_id FK
  }

  watch_kpi {
    bigint program_slot_id FK
    integer watch_count
  }
```
