# Возврат потреблённого аргумента при ошибке

## Описание

Если функция, способная завершиться ошибкой, потребляет (перемещает) аргумент,
верните этот аргумент обратно внутри ошибки.

## Пример

```rust
pub fn send(value: String) -> Result<(), SendError> {
    println!("using {value} in a meaningful way");
    // Simulate non-deterministic fallible action.
    use std::time::SystemTime;
    let period = SystemTime::now()
        .duration_since(SystemTime::UNIX_EPOCH)
        .unwrap();
    if period.subsec_nanos() % 2 == 1 {
        Ok(())
    } else {
        Err(SendError(value))
    }
}

pub struct SendError(String);

fn main() {
    let mut value = "imagine this is very long string".to_string();

    let success = 's: {
        // Try to send value two times.
        for _ in 0..2 {
            value = match send(value) {
                Ok(()) => break 's true,
                Err(SendError(value)) => value,
            }
        }
        false
    };

    println!("success: {success}");
}
```

## Мотивация

В случае ошибки вы можете захотеть попробовать альтернативный способ или
повторить действие, если функция недетерминирована. Но если аргумент всегда
потребляется, вам приходится клонировать его при каждом вызове, что не очень
эффективно.

Стандартная библиотека использует этот подход, например, в методе
`String::from_utf8`. Если передан вектор, не содержащий корректный UTF-8,
возвращается `FromUtf8Error`. Исходный вектор можно получить обратно с помощью
метода `FromUtf8Error::into_bytes`.

## Преимущества

Лучшая производительность за счёт перемещения аргументов везде, где это
возможно.

## Недостатки

Несколько более сложные типы ошибок.