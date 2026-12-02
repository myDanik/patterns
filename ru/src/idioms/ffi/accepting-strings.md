# Приём строк

## Описание

При приёме строк через FFI посредством указателей следует придерживаться двух
принципов:

1. Держите инородные строки «заимствованными», а не копируйте их напрямую.
2. Минимизируйте сложность и объём `unsafe`-кода, связанного с преобразованием
   строки в стиле C в нативные строки Rust.

## Мотивация

Строки, используемые в C, ведут себя иначе, чем строки в Rust, а именно:

- Строки C завершаются нулевым байтом, тогда как строки Rust хранят свою длину
- Строки C могут содержать любой произвольный ненулевой байт, тогда как строки
  Rust обязаны быть в UTF-8
- К строкам C обращаются и манипулируют ими с помощью небезопасных операций с
  указателями, тогда как взаимодействие со строками Rust происходит через
  безопасные методы

В стандартной библиотеке Rust есть C-эквиваленты типов `String` и `&str` из
Rust, называемые `CString` и `&CStr`, которые позволяют избежать большей части
сложности и `unsafe`-кода, связанных с преобразованием между строками C и
строками Rust.

Тип `&CStr` также позволяет работать с заимствованными данными, а значит,
передача строк между Rust и C является операцией с нулевой стоимостью.

## Пример кода

```rust,ignore
pub mod unsafe_module {

    // other module content

    /// Log a message at the specified level.
    ///
    /// # Safety
    ///
    /// It is the caller's guarantee to ensure `msg`:
    ///
    /// - is not a null pointer
    /// - points to valid, initialized data
    /// - points to memory ending in a null byte
    /// - won't be mutated for the duration of this function call
    #[no_mangle]
    pub unsafe extern "C" fn mylib_log(msg: *const libc::c_char, level: libc::c_int) {
        let level: crate::LogLevel = match level { /* ... */ };

        // SAFETY: The caller has already guaranteed this is okay (see the
        // `# Safety` section of the doc-comment).
        let msg_str: &str = match std::ffi::CStr::from_ptr(msg).to_str() {
            Ok(s) => s,
            Err(e) => {
                crate::log_error("FFI string conversion failed");
                return;
            }
        };

        crate::log(msg_str, level);
    }
}
```

## Преимущества

Пример написан так, чтобы гарантировать, что:

1. Блок `unsafe` настолько мал, насколько это возможно.
2. Указатель с «неотслеживаемым» временем жизни становится «отслеживаемой»
   разделяемой ссылкой

Рассмотрим альтернативу, где строка на самом деле копируется:

```rust,ignore
pub mod unsafe_module {

    // other module content

    pub extern "C" fn mylib_log(msg: *const libc::c_char, level: libc::c_int) {
        // DO NOT USE THIS CODE.
        // IT IS UGLY, VERBOSE, AND CONTAINS A SUBTLE BUG.

        let level: crate::LogLevel = match level { /* ... */ };

        let msg_len = unsafe { /* SAFETY: strlen is what it is, I guess? */
            libc::strlen(msg)
        };

        let mut msg_data = Vec::with_capacity(msg_len + 1);

        let msg_cstr: std::ffi::CString = unsafe {
            // SAFETY: copying from a foreign pointer expected to live
            // for the entire stack frame into owned memory
            std::ptr::copy_nonoverlapping(msg, msg_data.as_mut(), msg_len);

            msg_data.set_len(msg_len + 1);

            std::ffi::CString::from_vec_with_nul(msg_data).unwrap()
        }

        let msg_str: String = unsafe {
            match msg_cstr.into_string() {
                Ok(s) => s,
                Err(e) => {
                    crate::log_error("FFI string conversion failed");
                    return;
                }
            }
        };

        crate::log(&msg_str, level);
    }
}
```

Этот код уступает оригиналу в двух отношениях:

1. Здесь гораздо больше `unsafe`-кода и, что важнее, больше инвариантов, которые
   он должен соблюдать.
2. Из-за обширной арифметики в этой версии есть ошибка, вызывающая в Rust
   `undefined behaviour` (неопределённое поведение).

Ошибка здесь — простая ошибка в арифметике указателей: строка была скопирована,
все её `msg_len` байт. Однако завершающий `NUL` при этом не был скопирован.

Затем размер вектора был *установлен* равным длине *строки, дополненной нулями*,
— вместо того чтобы быть *изменённым* до неё, что могло бы добавить ноль в
конец. В результате последний байт в векторе — это неинициализированная память.
Когда в конце блока создаётся `CString`, чтение им вектора вызовет
`undefined behaviour`!

Как и многие подобные проблемы, эту было бы трудно отследить. Иногда она
приводила бы к панике, потому что строка не была в `UTF-8`, иногда добавляла бы
странный символ в конец строки, а иногда просто полностью роняла бы программу.

## Недостатки

Нет?