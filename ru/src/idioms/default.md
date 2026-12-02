# Типаж `Default`

## Описание

У многих типов в Rust есть [конструктор]. Однако это *специфично* для типа; Rust
не может абстрагироваться над «всем, что имеет метод `new()`». Чтобы это стало
возможным, был задуман типаж [`Default`], который можно использовать с
контейнерами и другими обобщёнными типами (например, см.
[`Option::unwrap_or_default()`]). Примечательно, что некоторые контейнеры уже
реализуют его там, где это применимо.

Не только одноэлементные контейнеры, такие как `Cow`, `Box` или `Arc`, реализуют
`Default` для содержащихся в них `Default`-типов: можно автоматически применить
`#[derive(Default)]` к структурам, все поля которых его реализуют, поэтому чем
больше типов реализуют `Default`, тем полезнее он становится.

С другой стороны, конструкторы могут принимать несколько аргументов, тогда как
метод `default()` — нет. Может даже существовать несколько конструкторов с
разными именами, но для каждого типа может быть только одна реализация
`Default`.

## Пример

```rust
use std::{path::PathBuf, time::Duration};

// note that we can simply auto-derive Default here.
#[derive(Default, Debug, PartialEq)]
struct MyConfiguration {
    // Option defaults to None
    output: Option<PathBuf>,
    // Vecs default to empty vector
    search_path: Vec<PathBuf>,
    // Duration defaults to zero time
    timeout: Duration,
    // bool defaults to false
    check: bool,
}

impl MyConfiguration {
    // add setters here
}

fn main() {
    // construct a new instance with default values
    let mut conf = MyConfiguration::default();
    // do something with conf here
    conf.check = true;
    println!("conf = {conf:#?}");

    // partial initialization with default values, creates the same instance
    let conf1 = MyConfiguration {
        check: true,
        ..Default::default()
    };
    assert_eq!(conf, conf1);
}
```

## См. также

- Идиома [конструктора] — это другой способ создания экземпляров, которые могут
  быть, а могут и не быть «по умолчанию»
- Документация [`Default`] (прокрутите вниз до списка реализующих типов)
- [`Option::unwrap_or_default()`]
- [`derive(new)`]

[constructor]: ctor.md
[`Default`]: https://doc.rust-lang.org/stable/std/default/trait.Default.html
[`Option::unwrap_or_default()`]: https://doc.rust-lang.org/stable/std/option/enum.Option.html#method.unwrap_or_default
[`derive(new)`]: https://crates.io/crates/derive-new/