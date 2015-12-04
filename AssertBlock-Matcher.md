`AssertBlock` lets you build a matcher, querying tupled output on value basis:
```java
import static org.hamcrest.Matchers.*;
//...
OutputMatcher<Tuple2<String, Integer>> matcher =
				new AssertBlock<Tuple2<String, Integer>>("name", "age")
						.assertThat("name", isA(String.class))
						.assertThat("age", lessThan(5))
						.anyOfThem()
						.onEachRecord();
```
The first step of creating an `AssertBlock` is to name the values in the `Tuple`:
```java
new AssertBlock<Tuple5<String,String,String,Integer,Long>("id",
                                                          "name",
                                                          "type",
                                                          "count",
                                                          "timestamp");
```
Now each value in the tuple is accessible by a `String` key.
If you wan`t to reuse a mapping you can define it separately:
```java
TupleMask<Tuple3<String,String,Integer>> mask = 
		TupleMask.create("name","postcode","age");

AssertBlock.fromMask(mask);
``` 
After mapping the `Tuple` you can add assertions to the keys:
```java
new AssertBlock<Tuple2<String, Integer>>("name", "age")
		.assertThat("name", isA(String.class))
		.assertThat("age", lessThan(5))
```
* `.assertThat(key,matcher)` takes a `String` key and a hamcrest matcher.

You you can utilize the whole library of vanilla hamcrest matchers and it's [extensions](https://github.com/hamcrest/JavaHamcrest/wiki/Related-Projects).