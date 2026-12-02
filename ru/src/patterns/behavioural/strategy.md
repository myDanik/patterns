# Стратегия (она же «политика»)

## Описание

[Паттерн проектирования
«стратегия»](https://en.wikipedia.org/wiki/Strategy_pattern) — это приём,
который обеспечивает разделение ответственности. Он также позволяет разделять
программные модули с помощью [инверсии
зависимостей](https://en.wikipedia.org/wiki/Dependency_inversion_principle).

Основная идея паттерна «стратегия» в том, что при наличии алгоритма, решающего
конкретную задачу, мы определяем только скелет алгоритма на абстрактном уровне,
а конкретную реализацию алгоритма выносим в отдельные части.

Таким образом, клиент, использующий алгоритм, может выбрать конкретную
реализацию, тогда как общий ход работы алгоритма остаётся неизменным. Иными
словами, абстрактная спецификация класса не зависит от конкретной реализации
производного класса, но конкретная реализация должна следовать абстрактной
спецификации. Именно поэтому это называется «инверсией зависимостей».

## Мотивация

Представьте, что мы работаем над проектом, который каждый месяц генерирует
отчёты. Нам нужно, чтобы отчёты генерировались в разных форматах (стратегиях),
например в форматах `JSON` или `Plain Text`. Но со временем всё меняется, и мы
не знаем, какое требование может возникнуть в будущем. Например, нам может
понадобиться генерировать отчёт в совершенно новом формате или просто изменить
один из существующих форматов.

## Пример

В этом примере наши инварианты (или абстракции) — это `Formatter` и `Report`, а
`Text` и `Json` — наши структуры-стратегии. Эти стратегии должны реализовывать
типаж `Formatter`.

```rust
use std::collections::HashMap;

type Data = HashMap<String, u32>;

trait Formatter {
    fn format(&self, data: &Data, buf: &mut String);
}

struct Report;

impl Report {
    // Write should be used but we kept it as String to ignore error handling
    fn generate<T: Formatter>(g: T, s: &mut String) {
        // backend operations...
        let mut data = HashMap::new();
        data.insert("one".to_string(), 1);
        data.insert("two".to_string(), 2);
        // generate report
        g.format(&data, s);
    }
}

struct Text;
impl Formatter for Text {
    fn format(&self, data: &Data, buf: &mut String) {
        for (k, v) in data {
            let entry = format!("{k} {v}\n");
            buf.push_str(&entry);
        }
    }
}

struct Json;
impl Formatter for Json {
    fn format(&self, data: &Data, buf: &mut String) {
        buf.push('[');
        for (k, v) in data.into_iter() {
            let entry = format!(r#"{{"{}":"{}"}}"#, k, v);
            buf.push_str(&entry);
            buf.push(',');
        }
        if !data.is_empty() {
            buf.pop(); // remove extra , at the end
        }
        buf.push(']');
    }
}

fn main() {
    let mut s = String::from("");
    Report::generate(Text, &mut s);
    assert!(s.contains("one 1"));
    assert!(s.contains("two 2"));

    s.clear(); // reuse the same buffer
    Report::generate(Json, &mut s);
    assert!(s.contains(r#"{"one":"1"}"#));
    assert!(s.contains(r#"{"two":"2"}"#));
}
```

## Преимущества

Основное преимущество — разделение ответственности. Например, в этом случае
`Report` ничего не знает о конкретных реализациях `Json` и `Text`, а реализации
вывода не заботятся о том, как данные предварительно обрабатываются, хранятся и
извлекаются. Единственное, что им нужно знать, — это конкретный типаж, который
нужно реализовать, и его метод, определяющий конкретную реализацию алгоритма,
обрабатывающую результат, то есть `Formatter` и `format(...)`.

## Недостатки

Для каждой стратегии должен быть реализован как минимум один модуль, поэтому
число модулей растёт вместе с числом стратегий. Если стратегий много, то
пользователям приходится знать, чем стратегии отличаются друг от друга.

## Обсуждение

В предыдущем примере все стратегии реализованы в одном файле. Способы
предоставления разных стратегий включают:

- Всё в одном файле (как показано в этом примере, аналогично разделению на
  модули)
- Разделение на модули, например модуль `formatter::json`, модуль
  `formatter::text`
- Использование флагов возможностей компилятора, например возможность `json`,
  возможность `text`
- Разделение на крейты, например крейт `json`, крейт `text`

Крейт Serde — хороший пример паттерна `Strategy` в действии. Serde позволяет
[полностью настроить](https://serde.rs/custom-serialization.html) поведение
сериализации, вручную реализовав типажи `Serialize` и `Deserialize` для нашего
типа. Например, мы могли бы легко заменить `serde_json` на `serde_cbor`,
поскольку они предоставляют похожие методы. Благодаря этому вспомогательный
крейт `serde_transcode` становится гораздо более полезным и удобным.

Однако нам не обязательно использовать типажи, чтобы реализовать этот паттерн в
Rust.

Следующий учебный пример демонстрирует идею паттерна «стратегия» с
использованием `closures` в Rust:

```rust
struct Adder;
impl Adder {
    pub fn add<F>(x: u8, y: u8, f: F) -> u8
    where
        F: Fn(u8, u8) -> u8,
    {
        f(x, y)
    }
}

fn main() {
    let arith_adder = |x, y| x + y;
    let bool_adder = |x, y| {
        if x == 1 || y == 1 {
            1
        } else {
            0
        }
    };
    let custom_adder = |x, y| 2 * x + y;

    assert_eq!(9, Adder::add(4, 5, arith_adder));
    assert_eq!(0, Adder::add(0, 0, bool_adder));
    assert_eq!(5, Adder::add(1, 3, custom_adder));
}
```

На самом деле Rust уже использует эту идею для метода `map` у `Options`:

```rust
fn main() {
    let val = Some("Rust");

    let len_strategy = |s: &str| s.len();
    assert_eq!(4, val.map(len_strategy).unwrap());

    let first_byte_strategy = |s: &str| s.bytes().next().unwrap();
    assert_eq!(82, val.map(first_byte_strategy).unwrap());
}
```

## См. также

- [Паттерн «стратегия»](https://en.wikipedia.org/wiki/Strategy_pattern)
- [Внедрение зависимостей](https://en.wikipedia.org/wiki/Dependency_injection)
- [Проектирование на основе
  политик](https://en.wikipedia.org/wiki/Modern_C++_Design#Policy-based_design)
- [Реализация TCP-сервера для космических приложений на Rust с использованием
  паттерна
  «стратегия»](https://web.archive.org/web/20231003171500/https://robamu.github.io/posts/rust-strategy-pattern/)