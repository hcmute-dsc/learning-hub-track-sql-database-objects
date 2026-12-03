# SQL: database objects

Những thứ sống bên trong database ngoài bảng: index cho truy vấn nhanh, transaction giữ dữ liệu đúng, function, stored procedure, trigger, view, và đọc kế hoạch thực thi với EXPLAIN. Cần học xong track SQL trung cấp trước.

Nguồn: tách từ [sql-30-days](https://github.com/hcmute-dsc/learning-hub-track-sql-30-days) @ `0fbf73d`, gốc là [hcmute-dsc/sql-challenge](https://github.com/hcmute-dsc/sql-challenge) (giấy phép MIT).

## Chuẩn bị môi trường

Cần Docker. Trong thư mục này chạy `docker compose up -d`, xem [setup/README.md](setup/README.md). Đã dựng ở track SQL cơ bản thì dùng lại, không cần dựng lần nữa.

## Mục lục

### Chương 1: Index, transaction và các đối tượng database

- [Index](modules/01-database-objects/lessons/01-index.md)
- [Transaction và ACID](modules/01-database-objects/lessons/02-transactions-acid.md)
- [Function và Stored Procedure](modules/01-database-objects/lessons/03-stored-procedures-functions.md)
- [Trigger](modules/01-database-objects/lessons/04-triggers.md)
- [View và materialized view](modules/01-database-objects/lessons/05-views.md)
- [Đọc kế hoạch thực thi với EXPLAIN](modules/01-database-objects/lessons/06-query-performance.md)
- [Ôn tập: database objects](modules/01-database-objects/lessons/07-review.md)
- [Bài tập: Index](modules/01-database-objects/exercises/index-exercises/statement.md)
- [Bài tập: Transaction và ACID](modules/01-database-objects/exercises/transactions-acid-exercises/statement.md)
- [Bài tập: Function và Stored Procedure](modules/01-database-objects/exercises/stored-procedures-functions-exercises/statement.md)
- [Bài tập: Trigger](modules/01-database-objects/exercises/triggers-exercises/statement.md)
- [Bài tập: View và materialized view](modules/01-database-objects/exercises/views-exercises/statement.md)
- [Bài tập: Đọc kế hoạch thực thi với EXPLAIN](modules/01-database-objects/exercises/query-performance-exercises/statement.md)
- [Bài tập: Ôn tập database objects](modules/01-database-objects/exercises/review-3-exercises/statement.md)

## Bộ track SQL

1. [SQL cơ bản: truy vấn dữ liệu](https://learn.hcmute-dsc.io.vn/tracks/sql-30-days)
2. [SQL trung cấp](https://learn.hcmute-dsc.io.vn/tracks/sql-intermediate)
3. **SQL: database objects** (track này)
4. [SQL trong thực tế](https://learn.hcmute-dsc.io.vn/tracks/sql-in-practice)
