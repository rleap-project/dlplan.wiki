When trying to interpret the features that the feature generator produces then we can observe that some features are easier to interpret than others. The reason is that some features are more complex to compute. For example it is very easy to understand what the concept `c_and` produces but it is much harder to understand what the concept `c_all` produces. Therefore it is important to always generate the elements first that are the easiest to interpret for us. For each element `Numerical`, `Boolean`, `Concept`, and `Role` we define the following orderings:

# Currently defined orderings:

In following, the element that comes first also comes first in the ordering.

## Numerical
- n_count
- n_concept_distance
- n_role_distance
- n_sum_concept_distance
- n_sum_role_distance

## Boolean
- b_empty

## Concept
- projection
- equal
- and
- diff
- or
- not
- subset
- some
- all

## Role
- identity
- inverse
- and
- diff
- restrict
- compose
- or
- not
- transitive closure
- transitive reflexive closure
