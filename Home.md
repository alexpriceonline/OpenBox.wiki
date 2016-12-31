### The breakthrough

So it all finally _clicked_ for me while sleeping, the night after doing around 3 days of solid FP videos, reading and tutorials.

**The principles of FP are simple, just write pure functions as much as possible.**

The tricky bits come when you start trying to use custom types. In this project these are the _containers_ like `Box` and `Either`. We start learning about *functors*, *semi-groups* and *monads*, but they mean nothing to a new functional programmer.

My breakthrough came after going through Jafar Husain's amazing [tutorial](http://reactivex.io/learnrx/) (_for a second time_). I realised the importance of reimplemented the `filter` and `map` (and other) methods on the `Array` type.

The custom types `Box`, `Either` etc. in this project are just like the type `Array`. `Array` contains a list of values, and a provides a bunch of methods to manipulate those values, it just so happens to be given to us by the JavaScript language. 

`Box` is a custom type, but does exactly the same. It allows us a common interface to manipulate whatever value(s) are inside. Once you understand that, you can see the power in using these custom types in your programming. If you know how you want to manipulate the value(s), you can _lift_ your values into the appropriate type, and use the methods on that type as you need.

***

The cool bit came after I realised this fact. I realised that the *functors*, *semi-groups* and *monads* bits are just specifications. They are suggested interfaces for your types.

_If_ you can create the `.of` and `.concat` method on your type, _then_ you have a *monad*. If you know your type is a monad, then you can _do_ a bunch of cool stuff without worrying about the maths. 