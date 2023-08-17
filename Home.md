Welcome to the catculus wiki!

* [Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)

## DESIGN

```
{
  ;val1 (a b)
  ;val2 (a b c)
  val1 val2
}
```
```
(
  &(a b) \val1
  &(a b c) \val2
  val1 val2
)
```