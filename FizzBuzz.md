# Fizz Buzz

We all know the game, particularly if you play a team sport! Go around the room counting, simple right? Well, not quite, you have to say _Fizz_ if the number is a multiple of three or _Buzz_ if the number is a multiple of five. _Fizz Buzz_ if both are true!

If you want to skip straight to the source code, the maven module is found [here](https://github.com/sacko87/sitra/tree/master/sitra-examples/fizzbuzz).

## A peek at what's inside.

Below is an example transformation rule that transforms a number into _Fizz Buzz_ if the number is both a multiple of three and five.

```java
public class FizzBuzz implements Rule<Integer, String> {
  @Override
  public boolean check(Integer source) {
    return (source % 3) == 0 && (source % 5) == 0;
  }

  @Override
  public String build(Integer source, Transformer tx) {
    return "FizzBuzz";
  }

  @Override
  public void setProperties(String target, Integer source, Transformer tx) {
    // no binding necessary
  }
}
```

Now, if we look at its definition we are transforming an `Integer` into a `String`. This will be the same for all of the rules in this program. Then we have three methods: `check(S)` returns a boolean to say whether this rule is to be applied to the input, `build(S, Transformer)` returns the target object, and `setProperties(T, S, Transformer)` which isn't used.

It is probably important to note that in this type of transformation there is nothing one can do in the binding phase as a `String` in Java is an immutable object!

To invoke it we need to setup a transformer with the rule, like so:

```java
// create a transformer instance
Transformer tx = new SimpleTransformer();
// add our rule
tx.getTransformationRules().add(FizzBuzz.class);

// loop through numbers 1 to 49
for(Integer i = 1; i < 50; i++) {
  // attempt to transform the number
  String result = tx.transform(i);
  // if we get a result, i.e. a rule that is applicable, then print the result.
  if(result != null) System.out.println(result);
  // otherwise print the number
  else System.out.println(i.toString());
}
```

I give you the Simple Transformer :).

The full example includes rules for _Fizz_ and _Buzz_, it also includes a rule to return the string representation of a number when none of these rules are true.