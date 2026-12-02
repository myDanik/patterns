# Строитель

## Описание

Создавайте объект с помощью вызовов вспомогательного строителя.

## Пример

```rust
#[derive(Debug, PartialEq)]
pub struct Foo {
    // Lots of complicated fields.
    bar: String,
}

impl Foo {
    // This method will help users to discover the builder
    pub fn builder() -> FooBuilder {
        FooBuilder::default()
    }
}

#[derive(Default)]
pub struct FooBuilder {
    // Probably lots of optional fields.
    bar: String,
}

impl FooBuilder {
    pub fn new(/* ... */) -> FooBuilder {
        // Set the minimally required fields of Foo.
        FooBuilder {
            bar: String::from("X"),
        }
    }

    pub fn name(mut self, bar: String) -> FooBuilder {
        // Set the name on the builder itself, and return the builder by value.
        self.bar = bar;
        self
    }

    // If we can get away with not consuming the Builder here, that is an
    // advantage. It means we can use the FooBuilder as a template for constructing
    // many Foos.
    pub fn build(self) -> Foo {
        // Create a Foo from the FooBuilder, applying all settings in FooBuilder
        // to Foo.
        Foo { bar: self.bar }
    }
}

#[test]
fn builder_test() {
    let foo = Foo {
        bar: String::from("Y"),
    };
    let foo_from_builder: Foo = FooBuilder::new().name(String::from("Y")).build();
    assert_eq!(foo, foo_from_builder);
}
```

## Мотивация

Полезен, когда вам иначе потребовалось бы множество конструкторов или когда
создание объекта имеет побочные эффекты.

## Преимущества

Отделяет методы построения от остальных методов.

Предотвращает размножение конструкторов.

Может использоваться как для инициализации в одну строку, так и для более
сложного построения.

Когда вы добавляете новые поля в целевую структуру, вы можете обновить строителя
так, чтобы клиентский код остался обратно совместимым.

## Недостатки

Сложнее, чем создание объекта структуры напрямую или с помощью простой функции
конструктора.

## Обсуждение

Этот паттерн встречается в Rust чаще (и для более простых объектов), чем во
многих других языках, потому что в Rust отсутствуют перегрузка и значения по
умолчанию для параметров функций. Поскольку у вас может быть только один метод с
заданным именем, наличие нескольких конструкторов в Rust менее удобно, чем в
C++, Java или других языках.

Этот паттерн часто используется там, где объект-строитель полезен сам по себе, а
не является просто строителем. Например, см.
[`std::process::Command`](https://doc.rust-lang.org/std/process/struct.Command.html)
— это строитель для
[`Child`](https://doc.rust-lang.org/std/process/struct.Child.html) (процесса). В
таких случаях соглашение об именовании `T` и `TBuilder` не используется.

В примере строитель принимается и возвращается по значению. Часто удобнее (и
эффективнее) принимать и возвращать строитель по изменяемой ссылке. Проверка
заимствований делает это естественным. У такого подхода есть преимущество: можно
писать код вроде

```rust,ignore
let mut fb = FooBuilder::new();
fb.a();
fb.b();
let f = fb.build();
```

а также в стиле `FooBuilder::new().a().b().build()`.

## См. также

- [Описание в руководстве по
  стилю](https://web.archive.org/web/20210104103100/https://doc.rust-lang.org/1.12.0/style/ownership/builders.html)
- [derive_builder](https://crates.io/crates/derive_builder) — крейт для
  автоматической реализации этого паттерна, позволяющий избежать шаблонного
  кода.
- [Паттерн «Конструктор»](../../idioms/ctor.md) для случаев, когда создание
  объекта проще.
- [Паттерн «Строитель»
  (Википедия)](https://en.wikipedia.org/wiki/Builder_pattern)
- [Построение сложных
  значений](https://web.archive.org/web/20210104103000/https://rust-lang.github.io/api-guidelines/type-safety.html#c-builder)