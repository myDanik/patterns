# Передача строк

## Описание

При передаче строк в функции FFI следует придерживаться четырёх принципов:

1. Делайте время жизни собственных (owned) строк как можно большим.
2. Минимизируйте `unsafe`-код во время преобразования.
3. Если код на C может изменять данные строки, используйте `Vec` вместо
   `CString`.
4. Если API внешней функции этого не требует, владение строкой не должно
   передаваться вызываемой функции.

## Мотивация

В Rust есть встроенная поддержка строк в стиле C с помощью типов `CString` и
`CStr`. Однако существуют разные подходы к строкам, которые отправляются из
функции Rust в вызов внешней функции.

Лучшая практика проста: используйте `CString` так, чтобы минимизировать
`unsafe`-код. Однако есть дополнительная оговорка: *объект должен жить
достаточно долго*, то есть время жизни следует максимизировать. Кроме того,
документация объясняет, что «круговой обмен» (round-tripping) `CString` после
изменения — это UB, поэтому в таком случае требуется дополнительная работа.

## Пример кода

```rust,ignore
pub mod unsafe_module {

    // other module content

    extern "C" {
        fn seterr(message: *const libc::c_char);
        fn geterr(buffer: *mut libc::c_char, size: libc::c_int) -> libc::c_int;
    }

    fn report_error_to_ffi<S: Into<String>>(err: S) -> Result<(), std::ffi::NulError> {
        let c_err = std::ffi::CString::new(err.into())?;

        unsafe {
            // SAFETY: calling an FFI whose documentation says the pointer is
            // const, so no modification should occur
            seterr(c_err.as_ptr());
        }

        Ok(())
        // The lifetime of c_err continues until here
    }

    fn get_error_from_ffi() -> Result<String, std::ffi::IntoStringError> {
        let mut buffer = vec![0u8; 1024];
        unsafe {
            // SAFETY: calling an FFI whose documentation implies
            // that the input need only live as long as the call
            let written: usize = geterr(buffer.as_mut_ptr(), 1023).into();

            buffer.truncate(written + 1);
        }

        std::ffi::CString::new(buffer).unwrap().into_string()
    }
}
```

## Преимущества

Пример написан так, чтобы гарантировать, что:

1. Блок `unsafe` настолько мал, насколько это возможно.
2. `CString` живёт достаточно долго.
3. Ошибки при приведении типов всегда передаются, когда это возможно.

Распространённая ошибка (настолько распространённая, что попала в документацию)
— не использовать переменную в первом блоке:

```rust,ignore
pub mod unsafe_module {

    // other module content

    fn report_error<S: Into<String>>(err: S) -> Result<(), std::ffi::NulError> {
        unsafe {
            // SAFETY: whoops, this contains a dangling pointer!
            seterr(std::ffi::CString::new(err.into())?.as_ptr());
        }
        Ok(())
    }
}
```

Этот код приведёт к висячему указателю, потому что время жизни `CString` не
продлевается созданием указателя, в отличие от случая, когда была бы создана
ссылка.

Ещё одна часто поднимаемая проблема — инициализация вектора на 1 КБ нулей
«медленна». Однако последние версии Rust на самом деле оптимизируют этот
конкретный макрос до вызова `zmalloc`, а значит, это так же быстро, как
способность операционной системы возвращать обнулённую память (что довольно
быстро).

## Недостатки

Нет?