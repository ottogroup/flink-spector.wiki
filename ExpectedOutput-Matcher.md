`ExpectedOutput` lets you define a collection of expected records:
```java
ExpectedOutput<Tuple2<String, Integer>> expectedOutput = ExpectedOutput
			.create(Tuple2.of("test", 1))
			.expect(Tuple2.of("why", 2))
			.expect(Tuple2.of("not", 3));
```
By default the matcher is just expecting your output to contain these records. 
It does not care about order, duplicates or other records in the output.
You can change this by calling `.refine()`:
```java
expectedOutput.refine().only();
```
* `.only()` allows no other records in the output than those you have added to collection.
* `.noDuplicates()` checks if the frequency of the expected records is the same in the actual output. This implies it will only look for duplicates of the records you expected.

You can also enforce order:
```java
expectedOutput.refine().inOrder(strict).all();
```
* `.inOrder(strict).all()` only matches if all specified records are in a strict order with no other records between them. 
* `.inOrder(nonStrict).all()` matches if all specified records are in order, allowing for other records in between and duplicates.

Besides `.all()` you can also only enforce order for only a part of the collection:
```java
expectedOutput.refine().inOrder(nonStrict).from(3);
```
* `.from(3)` 
* `.to(11)` 
* `.from(3).to(11)` 
* `.indices(0,3,5,6)` 

