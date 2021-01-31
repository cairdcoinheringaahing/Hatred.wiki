Welcome to the Hatred wiki!

Hatred is a tacit programming language which aims to make you hate it as much as possible

---

## Arity chains

Hatred works by parsing each chain in doubles or triples of links. The first two or three links in the program are chopped off the start and processed according to the patterns below, depending on the number of arguments passed to the chain (0 -> niladic, 1 -> monadic, 2 -> dyadic).

### Niladic chains

If no arguments are provided to the chain, it is parsed as a niladic chain. If the first link in the chain is a nilad, it is removed, set to `x` and the rest of the chain is parsed as a monadic chain. If the first two links in the chain are nilads, both are removed, the first is set to `l` and the second to `r` and the chain is processed as a dyadic chain.

### Monadic chains

Each triple of links are processed according to the patterns below. `x` is the value passed through each triple, which starts as the argument provided to the chain. Once all links are processed, `x` is outputted.

Numbers are nilads, capitals are monads, lowercase are dyads. `+` is the literal `+` dyad The first column is the pattern in a Hatred program, the second is its Jelly equivalent and the third column is the resulting evaluation

    1 2 3 -> + 1+2+3¤ -> x = x + 1 + 2 + 3
    1 2 A -> A + 1+2¤ -> x = A(x) + 1 + 2
    1 2 a -> 2 a + 1  -> x = a(2, x) + 1
    1 A 2 -> + 1+2¤A¤ -> x = x + A(1 + 2)
    1 A B -> A B + 1  -> x = B(A(x)) + 1
    1 A a -> a 1A¤    -> x = a(x, A(1))
    1 a 2 -> a 1 + 2  -> x = a(x, 1) + 2
    1 a A -> 1 a A    -> x = A(a(1, x))
    1 a b -> a 1b$    -> x = a(x, b(1, x))

    A 1 2 -> + 1+2¤ A -> x = A(x + 1 + 2)
    A 1 B -> A + 1 B  -> x = B(A(x) + 1)
    A 1 a -> 1 A a    -> x = a(A(1), x)
    A B 1 -> B + 1 A  -> x = A(B(x) + 1)
    A B C -> A B C    -> x = C(B(A(x))
    A B a -> A a B    -> x = a(A(x), B(x))
    A a 1 -> a 1 A    -> x = A(a(x, 1))
    A a B -> a B A    -> x = A(a(x, B(x)))
    A a b -> A a bA$  -> x = a(A(x), b(x, A(x))

    a 1 2 -> a 2 + 1  -> x = a(x, 2) + 1
    a 1 A -> A a 1    -> x = a(A(x), 1)
    a 1 b -> a 1$ b 1 -> x = b(a(x, 1), 1)
    a A 1 -> A a +1$  -> x = a(A(x), x + 1)
    a A B -> A B a@   -> x = a(B(A(x)), x)
    a A b -> a Ab$    -> x = a(x, b(A(x), x))
    a b 1 -> b1$ a    -> x = a(b(x, 1), x)
    a b A -> A a b`   -> x = a(A(x), b(x, x))
    a b c -> a b c`$  -> x = a(x, b(x, c(x, x)))

    1 2 -> + 1+2¤ -> x = x + 1 + 2
    1 A -> + 1A¤  -> x = x + A(1)
    1 a -> a 1    -> x = a(x, 1)
    A 1 -> + 1 A  -> x = A(x + 1)
    A B -> A B    -> x = B(A(x))
    A a -> a A    -> x = a(x, A(x))
    a 1 -> a 1    -> x = a(x, 1)
    a A -> A a    -> x = a(A(x), x)
    a b -> a b`   -> x = a(x, b(x, x))

    1 -> +1 -> x = x + 1
    A -> A  -> x = A(x)
    a -> a` -> x = a(x, x)

### Dyadic chains

Each double or triple of links are processed according to the patterns below. `l` is the left value passed through each triple, which starts as the left argument provided to the chain. `r` is the right value passed through each triple, which starts as the right argument provided to the chain. Once all links are processed, `l` is outputted.

Numbers are nilads, capitals are monads, lowercase are dyads.

    1 2 -> l = 1; r = 2
    1 A -> l = 1; r = A(r)
    1 a -> l = 1; r = a(l, r)
    A 1 -> l = A(l); r = 1
    a 1 -> l = a(l, r); r = 1

    A B C -> l = A(B(C(r))); r = l
    A B a -> l = a(A(l), r); r = B(r)
    A a B -> l = A(l); r = a(A(r), B(r))
    A a b -> l = A(b(a(l, r), r)); r = b(l, r)

    a A B -> l = a(l, r); r = B(A(r))
    a A b -> l = a(l, A(r)); r = b(l, r)
    a b A -> l = b(a(l, r), A(r)); r = l
    a b c -> l = a(b(l, r), c(l, r)); r = c(b(l, r), a(l, r))

    A B -> l = A(l); r = B(r)
    A a -> l = A(l); r = a(l, r)
    a A -> l = a(l, r); r = A(r)
    a b -> l = a(l, r); r = b(l, r)

    1 -> l = 1; r = r
    A -> l = A(l); r = r
    a -> l = a(l, r); r = r

---

## Commands

### Monads

### Dyads

| Command | Number | String |
|:-------:|:-----:|:------:|:------:|
|   `+`   | Concatenate | Cast to integers and add |
|   `_`   | Remove digits | Cast to integers and subtract |

---

## Quicks

| Quick | Description | Syntax |
|:-----:|:-----------:|:------:|
| `@` | Swap the arguments of a dyad | `<dyad>@` |
| `(` | Use the left as both arguments | `<dyad>(` |
| `)` | Use the right as both arguments | `<dyad>)` |
| `{` | Convert a monad to a dyad, using the left argument | `<monad>{` |
| `}` | Convert a monad to a dyad, using the right argument | `<monad>}` |
| `/` | Reduce by a dyad | `<dyad>/` |
| `\` | Scan by a dyad | `<dyad>\` |
| `2/3/4/5/6/7/8/9` | Last 2/3/4/5/6/7/8/9 links as a monad |
| `²/³/⁴/⁵/⁶/⁷/⁸/⁹` | Last 2/3/4/5/6/7/8/9 links as a dyad |
| `ß` | Recurse this chain if truthy
| `€` | Map link over the left argument | `<link>€` |
| `Ɱ` | Map link over the right argument | `<link>Ɱ` |
| `Ƈ` | Filter keep left argument by link | `<link>Ƈ` |
| `ÐƇ` | Filter discard left argument by link | `<link>ÐƇ` |
| `Ðf` | Filter keep right argument by link | `<link>Ðf` |
| `Ðḟ` | Filter discard right argument by link | `<link>Ðḟ` |
| `Ƭ` | Run link until a fixed point, returning all steps | `<link>Ƭ`
| `?` | Ternary if | `<if-clause><else-clause><condition>?`
| `¿` | While loop, returning steps | `<body><condition>¿` |
| `¡` | Repeat `n` times, returning steps | `<loop><n>¡` |

## Syntax

| Symbol | Description |
|:------:|:-----------:|
| `"` | Breaks the current parse chunk and swaps the left and right values