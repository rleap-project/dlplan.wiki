# Introduction

Each state feature is a rooted directed acyclic graph where the leaves are primitive elements and the inner nodes are more complex elements. Besides many description logic elements, there are also some custom elements that have shown to be useful in practice. However, different use cases can require adding new elements to the core component. Next, we guide you through the process of adding a new element to the library. 

# Example 

In this example, we are going to add the binary equality operator. Interestingly, the equality operator should accept different types for their children. Currently, there are four basic types. Those are Concept, Role, Numerical, and Boolean. The difference between them is that their evaluation result has a different type:

```cpp
// src/core/elements/element.h: 
template<typename T>
class Element {
    const T& evaluate(const State& state)
};
```

Hence, for any two types that the equality operator should be able to compare, there must be a comparison operator for objects of those types. For simplicity, we assume that both operands have the same type and that the respective comparison operators exists. 

# Step 1: Implementing the Functionality

The functionality of each element is implemented in the subdirectory `src/core/elements` in the nested namespace `element`. For the equality operator, we add the following content to `src/core/elements/boolean/equality.h`:

```cpp
// src/core/elements/boolean/equality.h
#include "../boolean.h"

namespace dlp { 
namespace core { 
namespace element {

template<typename T>
class EqualBoolean : public Boolean {
private:
    const T m_operand_left;
    const T m_operand_right;

protected:
    virtual const bool& evaluate_impl(const State& state) override { /* (1) */ }

public:
    EqualBoolean(const VocabularyInfo& vocabulary, T operand_left, T operand_right) 
        : Boolean(vocabulary, /* (2) */), m_operand_left(/* (3) */), m_operand_right(/* (4) */)

    virtual int compute_complexity() const override { /* (5) */ }

    virtual std::string compute_repr() const override { /* (6) */ }
};

}}}
```

EqualBoolean publicly derives from `Boolean`. Hence, EqualBoolean returns a boolean in its evaluation function. EqualBoolean stores its operands in the private section which must be assigned in the initializer list of the constructor in (3) and (4). Next, we are going to fill in the empty parts (1) - (6) in detail.

## (1)

To avoid unnecessary memory allocation in each evaluation, every element has the attribute `m_result` with preallocated memory where the result must be written to. This is redundant in the case of Boolean, but Concepts and Roles profit from this. Making use of the overloaded type-specific equality operators the evaluation code becomes:

```cpp
virtual const bool& evaluate_impl(const State& state) override {
    m_result = (m_operand_left->evaluate(state) == m_operand_right->evaluate(state));
    return m_result;
}
```

## (2)

Every element has its stringlike representation that is unique among all elements that can be constructed. We use the naming convention `"<prefix>_<name>"` where the prefix `b` stands for Boolean, `n` for Numerical, `c` for Concept, and `r` for role. Therefore, we use the stringlike representation `"b_equal"` for EqualBoolean.

```cpp
EqualBoolean(const VocabularyInfo& vocabulary, T operand_left, T operand_right) 
        : Boolean(vocabulary, "b_equal"), m_operand_left(/* (3) */), m_operand_right(/* (4) */)
```

## (3) + (4)

To obtain a canonical representation with respect to commutativity, we should sort the operands lexicographically according to their stringlike representation.

```cpp
EqualBoolean(const VocabularyInfo& vocabulary, T operand_left, T operand_right) 
        : Boolean(vocabulary, "b_equal"), 
          m_operand_left(operand_left->compute_repr() < operand_right->compute_repr() ? operand_left : operand_right), 
          m_operand_right(operand_left->compute_repr() < operand_right->compute_repr() ? operand_right : operand_left)
```

## (5)

The complexity is defined as the number of nodes in the tree version of the rooted directed acyclic graph.

```cpp
virtual int compute_complexity() const override { 
    return m_operand_left->compute_complexity() + m_operand_right->compute_complexity() + 1;
}
```

## (6)

For the stringlike representation we use the convention `"<prefix>_<name>(child1->compute_repr(),...,child2->compute_repr())"`.

```cpp
virtual std::string compute_repr() const override {
    std::stringstream ss;
    ss << m_name << "(" << m_operand_left->compute_repr() << "," << m_operand_right->compute_repr() << ")";
    return ss.str();
}
```

# Step 2: Registering the Element to the Parser.

The parser has the job to distinguish good from bad inputs and to compose complex elements just from given textual descriptions. The parser first tokenizes the description such that it can construct an abstract syntax tree consisting of expressions. There is a one-to-one correspondence between expressions and elements in the namespace `element`. The parseable expressions are implemented in the subdirectory `src/core/parser/expressions/` in the nested namespace `parser`. We add the following content to `src/core/parser/expressions/boolean/equality.h`:

```cpp
// src/core/parser/expressions/boolean/equality.h
#include "../boolean.h"

namespace dlp { 
namespace core { 
namespace parser {

class EqualityBoolean : public Boolean {
protected:
    virtual element::Boolean_Ptr parse_numerical_impl(const VocabularyInfo& vocabulary, ElementCache &cache) const override { /* (1) */ }

public:
    EqualityBoolean(const std::string& name, std::vector<std::unique_ptr<Expression>> &&children)
        : Boolean(name, std::move(children)) { }
};

}}}
```

## (1)

In this function, we perform the actual parsing into the respective element.

# Step 3: Adding Factory Method for Construction.

