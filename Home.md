# The Simple Transformer

The Simple Transformer (SiTra) is a simple library for supporting a programming approach to model-to-model transformations.
This library aims at providing the primitives necessary to define your transformation engine and rules.
At the core of this library there are three interfaces:
  1. [`Rule<S, T>`](https://github.com/sacko87/sitra/blob/master/sitra-types/src/main/java/uk/sacko/m2m/sitra/Rule.java)
     represents the transformation logic
  2. [`Transformer`](https://github.com/sacko87/sitra/blob/master/sitra-types/src/main/java/uk/sacko/m2m/sitra/engine/Transformer.java)
     represents the transformation engine/scheduler
  3. [`Context`](https://github.com/sacko87/sitra/blob/master/sitra-types/src/main/java/uk/sacko/m2m/sitra/context/Context.java)
     is used to hold transformation specific information, like model factories.