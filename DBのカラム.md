```sql

mysql> select * from record where record_id = 1;

mysql> show columns from record;
+-------------------+--------------+------+-----+---------+-------+
| Field             | Type         | Null | Key | Default | Extra |
+-------------------+--------------+------+-----+---------+-------+
| record_id         | varchar(64)  | NO   | PRI | NULL    |       |
| status            | varchar(16)  | NO   |     | NULL    |       |
| title             | varchar(128) | NO   |     | NULL    |       |
| detail            | varchar(512) | NO   |     | NULL    |       |
| category_id       | bigint       | NO   |     | NULL    |       |
| application_group | bigint       | NO   |     | NULL    |       |
| created_by        | bigint       | NO   |     | NULL    |       |
| created_at        | timestamp    | NO   |     | NULL    |       |
| updated_at        | timestamp    | NO   |     | NULL    |       |
+-------------------+--------------+------+-----+---------+-------+
9 rows in set (0.01 sec)

mysql> show columns from group_member;
+------------+------------+------+-----+---------+-------+
| Field      | Type       | Null | Key | Default | Extra |
+------------+------------+------+-----+---------+-------+
| group_id   | bigint     | NO   | PRI | NULL    |       |
| user_id    | bigint     | NO   | PRI | NULL    |       |
| is_primary | tinyint(1) | NO   |     | 1       |       |
+------------+------------+------+-----+---------+-------+
3 rows in set (0.00 sec)

mysql> show columns from user;
+---------+-------------+------+-----+---------+----------------+
| Field   | Type        | Null | Key | Default | Extra          |
+---------+-------------+------+-----+---------+----------------+
| user_id | bigint      | NO   | PRI | NULL    | auto_increment |
| name    | varchar(32) | NO   |     | NULL    |                |
| kana    | varchar(32) | NO   |     | NULL    |                |
+---------+-------------+------+-----+---------+----------------+
3 rows in set (0.00 sec)

mysql> show columns from group_info;
+----------+-------------+------+-----+---------+----------------+
| Field    | Type        | Null | Key | Default | Extra          |
+----------+-------------+------+-----+---------+----------------+
| group_id | bigint      | NO   | PRI | NULL    | auto_increment |
| name     | varchar(32) | NO   |     | NULL    |                |
| kana     | varchar(32) | NO   |     | NULL    |                |
+----------+-------------+------+-----+---------+----------------+
3 rows in set (0.00 sec)


mysql> show columns from category;
+-------------+-------------+------+-----+---------+----------------+
| Field       | Type        | Null | Key | Default | Extra          |
+-------------+-------------+------+-----+---------+----------------+
| category_id | bigint      | NO   | PRI | NULL    | auto_increment |
| name        | varchar(32) | NO   |     | NULL    |                |
+-------------+-------------+------+-----+---------+----------------+
2 rows in set (0.01 sec)

mysql> show columns from record_item_file;
+--------------------------+-------------+------+-----+---------+----------------+
| Field                    | Type        | Null | Key | Default | Extra          |
+--------------------------+-------------+------+-----+---------+----------------+
| item_id                  | bigint      | NO   | PRI | NULL    | auto_increment |
| linked_record_id         | varchar(64) | NO   |     | NULL    |                |
| linked_file_id           | varchar(64) | NO   |     | NULL    |                |
| linked_thumbnail_file_id | varchar(64) | NO   |     | NULL    |                |
| created_at               | timestamp   | NO   |     | NULL    |                |
+--------------------------+-------------+------+-----+---------+----------------+
5 rows in set (0.00 sec)

mysql> show columns from file;
+---------+---------------+------+-----+---------+-------+
| Field   | Type          | Null | Key | Default | Extra |
+---------+---------------+------+-----+---------+-------+
| file_id | varchar(64)   | NO   | PRI | NULL    |       |
| path    | varchar(1024) | NO   |     | NULL    |       |
| name    | varchar(256)  | NO   |     | NULL    |       |
+---------+---------------+------+-----+---------+-------+
3 rows in set (0.00 sec)
```
