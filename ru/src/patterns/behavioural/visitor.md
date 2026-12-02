# Посетитель

## Описание

Посетитель инкапсулирует алгоритм, который работает с разнородной коллекцией
объектов. Он позволяет написать несколько разных алгоритмов для одних и тех же
данных без необходимости изменять данные (или их основное поведение).

Кроме того, паттерн «посетитель» позволяет отделить обход коллекции объектов от
операций, выполняемых над каждым объектом.

## Пример

```rust,ignore
// The data we will visit
mod ast {
    pub enum Stmt {
        Expr(Expr),
        Let(Name, Expr),
    }

    pub struct Name {
        value: String,
    }

    pub enum Expr {
        IntLit(i64),
        Add(Box<Expr>, Box<Expr>),
        Sub(Box<Expr>, Box<Expr>),
    }
}

// The abstract visitor
mod visit {
    use crate::ast::*;

    pub trait Visitor<T> {
        fn visit_name(&mut self, n: &Name) -> T;
        fn visit_stmt(&mut self, s: &Stmt) -> T;
        fn visit_expr(&mut self, e: &Expr) -> T;
    }
}

use ast::*;
use visit::*;

// An example concrete implementation - walks the AST interpreting it as code.
struct Interpreter;
impl Visitor<i64> for Interpreter {
    fn visit_name(&mut self, _n: &Name) -> i64 {
        panic!()
    }
    fn visit_stmt(&mut self, s: &Stmt) -> i64 {
        match *s {
            Stmt::Expr(ref e) => self.visit_expr(e),
            Stmt::Let(..) => unimplemented!(),
        }
    }

    fn visit_expr(&mut self, e: &Expr) -> i64 {
        match *e {
            Expr::IntLit(n) => n,
            Expr::Add(ref lhs, ref rhs) => self.visit_expr(lhs) + self.visit_expr(rhs),
            Expr::Sub(ref lhs, ref rhs) => self.visit_expr(lhs) - self.visit_expr(rhs),
        }
    }
}
```

Можно реализовать и другие посетители, например проверку типов, без
необходимости изменять данные AST.

## Мотивация

Паттерн «посетитель» полезен везде, где вы хотите применить алгоритм к
разнородным данным. Если данные однородны, можно использовать паттерн, подобный
итератору. Использование объекта-посетителя (а не функционального подхода)
позволяет посетителю хранить состояние и тем самым передавать информацию между
узлами.

## Обсуждение

Обычно методы `visit_*` возвращают void (в отличие от примера). В этом случае
можно вынести код обхода и совместно использовать его между алгоритмами (а также
предоставить пустые методы по умолчанию). В Rust распространённый способ сделать
это — предоставить функции `walk_*` для каждого элемента данных. Например,

```rust,ignore
pub fn walk_expr(visitor: &mut Visitor, e: &Expr) {
    match *e {
        Expr::IntLit(_) => {}
        Expr::Add(ref lhs, ref rhs) => {
            visitor.visit_expr(lhs);
            visitor.visit_expr(rhs);
        }
        Expr::Sub(ref lhs, ref rhs) => {
            visitor.visit_expr(lhs);
            visitor.visit_expr(rhs);
        }
    }
}
```

В других языках (например, в Java) данные обычно имеют метод `accept`, который
выполняет ту же роль.

## См. также

Паттерн «посетитель» — распространённый паттерн в большинстве
объектно-ориентированных языков.

[Статья в Википедии](https://en.wikipedia.org/wiki/Visitor_pattern)

Паттерн [«свёртка»](../creational/fold.md) похож на посетителя, но создаёт новую
версию посещаемой структуры данных.