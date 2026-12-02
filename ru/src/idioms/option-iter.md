# Итерация по `Option`

## Описание

`Option` можно рассматривать как контейнер, который содержит ноль или один
элемент. В частности, он реализует типаж `IntoIterator` и, таким образом, может
использоваться с обобщённым кодом, которому нужен такой тип.

## Примеры

Поскольку `Option` реализует `IntoIterator`, его можно использовать в качестве
аргумента для
[`.extend()`](https://doc.rust-lang.org/std/iter/trait.Extend.html#tymethod.extend):

```rust
let turing = Some("Turing");
let mut logicians = vec!["Curry", "Kleene", "Markov"];

logicians.extend(turing);

// equivalent to
if let Some(turing_inner) = turing {
    logicians.push(turing_inner);
}
```

Если вам нужно прикрепить `Option` в конец существующего итератора, вы можете
передать его в
[`.chain()`](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.chain):

```rust
let turing = Some("Turing");
let logicians = vec!["Curry", "Kleene", "Markov"];

for logician in logicians.iter().chain(turing.iter()) {
    println!("{logician} is a logician");
}
```

Заметьте, что если `Option` всегда равен `Some`, то более идиоматично
использовать
[`std::iter::once`](https://doc.rust-lang.org/std/iter/fn.once.html) для самого
элемента.

Кроме того, поскольку `Option` реализует `IntoIterator`, по нему можно
итерироваться с помощью цикла `for`. Это эквивалентно сопоставлению его с
помощью `if let Some(..)`, и в большинстве случаев следует предпочитать
последнее.

## См. также

- [`std::iter::once`](https://doc.rust-lang.org/std/iter/fn.once.html) — это
  итератор, который выдаёт ровно один элемент. Это более читаемая альтернатива
  `Some(foo).into_iter()`.

- [`Iterator::filter_map`](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.filter_map)
  — это версия
  [`Iterator::map`](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.map),
  специализированная для отображающих функций, которые возвращают `Option`.

- Крейт [`ref_slice`](https://crates.io/crates/ref_slice) предоставляет функции
  для преобразования `Option` в срез нулевой или единичной длины.

- [Документация по
  `Option<T>`](https://doc.rust-lang.org/std/option/enum.Option.html)