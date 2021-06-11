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

Hence, for any two types T1, T2 that the equality operator should be able to compare, there must be a comparison operator for objects of those types. In the following, we assume that both operands have the same type and that the respective comparison operators exists. 

# Step 1: Implementing the Functionality

The functionality of each element is implemented in the subdirectory `src/core/elements` in the nested namespace `element`. For the equality operator, we add the following content to `src/core/elements/boolean/equality.h`:

```cpp
// src/core/elements/boolean/equality.h
#include "../boolean.h"

namespace dlp { 
namespace core { 
namespace element {

template<typename T>
class EqualityBoolean : public Boolean {
private:
    const T m_operand_left;
    const T m_operand_right;

protected:
    virtual const bool& evaluate_impl(const State& state) override { /* (1) */ }

public:
    EqualityBoolean(const VocabularyInfo& vocabulary, T operand_left, T operand_right) 
        : Boolean(vocabulary, /* (2) */), m_operand_left(/* (3) */), m_operand_right(/* (4) */)

    virtual int compute_complexity() const override { /* (5) */ }

    virtual std::string compute_repr() const override { /* (6) */ }
};

}}}
```

EqualityBoolean returns a boolean in its evaluation function. Hence EqualityBoolean publicly derives from `Boolean`. EqualityBoolean stores its operands in the private section which must be assigned in the initializer list of the constructor in (3) and (4). Next, we are going to fill in the empty parts (1) - (6) in detail.



