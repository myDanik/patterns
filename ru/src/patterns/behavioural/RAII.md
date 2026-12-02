# RAII с обёртками

## Описание

[RAII][wikipedia] расшифровывается как «Resource Acquisition is Initialisation»
(получение ресурса есть инициализация), и это ужасное название. Суть паттерна в
том, что инициализация ресурса выполняется в конструкторе объекта, а финализация
— в деструкторе. В Rust этот паттерн расширяется за счёт использования
RAII-объекта в качестве обёртки некоторого ресурса и опоры на систему типов,
чтобы гарантировать, что доступ всегда опосредуется объектом-обёрткой.

## Пример

Обёртки мьютекса — классический пример этого паттерна из стандартной библиотеки
(это упрощённая версия реальной реализации):

```rust,ignore
use std::ops::Deref;

struct Foo {}

struct Mutex<T> {
    // We keep a reference to our data: T here.
    //..
}

struct MutexGuard<'a, T: 'a> {
    data: &'a T,
    //..
}

// Locking the mutex is explicit.
impl<T> Mutex<T> {
    fn lock(&self) -> MutexGuard<T> {
        // Lock the underlying OS mutex.
        //..

        // MutexGuard keeps a reference to self
        MutexGuard {
            data: self,
            //..
        }
    }
}

// Destructor for unlocking the mutex.
impl<'a, T> Drop for MutexGuard<'a, T> {
    fn drop(&mut self) {
        // Unlock the underlying OS mutex.
        //..
    }
}

// Implementing Deref means we can treat MutexGuard like a pointer to T.
impl<'a, T> Deref for MutexGuard<'a, T> {
    type Target = T;

    fn deref(&self) -> &T {
        self.data
    }
}

fn baz(x: Mutex<Foo>) {
    let xx = x.lock();
    xx.foo(); // foo is a method on Foo.
              // The borrow checker ensures we can't store a reference to the underlying
              // Foo which will outlive the guard xx.

    // x is unlocked when we exit this function and xx's destructor is executed.
}
```

## Мотивация

Там, где ресурс должен быть финализирован после использования, RAII можно
применить для этой финализации. Если обращение к ресурсу после финализации
является ошибкой, то этот паттерн можно использовать для предотвращения таких
ошибок.

## Преимущества

Предотвращает ошибки, когда ресурс не финализирован и когда ресурс используется
после финализации.

## Обсуждение

RAII — полезный паттерн для обеспечения правильного освобождения или финализации
ресурсов. В Rust мы можем использовать проверку заимствований, чтобы статически
предотвращать ошибки, возникающие из-за использования ресурсов после
финализации.

Основная цель проверки заимствований — гарантировать, что ссылки на данные не
переживают сами данные. Паттерн RAII-обёртки работает потому, что объект-обёртка
содержит ссылку на нижележащий ресурс и предоставляет только такие ссылки. Rust
гарантирует, что обёртка не может пережить нижележащий ресурс, а ссылки на
ресурс, опосредованные обёрткой, не могут пережить обёртку. Чтобы понять, как
это работает, полезно рассмотреть сигнатуру `deref` без элизии времени жизни:

```rust,ignore
fn deref<'a>(&'a self) -> &'a T {
    //..
}
```

Возвращаемая ссылка на ресурс имеет то же время жизни, что и `self` (`'a`).
Поэтому проверка заимствований гарантирует, что время жизни ссылки на `T` короче
времени жизни `self`.

Обратите внимание, что реализация `Deref` не является основной частью этого
паттерна: она лишь делает использование объекта-обёртки более удобным.
Реализация метода `get` на обёртке работает точно так же хорошо.

## См. также

[Идиома финализации в деструкторах](../../idioms/dtor-finally.md)

RAII — распространённый паттерн в C++:
[cppreference.com](https://web.archive.org/web/20260918073742/https://en.cppreference.com/cpp/language/raii),
[wikipedia][wikipedia].

[wikipedia]: https://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization

[Статья в руководстве по
стилю](https://doc.rust-lang.org/1.0.0/style/ownership/raii.html) (сейчас это
лишь заглушка).