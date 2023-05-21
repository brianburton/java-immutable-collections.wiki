Internally JImmutable Collections uses linked lists, integer tries and balanced binary trees for the collection implementations but it strives to hide that fact from its users.  There is no reason to directly create objects of the implementation classes.  Your code will be cleaner and more future proof if you always create new collections using the factory methods in the JImmutables class.

Static methods in JImmutables can be used to create new instances of each collection interface.  For example:

~~~~~
import org.javimmutable.collections.util.JImmutables;

...

// create a new empty list
JImmutableList<String> es = JImmutables.list();

// create a new list containing all the same values as a java List
JImmutableList<String> copied = JImmutables.list(Arrays.asList("a", "b", "c"));
~~~~~

The second example shows how to create a new list with starting values copied from another source.  Variations of the list() method are defined to copy values from a Java array, a Cursor, a Java iterator, or an Iterable (any java or JImmutable collection).  When copying values from another source the list() method preserves their original order.

Equivalent constructor methods exist for creating JImmutableStacks (stack()), JImmutableRandomAccessLists (ralist()), unsorted JImmutableMaps (map()), and sorted JImmutableMaps (sortedMap()). (see [Collections Overview](https://github.com/brianburton/java-immutable-collections/wiki/Old-Collections-Overview))

Important note about stack() - when copying from another source the objects in the source will be added to the stack in the same order they appear in the source.  Because of the nature of stacks that means that when you remove values from the stack or iterate over them you will encounter them in the opposite order.

The versions of map() and sortedMap() methods that accept a JImmutableMap to copy from will detect when you are copying from a compatible map and in that case will just return the source map itself.  This might happen when you want to produce a sorted map from a map passed to you and don't know the type of the map you are copying.

The sortedMap() method can create maps that sort keys based on their natural order (for keys that implement Comparable) but it can also create maps that sort keys based on a Comparator provided by the caller.  When providing your own Comparator class be extremely careful to ensure that your Comparator is immutable and repeatable.  The map will share your Comparator across all child instances of the map.  If your Comparator is mutable and is somehow modified that could easily break the map and cause undefined behavior.  Similarly if your Comparator can be affected by any outside entity that would change its comparisons of keys over time that also could break any maps that use it.  If you haven't already done so be sure to read the section on Comparator in the JDK's javadoc and also the advice on how to write a well behaved Comparator in Effective Java.