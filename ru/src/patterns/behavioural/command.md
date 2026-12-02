# Команда

## Описание

Основная идея паттерна «команда» состоит в том, чтобы вынести действия в
отдельные объекты и передавать их как параметры.

## Мотивация

Предположим, у нас есть последовательность действий или транзакций,
инкапсулированных в виде объектов. Мы хотим, чтобы эти действия или команды были
выполнены или вызваны в некотором порядке позже, в другое время. Эти команды
также могут запускаться в результате некоторого события. Например, когда
пользователь нажимает кнопку или при поступлении пакета данных. Кроме того, эти
команды могут поддерживать отмену. Это может оказаться полезным для операций
редактора. Возможно, мы захотим хранить журналы выполненных команд, чтобы позже
можно было повторно применить изменения, если система даст сбой.

## Пример

Определим две операции с базой данных: `create table` и `add field`. Каждая из
этих операций — это команда, которая знает, как отменить команду, например
`drop table` и `remove field`. Когда пользователь вызывает операцию миграции
базы данных, каждая команда выполняется в определённом порядке, а когда
пользователь вызывает операцию отката, весь набор команд вызывается в обратном
порядке.

## Подход: использование объектов типажей

Мы определяем общий типаж, который инкапсулирует нашу команду с двумя
операциями: `execute` и `rollback`. Все `structs` команд должны реализовывать
этот типаж.

```rust
pub trait Migration {
    fn execute(&self) -> &str;
    fn rollback(&self) -> &str;
}

pub struct CreateTable;
impl Migration for CreateTable {
    fn execute(&self) -> &str {
        "create table"
    }
    fn rollback(&self) -> &str {
        "drop table"
    }
}

pub struct AddField;
impl Migration for AddField {
    fn execute(&self) -> &str {
        "add field"
    }
    fn rollback(&self) -> &str {
        "remove field"
    }
}

struct Schema {
    commands: Vec<Box<dyn Migration>>,
}

impl Schema {
    fn new() -> Self {
        Self { commands: vec![] }
    }

    fn add_migration(&mut self, cmd: Box<dyn Migration>) {
        self.commands.push(cmd);
    }

    fn execute(&self) -> Vec<&str> {
        self.commands.iter().map(|cmd| cmd.execute()).collect()
    }
    fn rollback(&self) -> Vec<&str> {
        self.commands
            .iter()
            .rev() // reverse iterator's direction
            .map(|cmd| cmd.rollback())
            .collect()
    }
}

fn main() {
    let mut schema = Schema::new();

    let cmd = Box::new(CreateTable);
    schema.add_migration(cmd);
    let cmd = Box::new(AddField);
    schema.add_migration(cmd);

    assert_eq!(vec!["create table", "add field"], schema.execute());
    assert_eq!(vec!["remove field", "drop table"], schema.rollback());
}
```

## Подход: использование указателей на функции

Мы могли бы пойти другим путём: создать каждую отдельную команду как отдельную
функцию и хранить указатели на функции, чтобы вызвать эти функции позже, в
другое время. Поскольку указатели на функции реализуют все три типажа — `Fn`,
`FnMut` и `FnOnce`, — мы могли бы также передавать и хранить замыкания вместо
указателей на функции.

```rust
type FnPtr = fn() -> String;
struct Command {
    execute: FnPtr,
    rollback: FnPtr,
}

struct Schema {
    commands: Vec<Command>,
}

impl Schema {
    fn new() -> Self {
        Self { commands: vec![] }
    }
    fn add_migration(&mut self, execute: FnPtr, rollback: FnPtr) {
        self.commands.push(Command { execute, rollback });
    }
    fn execute(&self) -> Vec<String> {
        self.commands.iter().map(|cmd| (cmd.execute)()).collect()
    }
    fn rollback(&self) -> Vec<String> {
        self.commands
            .iter()
            .rev()
            .map(|cmd| (cmd.rollback)())
            .collect()
    }
}

fn add_field() -> String {
    "add field".to_string()
}

fn remove_field() -> String {
    "remove field".to_string()
}

fn main() {
    let mut schema = Schema::new();
    schema.add_migration(|| "create table".to_string(), || "drop table".to_string());
    schema.add_migration(add_field, remove_field);
    assert_eq!(vec!["create table", "add field"], schema.execute());
    assert_eq!(vec!["remove field", "drop table"], schema.rollback());
}
```

## Подход: использование объектов типажа `Fn`

Наконец, вместо определения общего типажа команд мы могли бы хранить каждую
команду, реализующую типаж `Fn`, отдельно в векторах.

```rust
type Migration<'a> = Box<dyn Fn() -> &'a str>;

struct Schema<'a> {
    executes: Vec<Migration<'a>>,
    rollbacks: Vec<Migration<'a>>,
}

impl<'a> Schema<'a> {
    fn new() -> Self {
        Self {
            executes: vec![],
            rollbacks: vec![],
        }
    }
    fn add_migration<E, R>(&mut self, execute: E, rollback: R)
    where
        E: Fn() -> &'a str + 'static,
        R: Fn() -> &'a str + 'static,
    {
        self.executes.push(Box::new(execute));
        self.rollbacks.push(Box::new(rollback));
    }
    fn execute(&self) -> Vec<&str> {
        self.executes.iter().map(|cmd| cmd()).collect()
    }
    fn rollback(&self) -> Vec<&str> {
        self.rollbacks.iter().rev().map(|cmd| cmd()).collect()
    }
}

fn add_field() -> &'static str {
    "add field"
}

fn remove_field() -> &'static str {
    "remove field"
}

fn main() {
    let mut schema = Schema::new();
    schema.add_migration(|| "create table", || "drop table");
    schema.add_migration(add_field, remove_field);
    assert_eq!(vec!["create table", "add field"], schema.execute());
    assert_eq!(vec!["remove field", "drop table"], schema.rollback());
}
```

## Обсуждение

Если наши команды невелики и могут быть определены как функции или переданы как
замыкание, то использование указателей на функции может быть предпочтительнее,
поскольку оно не задействует динамическую диспетчеризацию. Но если наша команда
— это целая структура с набором функций и переменных, определённая как отдельный
модуль, то более подходящим будет использование объектов типажей. Пример
применения можно найти в [`actix`](https://actix.rs/), который использует
объекты типажей при регистрации функции-обработчика для маршрутов. В случае
использования объектов типажа `Fn` мы можем создавать и использовать команды так
же, как в случае с указателями на функции.

Что касается производительности, всегда есть компромисс между
производительностью и простотой и организацией кода. Статическая диспетчеризация
даёт более высокую производительность, тогда как динамическая диспетчеризация
обеспечивает гибкость при структурировании приложения.

## См. также

- [Паттерн «команда»](https://en.wikipedia.org/wiki/Command_pattern)

- [Ещё один пример паттерна
  `command`](https://web.archive.org/web/20210223131236/https://chercher.tech/rust/command-design-pattern-rust)