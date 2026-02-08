# ステップ1

テーブル：users
| カラム名 | データ型 | NULL | キー | 初期値 | AUTO INCREMENT |
| ---- | ---- | ---- | ---- | ---- | ---- |
| id | bigint(20) |  | PRIMARY | | YES |
| name | varchar(100) |  | | | |
| email | varchar(100) |  | INDEX | | |

ユニークキー制約：email カラムに対して設定

テーブル：channels
| カラム名 | データ型 | NULL | キー | 初期値 | AUTO INCREMENT |
| ---- | ---- | ---- | ---- | ---- | ---- |
| id | bigint(20) |  | PRIMARY | | YES |
| channel_name | varchar(100) | | | | |

テーブル：genres
| カラム名 | データ型 | NULL | キー | 初期値 | AUTO INCREMENT |
| ---- | ---- | ---- | ---- | ---- | ---- |
| id | bigint(20) |  | PRIMARY | | YES |
| genre_name | varchar(100) | | | | |

テーブル：program_to_genres
| カラム名 | データ型 | NULL | キー | 初期値 | AUTO INCREMENT |
| ---- | ---- | ---- | ---- | ---- | ---- |
| program_id | bigint(20) | | | | |
| genre_id | bigint(20) | | | | |

外部キー制約：program_id に対して、programs テーブルの id カラムから設定
外部キー制約：genre_id に対して、genres テーブルの id カラムから設定

テーブル：programs
| カラム名 | データ型 | NULL | キー | 初期値 | AUTO INCREMENT |
| ---- | ---- | ---- | ---- | ---- | ---- |
| id | bigint(20) |  | PRIMARY | | YES |
| program_title | varchar(100) | | | | |
| program_detail | text | | | | |

テーブル：seasons
| カラム名 | データ型 | NULL | キー | 初期値 | AUTO INCREMENT |
| ---- | ---- | ---- | ---- | ---- | ---- |
| id | bigint(20) |  | PRIMARY | | YES |
| program_id | bigint(20) | | | | |
| season_count | integer | | | | |

外部キー制約：program_id に対して、programs テーブルの id カラムから設定

テーブル：episodes
| カラム名 | データ型 | NULL | キー | 初期値 | AUTO INCREMENT |
| ---- | ---- | ---- | ---- | ---- | ---- |
| id | bigint(20) |  | PRIMARY | | YES |
| season_id | bigint(20) | | | | |
| episode_count | integer | | | | |
| episode_title | varchar(100) | | | | |
| episode_detail | text | | | | |
| video_time | integer | | | | |
| release_date | datetime | | | | |

外部キー制約：season_id に対して、seasons テーブルの id カラムから設定

テーブル：program_slots
| カラム名 | データ型 | NULL | キー | 初期値 | AUTO INCREMENT |
| ---- | ---- | ---- | ---- | ---- | ---- |
| id | bigint(20) |  | PRIMARY | | YES |
| channel_id | bigint(20) | | | | |
| episode_id | bigint(20) | | | | |
| start_time | time | | | | |
| end_time | time | | | | |

外部キー制約：channel_id に対して、channels テーブルの id カラムから設定
外部キー制約：episode_id に対して、episodes テーブルの id カラムから設定

テーブル：watches
| カラム名 | データ型 | NULL | キー | 初期値 | AUTO INCREMENT |
| ---- | ---- | ---- | ---- | ---- | ---- |
| user_id | bigint(20) | | | | |
| program_slot_id | bigint(20) | | | | |

外部キー制約：user_id に対して、users テーブルの id カラムから設定
外部キー制約：program_slot_id に対して、program_slots テーブルの id カラムから設定

テーブル：watch_kpi
| カラム名 | データ型 | NULL | キー | 初期値 | AUTO INCREMENT |
| ---- | ---- | ---- | ---- | ---- | ---- |
| program_slot_id | bigint(20) | | | | |
| watch_count | integer | | | | |

外部キー制約：program_slot_id に対して、program_slots テーブルの id カラムから設定
