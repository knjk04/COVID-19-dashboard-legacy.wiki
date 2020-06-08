The approach to testing uses reflection to populate private fields where necessary. While controversial, the following alternatives have been considered:

- No tests (not good)
- Inner test classes (but separation is good)
- public variables (not good from an encapsulation perspective)
- getters (OK, but they're only needed for the tests)

For the tests, a mixture of both Java's in-built reflection library and Apache Commons is used.