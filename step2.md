# ステップ2
テーブルを構築し、データを入れます。
下記を順に行うことで、実行することができます。

構築するにあたって、「MySQL」が必要になりますので、下記セクションを確認して、インストールします。
すでにインストール済みの方はスキップして、ユーザー作成後、データベース構築に進んで構いません。

※ 使用するマシンはMacbookを想定しています。

## MySQL用意

### 1. Homebrewインストール
ターミナルを開き、「Homebrew」を用いてMySQLをインストールします。

#### 1-1. ターミナルでHomebrewがインストールされているか確認

```
brew -v
```

インストールされてなければ次に進みます。

#### 1-2. Homebrewインストール実行

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

※ インストール途中でパソコンにログインする時のパスワード入力を求められるので入力して、Enterキーを押します。しばらく時間がかかります。

#### 1-3. Homebrewインストール確認
下記コマンドを実行して、Homebrewのバージョンが表示されたら完了です。

```
brew -v
```

### 2. MySQLインストール

#### 2-1. MySQLインストール確認

MySQLがインストールされているか確認します。

```
mysql --version
```

#### 2-2. MySQLインストール

インストールされてなければ、下記コマンドでインストールします。

```
brew install mysql
```

### 3. MySQLユーザー作成

#### 3-1. rootログイン
MySQLにルートでログインします。

```
mysql -uroot
```

mysql>と表示されれば成功です。

#### 3-2. ユーザー作成

```
CREATE USER user1@localhost IDENTIFIED BY 'password';
```

#### 3-3. 作成したユーザーを確認

```
SELECT user, host FROM mysql.user;
```

#### 3-3. 作成したユーザーに権限を付与

```
GRANT ALL PRIVILEGES ON *.* TO user1@localhost WITH GRANT OPTION;
```

#### 3-4. 権限リロード

```
FLUSH PRIVILEGES;
```

#### 3-5. rootログアウト

```
EXIT;
```

#### 3-6. 作成したユーザーでログイン

```
mysql -u user1 -p
password
```

データベース構築に進みます。

## 1. データベース構築

### 1-1. データベースを作成
```
CREATE DATABASE internet_tv;
```

### 1-2. データベースが作成されたことを確認

```
SHOW DATABASES;
```

### 1-3. データベース指定
```
USE internet_tv;
```

## 2. 設計したテーブルを構築

### 2-1. テーブル作成
クエリを一つずつ順番に実行してテーブルを作成していきます。

ユーザーテーブル作成
```
CREATE TABLE users (
    id BIGINT(20) NOT NULL AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    PRIMARY KEY (id)
);
```

チャンネルテーブル作成
```
CREATE TABLE channels (
    id BIGINT(20) NOT NULL AUTO_INCREMENT,
    channel_name VARCHAR(100),
    PRIMARY KEY (id)
);
```

ジャンルテーブル作成
```
CREATE TABLE genres (
    id BIGINT(20) NOT NULL AUTO_INCREMENT,
    genre_name VARCHAR(100) NOT NULL,
    PRIMARY KEY (id)
);
```

番組テーブル作成
```
CREATE TABLE programs (
    id BIGINT(20) NOT NULL AUTO_INCREMENT,
    program_title VARCHAR(100) NOT NULL,
    program_detail TEXT NOT NULL,
    PRIMARY KEY (id)
);
```

番組とジャンルの中間テーブル作成
```
CREATE TABLE program_to_genres (
    program_id BIGINT(20),
    genre_id BIGINT(20),
    PRIMARY KEY (program_id, genre_id),
    FOREIGN KEY program_fk(program_id) REFERENCES programs(id),
    FOREIGN KEY genre_fk(genre_id) REFERENCES genres(id)
);
```

シーズンテーブル作成
```
CREATE TABLE seasons (
    id BIGINT(20) NOT NULL AUTO_INCREMENT,
    program_id BIGINT(20),
    season_count INTEGER NOT NULL,
    FOREIGN KEY program_fk(program_id) REFERENCES programs(id),
    PRIMARY KEY (id)
);
```

エピソードテーブル作成
```
CREATE TABLE episodes (
    id BIGINT(20) NOT NULL AUTO_INCREMENT,
    season_id BIGINT(20),
    episode_count INTEGER NOT NULL,
    episode_title VARCHAR(100) NOT NULL,
    episode_detail TEXT NOT NULL,
    video_time INTEGER NOT NULL,
    release_date DATETIME NOT NULL,
    FOREIGN KEY season_fk(season_id) REFERENCES seasons(id),
    PRIMARY KEY (id)
);
```

番組枠テーブル作成
```
CREATE TABLE program_slots (
    id BIGINT(20) NOT NULL AUTO_INCREMENT,
    channel_id BIGINT(20),
    episode_id BIGINT(20),
    start_time DATETIME NOT NULL,
    end_time DATETIME NOT NULL,
    FOREIGN KEY channel_fk(channel_id) REFERENCES channels(id),
    FOREIGN KEY episode_fk(episode_id) REFERENCES episodes(id),
    PRIMARY KEY (id)
);
```

視聴テーブル作成
```
CREATE TABLE watches (
    user_id BIGINT(20),
    program_slot_id BIGINT(20),
    PRIMARY KEY (user_id, program_slot_id),
    FOREIGN KEY user_fk(user_id) REFERENCES users(id),
    FOREIGN KEY program_slot_fk(program_slot_id) REFERENCES program_slots(id)
);
```

視聴KPIテーブル作成
```
CREATE TABLE watch_kpi (
    program_slot_id BIGINT(20),
    watch_count INTEGER NOT NULL,
    PRIMARY KEY (program_slot_id),
    FOREIGN KEY program_slot_fk(program_slot_id) REFERENCES program_slots(id)
);
```

※ program_to_genresは、番組(programs)とジャンル(genres)の多対多関係を表す中間テーブルです。

### 2-2. テーブル表示
テーブルが作成されたことを確認します。

```
SHOW TABLES;
```

## 3. データ導入

### 3-1. テーブルにデータ投入
クエリを一つずつ順番に実行してデータを投入していきます。

ユーザーデータ投入
```
INSERT INTO users VALUES
(1, 'taro', 'taro@email.com'),
(2, 'kota', 'kota@email.com'),
(3, 'natsumi', 'natsumi@email.com'),
(4, 'shingo', 'shingo@email.com'),
(5, 'hikaru', 'hikaru@email.com');
```

チャンネルデータ投入
```
INSERT INTO channels VALUES
(1, 'アニメ1'),
(2, 'アニメ2'),
(3, 'ドラマ1'),
(4, 'ドラマ2'),
(5, 'バラエティ1'),
(6, 'バラエティ2');
```

ジャンルデータ投入
```
INSERT INTO genres VALUES
(1, 'アニメ'),
(2, 'ドラマ'),
(3, 'バラエティ'),
(4, '新着'),
(5, 'スポーツ'),
(6, '音楽');
```

番組データ投入
```
INSERT INTO programs VALUES
(1, '呪術廻戦 第一期', '呪術廻戦第一期を一挙放送！'),
(2, '鬼滅の刃 第一期', '鬼滅の刃第一期を一挙放送！'),
(3, 'ドクターX', '人気医療ドラマ'),
(4, '月曜から夜ふかし', '人気バラエティ番組'),
(5, 'SASUKE', '究極の障害物レース'),
(6, '呪術廻戦 第二期', '呪術廻戦第二期を一挙放送！'),
(7, '鬼滅の刃 第二期', '鬼滅の刃第二期を一挙放送！');
```

番組とジャンルのデータ投入
```
INSERT INTO program_to_genres VALUES
(1, 1),
(2, 1),
(6, 1),
(7, 1),
(3, 2),
(4, 3),
(5, 5);
```

シーズンデータ投入
```
INSERT INTO seasons VALUES
(1, 1, 1),
(2, 2, 1),
(3, 3, 1),
(4, 6, 2),
(5, 7, 2);
```

エピソードデータ投入
```
INSERT INTO episodes VALUES
(1, 1, 1, '呪術廻戦 #1', '両面宿儺', 24, '2023-01-01 00:00:00'),
(2, 1, 2, '呪術廻戦 #2', '自分のために', 24, '2023-01-08 00:00:00'),
(3, 2, 1, '鬼滅の刃 #1', '残酷', 24, '2023-02-01 00:00:00'),
(4, 3, 1, 'ドクターX #1', '私、失敗しないので', 54, '2023-03-01 00:00:00'),
(5, 4, 1, '呪術廻戦2期 #1', '懐玉', 24, '2024-01-01 00:00:00'),
(6, 5, 1, '鬼滅の刃2期 #1', '音柱・宇髄天元', 24, '2024-02-01 00:00:00');
```

番組枠データ投入
```
INSERT INTO program_slots VALUES
(1, 1, 1, '2026-02-07 20:00:00', '2026-02-07 20:30:00')
(2, 1, 2, '2026-02-07 20:30:00', '2026-02-07 21:00:00'),
(3, 2, 3, '2026-02-07 21:00:00', '2026-02-07 21:30:00'),
(4, 3, 4, '2026-02-07 22:00:00', '2026-02-07 23:00:00'),
(5, 2, 5, '2026-02-07 19:00:00', '2026-02-07 19:30:00'),
(6, 2, 6, '2026-02-07 19:30:00', '2026-02-07 20:00:00'),
(7, 1, 1, '2026-02-08 20:00:00', '2026-02-08 20:30:00'),
(8, 1, 2, '2026-02-08 20:30:00', '2026-02-08 21:00:00'),
(9, 3, 4, '2026-02-08 22:00:00', '2026-02-08 23:00:00'),
(10, 2, 3, '2026-02-09 21:00:00', '2026-02-09 21:30:00'),
(11, 5, 5, '2026-02-09 22:00:00', '2026-02-09 22:30:00'),
(12, 1, 1, '2026-02-10 20:00:00', '2026-02-10 20:30:00'),
(13, 2, 6, '2026-02-10 20:30:00', '2026-02-10 21:00:00'),
(14, 3, 4, '2026-02-11 22:00:00', '2026-02-11 23:00:00'),
(15, 1, 2, '2026-02-12 20:00:00', '2026-02-12 20:30:00'),
(16, 2, 3, '2026-02-12 21:00:00', '2026-02-12 21:30:00'),
(17, 6, 5, '2026-02-13 19:00:00', '2026-02-13 19:30:00'),
(18, 6, 5, '2026-02-13 19:30:00', '2026-02-13 20:00:00'),
(19, 1, 1, '2026-02-01 20:00:00', '2026-02-01 20:30:00'),
(20, 3, 4, '2026-02-01 22:00:00', '2026-02-01 23:00:00'),
(21, 1, 2, '2026-02-02 20:00:00', '2026-02-02 20:30:00'),
(22, 2, 3, '2026-02-02 21:00:00', '2026-02-02 21:30:00'),
(23, 2, 5, '2026-02-03 19:00:00', '2026-02-03 19:30:00'),
(24, 3, 4, '2026-02-03 22:00:00', '2026-02-03 23:00:00'),
(25, 1, 1, '2026-02-04 20:00:00', '2026-02-04 20:30:00'),
(26, 1, 2, '2026-02-04 20:30:00', '2026-02-04 21:00:00'),
(27, 2, 6, '2026-02-05 19:30:00', '2026-02-05 20:00:00'),
(28, 3, 4, '2026-02-05 22:00:00', '2026-02-05 23:00:00'),
(29, 1, 1, '2026-02-06 20:00:00', '2026-02-06 20:30:00'),
(30, 2, 3, '2026-02-06 21:00:00', '2026-02-06 21:30:00');
```

視聴データ投入
```
INSERT INTO watches VALUES
(1, 1),
(2, 1),
(3, 1),
(1, 2),
(4, 2),
(5, 3),
(2, 3),
(3, 4),
(4, 5),
(5, 6),
(1, 19),
(2, 19),
(3, 20),
(1, 21),
(4, 22),
(2, 23),
(5, 23),
(3, 24),
(1, 25),
(2, 25),
(3, 26),
(4, 27),
(5, 28),
(1, 29),
(2, 29),
(3, 30),
(4, 30);
```

視聴KPIデータ投入
```
INSERT INTO watch_kpi VALUES
(1, 3),
(2, 2),
(3, 2),
(4, 1),
(5, 1),
(6, 1);
```

### 3-2. データ確認
投入したデータを確認していきます。

ユーザーデータ確認
```
SELECT * FROM users;
```

チャンネルデータ確認
```
SELECT * FROM channels;
```

ジャンルデータ確認
```
SELECT * FROM genres;
```

番組データ確認
```
SELECT * FROM programs;
```

番組とジャンルデータ確認
```
SELECT * FROM program_to_genres;
```

シーズンデータ確認
```
SELECT * FROM seasons;
```

エピソードデータ確認
```
SELECT * FROM episodes;
```

番組枠データ確認
```
SELECT * FROM program_slots;
```

視聴データ確認
```
SELECT * FROM watches;
```

視聴KPIデータ確認
```
SELECT * FROM watch_kpi;
```
