# Конструкторы

## Описание

В Rust нет конструкторов как языковой конструкции. Вместо этого принято
использовать [ассоциированную функцию][associated function] `new` для создания
объекта:

````rust
/// Time in seconds.
///
/// # Example
///
/// ```
/// let s = Second::new(42);
/// assert_eq!(42, s.value());
/// ```
pub struct Second {
    value: u64,
}

impl Second {
    // Constructs a new instance of [`Second`].
    // Note this is an associated function - no self.
    pub fn new(value: u64) -> Self {
        Self { value }
    }

    /// Returns the value in seconds.
    pub fn value(&self) -> u64 {
        self.value
    }
}
````

## Конструкторы по умолчанию

Rust поддерживает конструкторы по умолчанию с помощью типажа
[`Default`][std-default]:

````rust
/// Time in seconds.
///
/// # Example
///
/// ```
/// let s = Second::default();
/// assert_eq!(0, s.value());
/// ```
pub struct Second {
    value: u64,
}

impl Second {
    /// Returns the value in seconds.
    pub fn value(&self) -> u64 {
        self.value
    }
}

impl Default for Second {
    fn default() -> Self {
        Self { value: 0 }
    }
}
````

`Default` также можно вывести автоматически, если все типы всех полей реализуют
`Default`, как это происходит с `Second`:

````rust
/// Time in seconds.
///
/// # Example
///
/// ```
/// let s = Second::default();
/// assert_eq!(0, s.value());
/// ```
#[derive(Default)]
pub struct Second {
    value: u64,
}

impl Second {
    /// Returns the value in seconds.
    pub fn value(&self) -> u64 {
        self.value
    }
}
````

**Примечание:** Для типов обычной и ожидаемой практикой является реализация как
`Default`, так и пустого конструктора `new`. `new` — это соглашение о
конструкторах в Rust, и пользователи ожидают его существования, поэтому если
разумно, чтобы базовый конструктор не принимал аргументов, то он должен быть
таковым, даже если функционально он идентичен `default`.

**Подсказка:** Преимущество реализации или вывода `Default` состоит в том, что
ваш тип теперь можно использовать там, где требуется реализация `Default`,
прежде всего в любой из [`*or_default` функций в стандартной
библиотеке][std-or-default].

## См. также

- [Идиома default](default.md) для более подробного описания типажа `Default`.

- [Паттерн строитель](../patterns/creational/builder.md) для конструирования
  объектов, когда существует несколько конфигураций.

- [API Guidelines/C-COMMON-TRAITS][API Guidelines/C-COMMON-TRAITS] для
  реализации и `Default`, и `new`.

[associated function]: https://doc.rust-lang.org/stable/book/ch05-03-method-syntax.html#associated-functions
[std-default]: https://doc.rust-lang.org/stable/std/default/trait.Default.html
[std-or-default]: https://doc.rust-lang.org/stable/std/?search=or_default
[API Guidelines/C-COMMON-TRAITS]: https://rust-lang.github.io/api-guidelines/interoperability.html#types-eagerly-implement-common-traits-c-common-traits