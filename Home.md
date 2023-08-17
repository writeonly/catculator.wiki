Welcome to the catculus wiki!

* [Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)

## Briliant Language

### List
```
[,a ,b ,c ]
```
Desugared
```
(,a ,b ,c .)
```
`,` is `V` combinator

### Local scope

```
{
  ;val1 (a b)
  ;val2 (a b c)
  val1 val2
}
```
Desugared
```
(
  &(a b) \val1
  &(a b c) \val2
  val1 val2
)
`&` is `T` combinator
```