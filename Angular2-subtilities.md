#Angular2 subtitlities

A few tips to prevent headaches when confronted to common Angular2 errors...

##Dependency injection

`Error: No provider for <Component2>! (<Component1> -> <Component2>)`

First check if you have well called your `<Component2>` in `<Component1>` using `providers: [<Component2>]` and `import`. If the error remains, then `<Component2>` is called by two different parent components. You have then to list `<Component2>` as a provider for a common parent component of the caller components or, if `<Component2>` is global to the whole application, put it in the `bootstrap` function.

#N#g-For

Warning, the correct syntax for `ng-for` in a template is `*ng-for="#user of users"`. In angular1 they used `in`...