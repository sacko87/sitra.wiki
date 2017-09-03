This maybe too trivial for this engine and therefore looks complicated! 

```java
public class Fizz implements Rule<Integer, String> {
  public boolean check(Integer source) {
    return (source % 3) == 0;
  }

  public String build(Integer source, Transformer tx) {
    return "Fizz";
  }

  public void setProperties(String target, Integer source, Transformer tx) {}
}

public class Buzz implements Rule<Integer, String> {
  public boolean check(Integer source) {
    return (source % 5) == 0;
  }

  public String build(Integer source, Transformer tx) {
    return "Buzz";
  }

  public void setProperties(String target, Integer source, Transformer tx) {}
}

public class FizzBuzz implements Rule<Integer, String> {
  public boolean check(Integer source) {
    return (source % 3) == 0 && (source % 5) == 0;
  }

  public String build(Integer source, Transformer tx) {
    return "FizzBuzz";
  }

  public void setProperties(String target, Integer source, Transformer tx) {}
}

public class Neither implements Rule<Integer, String> {
  public boolean check(Integer source) {
    return !((source % 3) == 0 || (source % 5) == 0);
  }

  public String build(Integer source, Transformer tx) {
    return source.toString();
  }

  public void setProperties(String target, Integer source, Transformer tx) {}
}
```