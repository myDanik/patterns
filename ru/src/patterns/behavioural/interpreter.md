# Интерпретатор

## Описание

Если проблема возникает очень часто и требует долгих и повторяющихся шагов для
её решения, то экземпляры проблемы можно выразить на простом языке, и
объект-интерпретатор может решить их, интерпретируя предложения, написанные на
этом простом языке.

По сути, для любого рода задач мы определяем:

- [предметно-ориентированный
  язык](https://en.wikipedia.org/wiki/Domain-specific_language),
- грамматику этого языка,
- интерпретатор, который решает экземпляры задачи.

## Мотивация

Наша цель — перевести простые математические выражения в постфиксные выражения
(или [обратную польскую
запись](https://en.wikipedia.org/wiki/Reverse_Polish_notation)). Для простоты
наши выражения состоят из десяти цифр `0`, ..., `9` и двух операций `+`, `-`.
Например, выражение `2 + 4` переводится в `2 4 +`.

## Контекстно-свободная грамматика для нашей задачи

Наша задача — переводить инфиксные выражения в постфиксные. Давайте определим
контекстно-свободную грамматику для множества инфиксных выражений над `0`, ...,
`9`, `+` и `-`, где:

- Терминальные символы: `0`, `...`, `9`, `+`, `-`
- Нетерминальные символы: `exp`, `term`
- Начальный символ — `exp`
- И следующие правила вывода

```ignore
exp -> exp + term
exp -> exp - term
exp -> term
term -> 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9
```

**ПРИМЕЧАНИЕ:** Эту грамматику следует дополнительно преобразовать в зависимости
от того, что мы собираемся с ней делать. Например, нам может понадобиться
устранить левую рекурсию. Подробнее см. [Compilers: Principles,Techniques, and
Tools](https://en.wikipedia.org/wiki/Compilers:_Principles,_Techniques,_and_Tools)
(также известную как «книга дракона»).

## Решение

Мы просто реализуем парсер рекурсивного спуска. Ради простоты код паникует,
когда выражение синтаксически неверно (например, `2-34` или `2+5-` неверны
согласно определению грамматики).

```rust
pub struct Interpreter<'a> {
    it: std::str::Chars<'a>,
}

impl<'a> Interpreter<'a> {
    pub fn new(infix: &'a str) -> Self {
        Self { it: infix.chars() }
    }

    fn next_char(&mut self) -> Option<char> {
        self.it.next()
    }

    pub fn interpret(&mut self, out: &mut String) {
        self.term(out);

        while let Some(op) = self.next_char() {
            if op == '+' || op == '-' {
                self.term(out);
                out.push(op);
            } else {
                panic!("Unexpected symbol '{op}'");
            }
        }
    }

    fn term(&mut self, out: &mut String) {
        match self.next_char() {
            Some(ch) if ch.is_ascii_digit() => out.push(ch),
            Some(ch) => panic!("Unexpected symbol '{ch}'"),
            None => panic!("Unexpected end of string"),
        }
    }
}

pub fn main() {
    let mut intr = Interpreter::new("2+3");
    let mut postfix = String::new();
    intr.interpret(&mut postfix);
    assert_eq!(postfix, "23+");

    intr = Interpreter::new("1-2+3-4");
    postfix.clear();
    intr.interpret(&mut postfix);
    assert_eq!(postfix, "12-3+4-");
}
```

## Обсуждение

Может возникнуть ошибочное представление, будто паттерн проектирования
«интерпретатор» посвящён проектированию грамматик для формальных языков и
реализации парсеров для этих грамматик. На самом деле этот паттерн посвящён
выражению экземпляров проблемы более специфичным способом и реализации
функций/классов/структур, которые решают эти экземпляры проблемы. В языке Rust
есть `macro_rules!`, которые позволяют нам определять особый синтаксис и правила
того, как разворачивать этот синтаксис в исходный код.

В следующем примере мы создаём простой `macro_rules!`, который вычисляет
[евклидову длину](https://en.wikipedia.org/wiki/Euclidean_distance) `n`-мерных
векторов. Запись `norm!(x,1,2)` может быть проще для выражения и эффективнее,
чем упаковка `x,1,2` в `Vec` и вызов функции, вычисляющей длину.

```rust
macro_rules! norm {
    ($($element:expr),*) => {
        {
            let mut n = 0.0;
            $(
                n += ($element as f64)*($element as f64);
            )*
            n.sqrt()
        }
    };
}

fn main() {
    let x = -3f64;
    let y = 4f64;

    assert_eq!(3f64, norm!(x));
    assert_eq!(5f64, norm!(x, y));
    assert_eq!(0f64, norm!(0, 0, 0));
    assert_eq!(1f64, norm!(0.5, -0.5, 0.5, -0.5));
}
```

## См. также

- [Паттерн «интерпретатор»](https://en.wikipedia.org/wiki/Interpreter_pattern)
- [Контекстно-свободная
  грамматика](https://en.wikipedia.org/wiki/Context-free_grammar)
- [`macro_rules!`](https://doc.rust-lang.org/rust-by-example/macros.html)