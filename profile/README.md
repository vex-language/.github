<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vex-language/.github/main/assets/vex-lockup-dark.svg">
  <img src="https://raw.githubusercontent.com/vex-language/.github/main/assets/vex-lockup-light.svg" alt="Vex" height="48">
</picture>

### Readable code. Native speed.

Vex is a compiled, statically typed, general-purpose programming language. It compiles ahead of time to a small, standalone native executable, with no virtual machine and no runtime to install.

- **Small and fast.** A hello world builds to about 50 KB and starts in under 2 ms, close to C. The binary is the whole program.
- **Compiled ahead of time.** The compiler turns Vex into readable, portable C and builds it with the system C compiler. A garbage collector is built into every program, so there is nothing to free by hand.
- **Safe and expressive.** Static types with inference, optionals instead of null, exhaustive pattern matching and errors you can see at every call.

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

Vex is at version 0.3, a beta pre-release. The compiler, the standard library and the tools run on macOS, Linux and Windows, and build programs for those systems and for iOS and Android. Expect breaking changes before 1.0; it isn't ready for production use. Install it from [vexlang.org](https://vexlang.org).

Vex is free and open source, under the MIT license or the Apache License 2.0, at your option. A runtime library exception covers the parts of Vex that the compiler builds into your programs, so you can ship them without including Vex's copyright and license notices.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vex-language/.github/main/assets/vex-ui-lockup-dark.svg">
  <img src="https://raw.githubusercontent.com/vex-language/.github/main/assets/vex-ui-lockup-light.svg" alt="Vex UI" height="67">
</picture>

### Native interfaces, written in Vex.

Vex UI is the framework for building iOS and Android apps in Vex, from one codebase.

- **Real platform widgets.** UIKit on iOS and Android views on Android, so apps look and behave like the platform they run on.
- **Views as code.** An interface is a tree of views written in plain Vex. When state changes, the tree is rebuilt, compared with the previous one, and only the widgets that changed are updated.
- **Built on the language.** The compiler has no UI keywords. The framework is ordinary Vex code, using interfaces, generics and builder blocks.

Vex UI is in early development, working toward its first preview. Apps run on iOS simulators and devices, Android support is in progress, and the set of views, layout and state is growing. Guides are at [ui.vexlang.org](https://ui.vexlang.org) and the plan is in [BACKLOG.md](https://github.com/vex-language/vex-ui/blob/main/BACKLOG.md).
