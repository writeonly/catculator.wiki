**Planned features**:

# Apps
* [ ] WebApp - only for JS
* [ ] CliApp - for all targets

# Languages and Modules
* [ ] Functional
  * [ ] Lambda Calculus Calculator
  * [ ] (Self Hosted) Untyped Haskell or PrimaryScripter
  * [ ] Hygienic MacroSchemer
* [ ] Imperative
  * [ ] Holy C-like TransCompiler
  * [ ] TCL for PreProcessor and High Portable Assembler
  * [ ] Minimal Automaton

# Lambda Calculus Calculator

## Lambda Calculus Styles
* [ ] Haskell where style (UnTyped Haskell)
* [ ] Haskell let style
* [ ] [LambdaCraft](https://github.com/woodrush/lambdacraft) Style
* [ ] [Lazier](https://github.com/msullivan/LazyK) style
* [ ] Fruit style

## Encodings
Some of these are for Untyped Haskell
* [ ] https://en.wikipedia.org/wiki/Church_encoding, List encoding
  * [ ] Two pairs as a list node
  * [ ] One pair as a list node
  * [ ] Represent the list using right fold (System F)
  * [ ] Represent the list using Scott encoding

## Calculators
* [ ] Lambda Calculator [BadLam](https://github.com/jarekratajski/badlam)
* [ ] Combinator Calculators
  * [ ] [LazyK](https://tromp.github.io/cl/lazy-k.html)
  * [ ] [Crazy L](https://crypto.stanford.edu/~blynn/lambda/crazyl.html)
  * [ ] [Ultimate Lambda](https://crypto.stanford.edu/~blynn/compiler/lambda.html)
* [ ] Binary Calculators
  * [ ] Zot
  * [ ] [Binary Lambda Calculus](https://tromp.github.io/cl/Binary_lambda_calculus.html)
    * [ ] [John's Lambda Calculus and Combinatory Logic Playground](https://tromp.github.io/cl/cl.html) 
  * [ ] [Universal Lambda](http://www.golfscript.com/lam/)

## Improvements of calculators
* [ ] Interactive Calculator. First calculators are pure but not interactive. Use only simply lazy stream to Input and Output. We can change it with:
  * [ ] [Tagless Final](https://github.com/typelevel/cats-tagless/)
  * [ ] [MTL](https://github.com/typelevel/cats-mtl/)
  * [ ] [Free Monad](https://typelevel.org/cats/datatypes/freemonad.html) - it is better then Tagless ?
* [ ] Other Improvements
  * [ ] [Continuation Monad](https://typelevel.org/cats/datatypes/contt.html) - Every step of compiler as ContT
  * [ ] [Arrow](https://typelevel.org/cats/typeclasses/arrow.html)
  * [ ] [Kleisli vel ReaderT](https://typelevel.org/cats/datatypes/kleisli.html)
  * [ ] GADTs - it is better then ADT?

# Untyped Haskell
* [ ] The Scott encoding
  * [ ] https://en.wikipedia.org/wiki/Mogensen%E2%80%93Scott_encoding
  * [ ] https://crypto.stanford.edu/~blynn/compiler/scott.html
* [ ] The Parigot encoding
  * [ ] https://gist.github.com/kamil-adam/0a8fa211cd73b5d949c2178991951a01
  * [ ] https://homepage.divms.uiowa.edu/~astump/talks/colloq-10-24-2014.pdf
* [ ] https://en.wikipedia.org/wiki/System_F
* [ ] https://en.wikipedia.org/wiki/System_U
* [ ] https://en.wikipedia.org/wiki/Lambda-mu_calculus
