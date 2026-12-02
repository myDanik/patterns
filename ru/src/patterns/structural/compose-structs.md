# Разложение структуры для независимого заимствования

## Описание

Иногда большая структура вызывает проблемы с проверкой заимствований: хотя поля
можно заимствовать независимо, иногда вся структура в итоге используется
целиком, что препятствует другим её использованиям. Решением может быть
разложение структуры на несколько меньших структур. Затем скомпонуйте их вместе
в исходную структуру. После этого каждую структуру можно заимствовать отдельно,
и поведение становится более гибким.

Это часто ведёт к лучшему дизайну и в других отношениях: применение этого
паттерна проектирования часто выявляет меньшие единицы функциональности.

## Пример

Вот надуманный пример того, как проверка заимствований разрушает наш план
использовать структуру:

```rust,ignore
struct Database {
    connection_string: String,
    timeout: u32,
    pool_size: u32,
}

fn print_database(database: &Database) {
    println!("Connection string: {}", database.connection_string);
    println!("Timeout: {}", database.timeout);
    println!("Pool size: {}", database.pool_size);
}

fn main() {
    let mut db = Database {
        connection_string: "initial string".to_string(),
        timeout: 30,
        pool_size: 100,
    };

    let connection_string = &mut db.connection_string;
    print_database(&db);
    *connection_string = "new string".to_string();
}
```

Компилятор выдаёт следующие ошибки:

```ignore
let connection_string = &mut db.connection_string;
                        ------------------------- mutable borrow occurs here
print_database(&db);
               ^^^ immutable borrow occurs here
*connection_string = "new string".to_string();
------------------ mutable borrow later used here
```

Мы можем применить этот паттерн проектирования и переделать `Database` в три
меньшие структуры, тем самым решив проблему проверки заимствований:

```rust
// Database is now composed of three structs - ConnectionString, Timeout and PoolSize.
// Let's decompose it into smaller structs
#[derive(Debug, Clone)]
struct ConnectionString(String);

#[derive(Debug, Clone, Copy)]
struct Timeout(u32);

#[derive(Debug, Clone, Copy)]
struct PoolSize(u32);

// We then compose these smaller structs back into `Database`
struct Database {
    connection_string: ConnectionString,
    timeout: Timeout,
    pool_size: PoolSize,
}

// print_database can then take ConnectionString, Timeout and Poolsize struct instead
fn print_database(connection_str: ConnectionString, timeout: Timeout, pool_size: PoolSize) {
    println!("Connection string: {connection_str:?}");
    println!("Timeout: {timeout:?}");
    println!("Pool size: {pool_size:?}");
}

fn main() {
    // Initialize the Database with the three structs
    let mut db = Database {
        connection_string: ConnectionString("localhost".to_string()),
        timeout: Timeout(30),
        pool_size: PoolSize(100),
    };

    let connection_string = &mut db.connection_string;
    print_database(connection_string.clone(), db.timeout, db.pool_size);
    *connection_string = ConnectionString("new string".to_string());
}
```

## Мотивация

Этот паттерн наиболее полезен, когда у вас есть структура, в которой оказалось
много полей, которые вы хотите заимствовать независимо. Тем самым в итоге
достигается более гибкое поведение.

## Преимущества

Разложение структур позволяет обходить ограничения проверки заимствований. И
часто это даёт лучший дизайн.

## Недостатки

Это может привести к более многословному коду. А иногда меньшие структуры не
являются хорошими абстракциями, и поэтому мы получаем худший дизайн. Вероятно,
это «запах кода», указывающий на то, что программу следует каким-то образом
отрефакторить.

## Обсуждение

Этот паттерн не требуется в языках, где нет проверки заимствований, так что в
этом смысле он уникален для Rust. Однако создание меньших единиц
функциональности часто ведёт к более чистому коду: широко признанный принцип
программной инженерии, независимый от языка.

Этот паттерн опирается на то, что проверка заимствований Rust позволяет
заимствовать поля независимо друг от друга. В примере проверка заимствований
знает, что `a.b` и `a.c` различны и могут быть заимствованы независимо; она не
пытается заимствовать всё `a`, что сделало бы этот паттерн бесполезным.