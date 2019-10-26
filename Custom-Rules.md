# Extension Methods

Bouncer is easily extendible via C# Extension Methods.
By extending `IBouncer`, your methods are available to all Bouncer instances retrieved via Bouncer.Instance or via  Dependency Injection.

Example:
```cs
using System;
using System.Collections.Generic;

namespace BrutalHack.Bouncer
{
    public static class BouncerExtensions
    {
        /// <summary>
        /// Validates if a collection contains the given elements
        /// </summary>
        /// <param name="bouncer"></param>
        /// <param name="element"></param>
        /// <param name="collection"></param>
        /// <typeparam name="T">Generic Type of the given list</typeparam>
        /// <exception cref="ArgumentOutOfRangeException">thrown, when the list does not contain the given element.</exception>
        public static void Contains<T>(this IBouncer bouncer, T element, ICollection<T> collection)
        {
            if (!collection.Contains(element))
            {
                throw new ArgumentOutOfRangeException($"Collection {collection} must contain Element {element}.");
            }
        }
    }
}
```

Extension methods are used like normal methods on IBouncer:

```cs
var collection = new List<string>{"foo", "bar"};
_bouncer.Contains("not included", collection);
```

# Using IsTrue

For rules, which are only needed once, you may also use IsTrue with a boolean expression.

We do not recommend this approach, as it can easily create duplicate code.

```cs
var collection = new List<string>{"foo", "bar"};
_bouncer.IsTrue(collection.Contains("not included"));
```