# aoc
This is the repository for my Advent of Code attempts.

## Outline
The plan for these attempts is to do each day in a random language alongside a random constraint, and a random penalty. Each day before we start the challenge, I will determine the parameters of the attempt for that day. If the given restraint du jour has been broken, a random punishment will be applied &mdash; either for the following day &mdash; or for the rest of the current attempt. Below is defined each of the restraints and punishments that can be applied to each attempt.

### Restraints
Any `break` from these restraints will `result` in a `penalty` determined by either `Twitch Chat`/`YouTube Comments` or `myself`. If a restraint has been `successfully` completed, a `reward` may be determined by either `Twitch Chat`/`YouTube Comments` or `myself`. If the stack effect has been applied, it is relevant to and must be applied to the `restraint`, `reward`, and/or `punishment`.

| Name | Description
| ---- | ----------- |
| No Kada | I can not use the build system `Kada`. This includes using: any of the header files defined within the repository with the exception of the `lib` submodule; `Kada` as a `build`/`bootstrap` system; or `any` other `direct` usage of the library that may arise. |
| No Lib | I can not use any of the header files defined within the `lib` repository without exception; any `direct` usage of the library will result in a penalty. |
| No Standard Data Structures | I can not use `any` data structures (i.e. the C++ STL)[^1] defined within the language du jour. This does `not` include use of any `algorithms` or `custom` data structures that have been defined. |
| Only Syscalls | I can only use algorithms that have direct use of a syscall (i.e. `VirtualAlloc`, `ReadFile`, `CreateFile`, et cetera)[^2]. If no `relevant` syscall is defined, the restraint may be `skipped`. To have successfully completed this restraint, a `good faith` attempt to use a syscall must be `shown`. |
| No Type Hints | I am not allowed to use `any` type declaration where `applicable`[^3]. In languages such as `C`/`C++`, this restraint `must` be `rerolled` and `not` `removed`; as you can not declare a variable without its type. |
| 2-Day Lang | The language du jour already in use must be used again for the following day. This does `not` `eliminate` a `restraint` for the `second` day. |
| Functional Only | I am only allowed to use the `functional` programming paradigm. Structures and OOP concepts are limited to those only if the problem requires such a solution, or a `good faith` attempt has been made to create a strictly functional approach. | 
| OOP Only | Refer to the `functional` restraint. ^ |
| No Direct Syscalls | I am not allowed to have any direct use of any system calls, or use code that have a `direct` use of a system call. Indirect usage of at least `two` levels of indirection is permitted. Pre-compiled, statically linked, or dynamically linked/loaded libraries where a `good faith` attempt to determine if a syscall is used, are `not` allowed. |
| No Help | I am not allowed to use the help of any `search engine` (i.e. Google), `LLM` (i.e. ChatGPT), or `Twitch Chat`/`YouTube Comments`. Using `online` `documentation` (i.e. `rustdoc`, `godoc`) is allowed. |
| Drunk/Drinking | I am not allowed to `start` the challenge until I have had `at least` 500 ml. (≈ 1 pint) of `alcohol`. I am not able to `start` the challenge until an `ad idem` agreement has formed. |
| Hungover Tomorrow | I will have to go out `drinking` to the `point` of `being` hungover the `next` morning. As this is a restraint more so intended for the `following` day. A `de facto` restraint du jour `must` be established for the current day. | 
| Time Limit | An `ad idem` time limit must be established. Failure to `complete` the challenge `within` the given time limit, will result in an `overall` failure. The challenge may be completed `after` a result has been achieved. |
| Chat Decides | Twitch Chat will determine the restraint du jour. This is `only` applicable for the `current` day. |
| No Debug | I am not allowed to use any debug tools[^4]. |
| Distraction | Either `Twitch Chat`, or `myself`, will decide a given `distraction` that `must` be in effect for the `entirety` of the `current` day's attempt. |
| 2 Restraints | A `total` of `two` restraints `must` be applied for the `current` day's attempt[^5]. |
| 2 Penalties | If a failure to comply with a `restraint` has been achieved, the `following` day's penalties will be `doubled`. |
| Python | Oh no. |
| New Language | I am `not` allowed to use a language that I have used in the past or has been added to the language wheel. |
| One Pass | I am not allowed to make `any` improvements to the `current` state of the code once a `result` for the challenge has been `achieved`. |
| No Abstraction | I am not allowed to use any of the following: `interfaces`, `abstract classes`, `design patterns`, `strict` adherence to `any` one `paradigm`, `love`, `hope`, a willingness to `change`, `jokes`, `insults`, `hot takes`, or `any` waste of time for `Twitch Chat`/`YouTube Commenters` or `myself` that may arise in an attempt of the challenge. | 
| No Utilities | I am `not` allowed to `use` &mdash; or `reference` the `code` of &mdash; any `packages` or `libraries` which are `marked` or `intended` as `utilities`. |
| No Imports | I am `not` allowed `any` use of the `language-defined` `import` keyword or `directive`.
| Skip a Day | I am `not` allowed to `attempt` the challenge for the `current` day, and `must` attempt the `current` day's challenge `during` the `following` day's challenge and `restraint`[^6]. |

## Footnotes
[^1]: This still needs to be defined for any other language where the standard library is either `essential` to the programming language, `inescapable`, or `ambiguous` (i.e. not behind a namespace).

[^2]: A Linux syscall is just as valid as a Windows syscall. Например: `fopen` uses `open`.

[^3]: This is only possible with languages that support `type inference`. For languages that do not support `type inference`, a `reroll` must occur and the `restraint` can `not` be `removed`.

[^4]: Printing `is` allowed.

[^5]: If a `stack` effect has been applied, the stack effect does `not` `exponentially` `complicate` the `previous` day's `doubling`. In simpler terms, if &mdash; for the `current` day &mdash; a `stack` effect has been applied, the `total` number of restraints does `not` increase to `four`. The `most` amount of restraints du jour that can be applied is `two`.

[^6]: The skipped attempt's `restraint`, `reward`, and `punishment` are `not` stackable.
