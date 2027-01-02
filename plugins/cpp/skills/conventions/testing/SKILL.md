---
name: testing
description: "Use when writing, reviewing, laying out or running C++ tests: Catch2 cases, CTest registration, test targets, tiers or regression tests."
metadata:
  covers-files: ["**/tests/**/*.cpp", "**/tests/**/*.cc", "**/tests/**/*.cxx", "**/tests/**/*.h", "**/tests/**/*.hh", "**/tests/**/*.hpp", "**/tests/**/*.hxx", "**/tests/**/*.ixx", "**/tests/**/*.cppm", "**/tests/**/*.inc", "**/tests/**/*.ipp", "**/tests/**/*.tpp", "**/tests/**/*.inl", "**/test/**/*.cpp", "**/test/**/*.cc", "**/test/**/*.cxx", "**/test/**/*.h", "**/test/**/*.hh", "**/test/**/*.hpp", "**/test/**/*.hxx", "**/test/**/*.ixx", "**/test/**/*.cppm", "**/test/**/*.inc", "**/test/**/*.ipp", "**/test/**/*.tpp", "**/test/**/*.inl", "**/tests/**/CMakeLists.txt", "**/test/**/CMakeLists.txt", "**/*_test.cpp", "**/*_test.cc", "**/*_test.cxx", "**/*_tests.cpp", "**/*_tests.cc", "**/*_tests.cxx", "**/*Test.cpp", "**/*Test.cc", "**/*Test.cxx", "**/*Tests.cpp", "**/*Tests.cc", "**/*Tests.cxx"]
  covers-text: {"**/*.cpp": ["TEST_CASE", "catch2"], "**/*.cc": ["TEST_CASE", "catch2"], "**/*.cxx": ["TEST_CASE", "catch2"], "**/CMakeLists.txt": ["add_test", "catch_discover_tests", "enable_testing"]}
  covers-commands: ["ctest"]
  loads-on: {write: tests/export.cpp}
  not-on: {write: tests/test_export.py}
---

# C++ testing

Owns test frameworks, targets, tiers, what makes a useful case and how tests run. [Project layout](../project-layout/SKILL.md) owns where `tests/` sits, and [toolchain](../toolchain/SKILL.md) owns the presets that run them.

## Framework and targets

- Use Catch2 v3 with CTest for a new suite, unless the repository has standardized on another framework.
- Put behaviour in a library target and link that same target into the app and its tests, so the test executable compiles no second copy of production sources.
- Register cases with `catch_discover_tests`.
- Mirror the production structure under `tests/`, name sources `*_test.cpp`, keep test-only helpers inside the test target, and test private details through the public API.

## Tiers

Keep unit tests free of the real filesystem, processes, network, databases, message pumps and operating-system UI. Name and run anything that starts or drives a real external boundary as an integration test, and give platform-specific behaviour its own integration target.

## Cases

- Test observable contracts, boundary values, failure results, ownership and state transitions, with small explicit inputs over shared mutable fixtures.
- Make a regression test fail for the defect before the fix, and have it describe the behaviour, not the incident or ticket number.
- On a red run, find whether the implementation, the expectation or the tier is wrong, and change an assertion only when its expectation is wrong.
- Run the focused preset while iterating, and report a failure with the test's name and output.

## Check

Run the preset's build and `ctest --preset <preset> --output-on-failure`, and check that a new test links the production library, has no real external dependency at the unit tier, and would have failed before the fix.
