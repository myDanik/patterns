# Простая инициализация в документации

## Описание

Если для инициализации структуры при написании документации требуется
значительных усилий, бывает быстрее обернуть пример во вспомогательную функцию,
которая принимает структуру в качестве аргумента.

## Мотивация

Иногда есть структура с множеством или сложных параметров и несколькими
методами. Каждый из этих методов должен иметь примеры.

Например:

````rust,ignore
struct Connection {
    name: String,
    stream: TcpStream,
}

impl Connection {
    /// Sends a request over the connection.
    ///
    /// # Example
    /// ```no_run
    /// # // Boilerplate are required to get an example working.
    /// # let stream = TcpStream::connect("127.0.0.1:34254");
    /// # let connection = Connection { name: "foo".to_owned(), stream };
    /// # let request = Request::new("RequestId", RequestType::Get, "payload");
    /// let response = connection.send_request(request);
    /// assert!(response.is_ok());
    /// ```
    fn send_request(&self, request: Request) -> Result<Status, SendErr> {
        // ...
    }

    /// Oh no, all that boilerplate needs to be repeated here!
    fn check_status(&self) -> Status {
        // ...
    }
}
````

## Пример

Вместо того чтобы писать весь этот шаблонный код для создания `Connection` и
`Request`, проще создать обёрточную вспомогательную функцию, которая принимает
их в качестве аргументов:

````rust,ignore
struct Connection {
    name: String,
    stream: TcpStream,
}

impl Connection {
    /// Sends a request over the connection.
    ///
    /// # Example
    /// ```
    /// # fn call_send(connection: Connection, request: Request) {
    /// let response = connection.send_request(request);
    /// assert!(response.is_ok());
    /// # }
    /// ```
    fn send_request(&self, request: Request) -> Result<Status, SendErr> {
        // ...
    }
}
````

**Примечание**: в приведённом выше примере строка `assert!(response.is_ok());`
на самом деле не будет выполняться при тестировании, поскольку она находится
внутри функции, которая никогда не вызывается.

## Преимущества

Это гораздо лаконичнее и позволяет избежать повторяющегося кода в примерах.

## Недостатки

Поскольку пример находится внутри функции, код не будет тестироваться. Тем не
менее он будет проверен на компилируемость при запуске `cargo test`. Поэтому
этот паттерн наиболее полезен, когда вам нужен `no_run`. В этом случае вам не
нужно добавлять `no_run`.

## Обсуждение

Если проверки-утверждения не требуются, этот паттерн хорошо работает.

Если они требуются, альтернативой может быть создание публичного метода для
создания вспомогательного экземпляра, который помечен `#[doc(hidden)]` (чтобы
пользователи его не видели). Затем этот метод можно вызывать внутри rustdoc,
поскольку он является частью публичного API крейта.