## 核心原則：服務不用 owner 連線，權限由群組決定

應用程式服務**不要**用 owner 帳號連線。owner 只負責「擁有物件」，設為 NOLOGIN；服務用一般登入帳號，靠加入群組取得剛好夠用的權限。

為什麼服務不能用 owner：

* **權限收不回來**：owner 永遠可以 ALTER、DROP、TRUNCATE 自己的表，這些權限無法 REVOKE。
* **RLS 會失效**：Row Level Security 預設不套用在 owner 身上，除非另外設 `FORCE ROW LEVEL SECURITY`。
* **出事範圍最大**：SQL injection 或程式 bug 時，owner 身分可以直接刪表，一般帳號最多只能動資料。
* **稽核不清楚**：所有服務共用 owner，就分不出是誰做的。

四個角色各司其職：

| 角色 | 能否登入 | 負責什麼 | 誰使用 |
|----|----|----|----|
| app_owner | 否 | 擁有 schema 與所有表 | 沒人直接登入 |
| app_migrator | 是 | 執行 DDL，需先 `SET ROLE app_owner` | 部署、migration |
| app_rw（群組） | 否 | 讀寫資料（SELECT/INSERT/UPDATE/DELETE） | app_svc 加入 |
| app_ro（群組） | 否 | 唯讀（SELECT） | app_report 加入 |

```mermaid

flowchart LR
  M[app_migrator<br/>登入帳號] -- SET ROLE --> O[app_owner<br/>NOLOGIN]
  O -- 擁有 --> T[(schema app<br/>所有表)]
  S[app_svc<br/>服務帳號] -- 成員 --> RW[app_rw<br/>讀寫群組]
  R[app_report<br/>報表帳號] -- 成員 --> RO[app_ro<br/>唯讀群組]
  RW -- DML --> T
  RO -- SELECT --> T
```

 ![](https://cortex.kh.asegroup.com/api/attachments.redirect?id=8575619f-be2b-42b3-8970-3e1dfae97541 " =772x387")


判斷方式：服務只查資料就加入 `app_ro`，要寫資料就加入 `app_rw`，要改表結構則交給 migration 流程，不給服務。若同一個資料庫放多套系統，每套系統各用一個 schema，並各自建立 owner / rw / ro 三個角色。

## 帳號類型與權限層級

PostgreSQL 的帳號都是 role，`CREATE USER` 等於 `CREATE ROLE ... LOGIN`，差別只在能否登入。

| 類型 | 典型屬性 | 用途 | 注意事項 |
|----|----|----|----|
| Superuser（postgres） | `SUPERUSER` | 安裝、緊急維護 | 略過所有權限檢查和 RLS，用它測試會掩蓋問題 |
| 管理帳號 | `CREATEROLE`、`CREATEDB` | 日常開帳號、建資料庫 | PG 16 起只能管理自己建立或有 ADMIN OPTION 的角色 |
| 物件擁有者 | `NOLOGIN` | 擁有 schema、table、view | 只有 owner 能 ALTER、DROP、建索引 |
| 群組角色 | `NOLOGIN` | 權限集合（讀寫、唯讀） | 權限只授予群組，不直接給個人 |
| 登入帳號 | `LOGIN` | 應用程式或人員使用 | 只負責加入群組，本身不持有權限 |
| 內建角色 | `pg_read_all_data`、`pg_write_all_data`、`pg_monitor`、`pg_maintain`（17+） | 快速授權 | 涵蓋所有 schema，範圍很大 |

權限分四層，缺任何一層都會出現 permission denied：


1. **叢集層**：role 屬性（LOGIN、CREATEDB），以及 `pg_hba.conf` 是否允許連線。
2. **資料庫層**：`CONNECT`、`CREATE`、`TEMP`。
3. **Schema 層**：`USAGE`（看得見物件）、`CREATE`（能建物件）。
4. **物件層**：
   * Table：`SELECT / INSERT / UPDATE / DELETE / TRUNCATE / REFERENCES / TRIGGER / MAINTAIN`
   * Sequence：`USAGE / SELECT / UPDATE`
   * Function：`EXECUTE`

兩個最常被忽略的特性：

* `GRANT ... ON ALL TABLES` 只影響**現有**的表，之後新建的表要靠 `ALTER DEFAULT PRIVILEGES`。
* `ALTER DEFAULT PRIVILEGES FOR ROLE X` 只對 **X 建立**的物件生效。用 postgres 建表時，設在 app_owner 上的預設權限不會套用。

## 建置腳本

依序執行三個步驟即可完成整套架構；範例資料庫為 `appdb`、schema 為 `app`，請依實際系統替換名稱。

### Step 1：以 postgres 連線執行

```sql
-- 管理帳號（非 superuser）
CREATE ROLE dba_admin WITH LOGIN CREATEDB CREATEROLE PASSWORD '強密碼';

-- 擁有者與群組（都不能登入）
CREATE ROLE app_owner NOLOGIN;
CREATE ROLE app_rw    NOLOGIN;
CREATE ROLE app_ro    NOLOGIN;

-- 實際登入帳號
CREATE ROLE app_migrator WITH LOGIN PASSWORD '強密碼';
CREATE ROLE app_svc      WITH LOGIN PASSWORD '強密碼' CONNECTION LIMIT 50;
CREATE ROLE app_report   WITH LOGIN PASSWORD '強密碼';

-- migrator 不繼承 owner 權限，必須 SET ROLE 才能建表（PG 16+ 語法）
-- 好處：忘記 SET ROLE 時直接報錯，不會產生 owner 錯誤的表
GRANT app_owner TO app_migrator WITH INHERIT FALSE, SET TRUE;

-- 服務與報表帳號加入群組
GRANT app_rw TO app_svc;
GRANT app_ro TO app_report;

-- 建立資料庫，owner 設為 app_owner

CREATE DATABASE appdb OWNER app_owner;
REVOKE ALL ON DATABASE appdb FROM PUBLIC;
GRANT CONNECT ON DATABASE appdb TO app_rw, app_ro, app_migrator;
```

Step 2：切換到 appdb 執行（仍用 postgres）

```sql
\c appdb

-- 使用專屬 schema（PG 15 起一般帳號預設不能在 public 建表）
CREATE SCHEMA app AUTHORIZATION app_owner;
GRANT USAGE ON SCHEMA app TO app_rw, app_ro;

-- 預設搜尋路徑，避免 relation does not exist

ALTER DATABASE appdb SET search_path = app, public;

-- ① 現有物件
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES    IN SCHEMA app TO app_rw;
GRANT USAGE, SELECT                  ON ALL SEQUENCES IN SCHEMA app TO app_rw;
GRANT SELECT                         ON ALL TABLES    IN SCHEMA app TO app_ro;

-- ② 未來物件（FOR ROLE 必須是實際建立物件的角色）
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
    GRANT USAGE, SELECT ON SEQUENCES TO app_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
    GRANT SELECT ON TABLES TO app_ro;
```

Step 3：執行 DDL 或 migration

```sql
-- 以 app_migrator 登入後先切換身分
SET ROLE app_owner;

CREATE TABLE app.orders (
    id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name text NOT NULL
);
-- owner 為 app_owner，app_rw、app_ro 自動取得權限

RESET ROLE;
```

Alembic 等 migration 工具可在連線建立後先執行 `SET ROLE app_owner`，確保所有物件 owner 一致。新表建議用 IDENTITY 欄位，INSERT 時不需額外授予 sequence 權限；SERIAL 欄位則需要。

## 帳號維護語法

日常新增帳號只需「建立 + 加入群組」；刪除帳號必須先轉移物件，否則會卡住。

### 新增服務帳號

```sql

CREATE ROLE app_svc2 WITH LOGIN PASSWORD '強密碼';
GRANT app_rw TO app_svc2;   -- 加入群組即可，不用逐表授權
```

修改密碼、停用、設定期限

```sql

ALTER ROLE app_svc PASSWORD '新密碼';
ALTER ROLE app_svc NOLOGIN;                    -- 停用，建議先停用再刪除
ALTER ROLE app_svc VALID UNTIL '2026-12-31';
ALTER ROLE app_svc SET statement_timeout = '30s';
```

收回權限

```sql

REVOKE app_rw FROM app_svc;   -- 從群組移除

-- 群組改為不能刪除資料：現有表與未來表都要改
REVOKE DELETE ON ALL TABLES IN SCHEMA app FROM app_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
    REVOKE DELETE ON TABLES FROM app_rw;
```

直接對個人 REVOKE 不一定有效：只要他仍屬於有該權限的群組，或 PUBLIC 有權限，權限就還在。 刪除帳號

```sql
-- 1. 踢掉現有連線
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity WHERE usename = 'old_user';

-- 2. 在「每一個」有他物件的資料庫各執行一次
\c appdb

REASSIGN OWNED BY old_user TO app_owner;   -- 物件轉給 app_owner

DROP OWNED BY old_user;                    -- 清除剩餘權限設定

-- 3. 所有資料庫處理完後
DROP ROLE old_user;
```

## 常見錯誤對照表

「postgres 正常、一般帳號出錯」多半是 owner 或預設權限問題，先看前四列。

| 錯誤訊息 | 原因 | 解法 |
|----|----|----|
| `permission denied for table xxx`（舊表可以、新表不行） | 新表由 postgres 建立，沒套到 default privileges | 批次修正 owner，之後一律 `SET ROLE app_owner` 建表 |
| `must be owner of table xxx` | ALTER、DROP、CREATE INDEX 只有 owner 能做 | 用 app_migrator 登入並 `SET ROLE app_owner` |
| `permission denied for schema app` | 缺少 schema USAGE | `GRANT USAGE ON SCHEMA app TO ...` |
| `permission denied for sequence xxx_id_seq` | SERIAL 欄位需要 sequence 權限 | `GRANT USAGE, SELECT ON ALL SEQUENCES ...`，或改用 IDENTITY |
| `permission denied for schema public`（建表時） | PG 15 起 public 預設不開放 CREATE | 改用專屬 schema |
| `relation "xxx" does not exist`（表明明存在） | search_path 未包含該 schema，或表名大小寫有加引號 | 設定 search_path，或寫成 `app.xxx` |
| `role "x" cannot be dropped because some objects depend on it` | 仍擁有物件或持有權限 | 每個資料庫先 REASSIGN OWNED 再 DROP OWNED |
| postgres 查得到資料，一般帳號查不到 | 表有 RLS，superuser 會略過 | 檢查 `pg_policies` |
| VACUUM、ANALYZE 出現 `must be owner` | 缺少維護權限 | PG 17+：`GRANT pg_maintain TO ...` 或 `GRANT MAINTAIN ON ...` |
| app_migrator 建表出現 `permission denied for schema app` | 忘記 `SET ROLE app_owner`（INHERIT FALSE 的保護作用） | 先 `SET ROLE app_owner` |
| `password authentication failed`、`no pg_hba.conf entry` | 連線設定問題 | 見「PG 18 連線與密碼」 |

## 排查語法

最準確的測試方法是 `SET ROLE` 成實際帳號去執行，不要用 postgres 測。

```sql
-- 目前身分
SELECT current_user, session_user;

-- 所有帳號與屬性
SELECT rolname, rolsuper, rolcreaterole, rolcreatedb, rolcanlogin,
       rolconnlimit, rolvaliduntil

FROM pg_roles WHERE rolname !~ '^pg_' ORDER BY 1;

-- 群組成員關係（PG 16+ 含 inherit / set 選項）
SELECT r.rolname AS group_role, m.rolname AS member,
       am.admin_option, am.inherit_option, am.set_option

FROM pg_auth_members am

JOIN pg_roles r ON r.oid = am.roleid

JOIN pg_roles m ON m.oid = am.member

ORDER BY 1, 2;

-- 找出 owner 不對的表
SELECT schemaname, tablename, tableowner

FROM pg_tables

WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
  AND tableowner <> 'app_owner';

-- 直接檢查某帳號的權限
SELECT has_database_privilege('app_svc', 'appdb', 'CONNECT')  AS db_connect,
       has_schema_privilege('app_svc', 'app', 'USAGE')         AS schema_usage,
       has_table_privilege('app_svc', 'app.orders', 'INSERT')  AS tbl_insert;

-- 模擬該帳號實際測試
SET ROLE app_svc;
SELECT * FROM app.orders LIMIT 1;
RESET ROLE;
```

psql 快捷指令：`\du+`（帳號）、`\dn+`（schema 權限）、`\dp app.*`（物件權限）、`\ddp`（預設權限）。

### 批次修正 owner

`REASSIGN OWNED BY postgres` 會因為動到系統物件而失敗，所以用迴圈逐一轉移：

```sql

DO $$
DECLARE r record;
BEGIN
  FOR r IN
    SELECT n.nspname, c.relname, c.relkind
    FROM pg_class c
    JOIN pg_namespace n ON n.oid = c.relnamespace
    WHERE n.nspname = 'app'
      AND c.relkind IN ('r','p','v','m','f')
      AND pg_get_userbyid(c.relowner) <> 'app_owner'
  LOOP
    EXECUTE format('ALTER %s %I.%I OWNER TO app_owner',
      CASE r.relkind
        WHEN 'v' THEN 'VIEW'
        WHEN 'm' THEN 'MATERIALIZED VIEW'
        WHEN 'f' THEN 'FOREIGN TABLE'
        ELSE 'TABLE'
      END,
      r.nspname, r.relname);
  END LOOP;
END $$;
```

表的 owner 改掉後，附屬的 IDENTITY 或 SERIAL sequence 會一起轉移。Function 要另外用 `ALTER FUNCTION ... OWNER TO` 處理。轉移完成後，舊表仍需補跑 Step 2 的「① 現有物件」GRANT。

## PG 18 連線與密碼

PG 18 已將 MD5 密碼驗證標記為棄用，設定 MD5 密碼會出現警告，請統一使用 `scram-sha-256`。

`pg_hba.conf` 範例，`+群組名` 代表該群組的所有成員：

```
# TYPE  DATABASE  USER          ADDRESS          METHOD

host    appdb     +app_rw       10.0.0.0/24      scram-sha-256

host    appdb     +app_ro       10.0.0.0/24      scram-sha-256

host    appdb     app_migrator  10.0.0.5/32      scram-sha-256

host    all       postgres      127.0.0.1/32     scram-sha-256
```

修改後重新載入並檢查：

```sql

SELECT pg_reload_conf();

-- 設定檔是否有語法錯誤
SELECT * FROM pg_hba_file_rules WHERE error IS NOT NULL;

-- 仍是 MD5 的密碼（重設密碼後才會轉成 SCRAM）
SELECT rolname FROM pg_authid WHERE rolpassword LIKE 'md5%';
```

## 上線前檢查清單

每套系統上線或交接前，逐項確認：

* 應用程式連線字串使用 app_svc（或 app_report），不是 postgres 或 app_owner
* app_owner、app_rw、app_ro 皆為 NOLOGIN
* 所有表的 owner 都是 app_owner（執行「找出 owner 不對的表」結果為空）
* `\ddp` 可看到 app_owner 在 schema app 的預設權限
* 用 `SET ROLE app_svc` 實際跑過 SELECT、INSERT、UPDATE、DELETE
* 用 `SET ROLE app_report` 確認只能 SELECT
* migration 流程會先 `SET ROLE app_owner`
* `pg_hba.conf` 只允許必要網段，全部使用 scram-sha-256
* 沒有殘留 MD5 密碼
* 離職或停用的帳號已 NOLOGIN 或完成刪除流程

