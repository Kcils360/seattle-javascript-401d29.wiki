First of all, I just read that Hooks are backwards compatible.  So that's cool.

Hooks are JavaScript functions, but they impose two additional rules:

* Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions.
* Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions. (There is 
  just one other valid place to call Hooks — your own custom Hooks)

Hooks are a way to reuse stateful logic, not state itself. In fact, each call to a Hook has a completely isolated state — so you can even use the same custom Hook twice in one component.

You can write custom Hooks that cover a wide range of use cases like form handling, animation, declarative subscriptions, and timers.