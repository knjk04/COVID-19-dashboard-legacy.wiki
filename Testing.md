# Testing

## Versions

On [Travis](https://travis-ci.com/github/knjk04/COVID-19-dashboard), the tests are run on Ubuntu 16.04 LTS (Xenial) on both the OpenJDK and Oracle's JDK.

JUnit 5 is used.

## Accessing private fields

The approach to testing uses reflection to populate private fields where necessary. While controversial, the following alternatives have been considered:

- No tests (not good)
- Inner test classes (but separation is good)
- public variables (not good from an encapsulation perspective)
- getters (OK, but they're only needed for the tests)

For the tests, a mixture of both Java's in-built reflection library and Apache Commons is used.