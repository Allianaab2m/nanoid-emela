# nanoid-emela

A tiny, secure, URL-friendly unique string ID generator for [Emela](https://emela.dev), a port of [ai/nanoid](https://github.com/ai/nanoid).

- Uses the `Random` effect, so `SystemRandom` (`crypto.getRandomValues`, `arc4random_buf`, `getrandom`, WASI random) gives cryptographically secure IDs
- Uniform: bytes are masked and out-of-range values are rejected, as in nanoid, so no character is more likely than another
- Works on every target: `js`, `native` and `wasm`

## Install

```toml
[dependencies]
"github.com/Allianaab2m/nanoid-emela" = "v0.1.0"
```

The root module is `Nanoid`.

## Usage

```emela
import Nanoid
import Std.Console.{Console, SystemConsole}
import Std.Random.{SystemRandom}

fn main() {
  with SystemConsole, SystemRandom {
    console <- Console
    console.print_line(Nanoid.nanoid())    # "V1StGXR8_Z5jdHi6B-myT"
    console.print_line(Nanoid.sized(10))   # "IRFa-VaY2b"

    hex = Nanoid.custom_alphabet("0123456789abcdef", 16)
    console.print_line(Nanoid.generate(hex)) # "4f90d13a42f2e1b7"
  }
}
```

## API

| Declaration | Signature | Description |
|---|---|---|
| `URL_ALPHABET` | `String` | `A-Za-z0-9_-` in nanoid's order |
| `DEFAULT_SIZE` | `Int` | 21 |
| `MAX_ALPHABET_SIZE` | `Int` | 256 |
| `nanoid` | `() -> String uses { Random }` | 21 characters of `URL_ALPHABET` |
| `sized` | `(size: Int) -> String fails InvalidSize uses { Random }` | `size` characters of `URL_ALPHABET` |
| `custom_alphabet` | `(alphabet: String, size: Int) -> Generator fails InvalidAlphabet \| InvalidSize` | A generator over your own alphabet |
| `generate` | `(g: Generator) -> String uses { Random }` | A new ID from a generator |
| `with_size` | `(g: Generator, size: Int) -> Generator fails InvalidSize` | The same alphabet with another length |
| `alphabet` / `size` | `(g: Generator) -> String` / `Int` | What the generator was made with |
| `random_bytes` | `(count: Int) -> List[Int] uses { Random }` | Uniform bytes, 0 to 255 |

Errors:

- `InvalidSize(size:)`: a negative length
- `InvalidAlphabet(reason:)`: an empty alphabet, more than 256 characters, or a repeated character

A character of a custom alphabet is one Unicode code point (`"あいう"` has three; `"👍🏽"` has two, the thumb and the skin tone modifier).

## Testing your code

Swap the `Random` handler for a deterministic one; no mocks are needed. `test/support.emel` has `FixedInts` (replays ints from `State[List[Int]]`) and `Xorshift` (a seeded generator) as examples.

```sh
emela test                 # js
emela test --target native
emela test --target wasm
```

## License

MIT
