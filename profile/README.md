<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vex-language/.github/main/assets/vex-lockup-dark.svg">
    <img src="https://raw.githubusercontent.com/vex-language/.github/main/assets/vex-lockup-light.svg" alt="Vex" width="240">
  </picture>
</p>

## Readable code. Native speed.

Vex is a compiled, statically typed, general-purpose programming language. It compiles ahead of time to a small, standalone native executable, with no virtual machine and no runtime to install.

Vex is:

- **Small and fast.** A hello world builds to about 50 KB and starts in under 2 ms, close to C. The binary is the whole program.
- **Compiled ahead of time.** The compiler turns Vex into readable, portable C and builds it with the system C compiler. A garbage collector is built into every program, so there is nothing to free by hand.
- **Safe and expressive.** Static types with inference, optionals instead of null, exhaustive pattern matching and errors you can see at every call. Familiar to anyone who knows Dart, Swift, Kotlin or Go.

```swift
struct User {
    name: string
    age: int = 18
}

fn main() {
    let users = [User(name: "Ann", age: 31), User(name: "Sam")]
    for user in users {
        println("{user.name} is {user.age}")
    }
}
```

## Status

Vex is at version 0.1 and in early development. The core language, the compiler and a first standard library work on macOS and Linux, on arm64 and x86-64. Expect breaking changes between versions; it isn't ready for production use.

## The Vex project

| Project | What it is | State |
|---|---|---|
| Vex | The language, the `vex` compiler and command line tool, and the standard library | In development |
| Vex UI | A UI framework for native iOS and Android apps, written in Vex, as Flutter is to Dart | Planned |

## License

Vex is free and open source, under the MIT license or the Apache License 2.0, at your option. A runtime library exception covers the parts of Vex that the compiler builds into your programs, so you can ship them without including Vex's copyright and license notices.
