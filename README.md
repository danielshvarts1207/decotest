# Vitest Decorator Plugin

A testing framework for Node.js that leverages decorators and classes to create an object-oriented approach to testing. This library is built on top of [Vitest](https://vitest.dev/) and provides a clean, declarative way to define test cases, hooks, and metadata.

## Features

- **Object-Oriented Testing**: Use classes to group related tests.
- **Decorators**: Define tests, hooks, and test cases using TypeScript decorators.
- **Vitest Integration**: Fully compatible with Vitest, leveraging its powerful testing capabilities.
- **Test Metadata**: Easily manage test cases, hooks, and test configurations with metadata.

## Installation

```bash
npm install vitest-decorator-plugin
```

## Usage

### Define a Test Class

Create a test class and use the provided decorators to define tests, hooks, and test cases.

```typescript
import { Test, TestClass, BeforeAll, BeforeEach, TestCases, Skip } from "vitest-decorator-plugin";

@TestClass
export class MyTest {

    @BeforeAll
    setup() {
        console.log('Run before all tests');
    }

    @BeforeEach
    setupEach() {
        console.log('Run before each test');
    }

    @Test
    test1() {
        console.log('This is a test');
    }

    @Skip
    @Test
    test2() {
        console.log('This test is skipped');
    }

    @TestCases([[1, 2], [2, 3]])
    testWithCases(a: number, b: number) {
        console.log(`a: ${a}, b: ${b}`);
    }
}
```

### Run Tests

Use Vitest to run your tests:

```bash
npx vitest
```

## API

### Decorators

- @TestClass: Marks a class as a test suite.
- @Test: Marks a method as a test.
- @BeforeAll: Runs once before all tests in the class.
- @BeforeEach: Runs before each test in the class.
- @TestCases: Defines parameterized test cases for a method.
- @Skip: Skips a test or test case.

### Hooks

Hooks like @BeforeAll, @BeforeEach, etc., are automatically registered and executed in the correct order.

## License

This project is licensed under the Apache License 2.0.
