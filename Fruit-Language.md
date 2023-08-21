

# Basic Syntax

Basic Syntax uses only two special chars `\` and `` ` ``

## Abstraction Lambda

```
\param body
```

## Application Lambda

```
`fun arg
```

# Sugar Syntax
Sugar Syntax uses `(){}[]"'+=`.
`;`, `,`, `.` and `:` are not syntax but functions.

## Multi Application
```
(f x y z)
```
Desugared
```
```f x y z 
```

## Local scope

```
{
  ;(a b) \val1
  ;(a b c) \val2
  val1 val2
}
```
Desugared
```
(
  ;(a b) \val1
  ;(a b c) \val2
  val1 val2
)
```
`;` is `T` combinator

### NilList (or Stack)
List with nil in end. But maybe better name is `Stack`
```
[,a ,b ,c ]
```
Desugared
```
(,a ,b ,c .)
```
`,` is `V` combinator via `pair`/`cons`.
`.` is `nil`.

## Strings

```
"Hello"
```

Nil list of chars.

## Char
```
'a
```

It is only literal. In code it is the same like Natural.

## Numbers
* Natural -> generated, for numbers we need defined `.` (`nil`) and `:` (`succ`), so:
  * 0 is `.`
  * 1 is `: .` 
  * 2 is `: (: .)` 
* Integer -> pair sign natural, sign is bool, plus is `false`, minus is `true`, so:
  * +0 is `, false .`
  * -0 is `, true .`
  * +1 is `, false (: .)`
  * -1 is `, true (: .)`

# Extra Syntax
Extra Syntax uses two chars `#` and `@`.

## Comment
```
# this is comment
```

## Combinators - assembler of lambda

Compiled to Combinators
```
@K
```

# IO
Input is String
Output is String

# Libraries

```
;(a b) \val1
;(a b c) \val2
_
```

