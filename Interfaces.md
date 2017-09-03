# How it works

## Rule

The `Rule` interface is the definition of transforming a source into a target.
There are three phases in a rule invocation:
1. the guard (`boolean check(S)`), which determines if the rule applies to the input.
2. the instantiation phase (`T build(S, Transformer)`), which instantiates the resultant objects.
3. the binding phase (`void setProperties(T, S, Transformer)`), which sets all of the attributes within the newly instantiated objects.

```java
public interface Rule<S, T> {
  public boolean check(S source);
  public T build(S source, Transformer tx);
  public void setProperties(T target, S source, Transformer tx);
}
```

## Transformer

The `Transformer` class defines how the transformation is to be completed.

```java
public interface Transformer {
  public <S, T> T transform(S source);
  public <S, T> T transform(S source, Class<? extends Rule<S, T>> with);
  public Set<Class<? extends Rule<?, ?>>> getTransformationRules();
  public Context getContext();
}
```

## Context

```java
public interface Context {
  public Map<Entry<?, Class<? extends Rule<?, ?>>>, ? extends Object> getCache();
  public Map<Object, Object> getConfiguration();
}
```