[![Build Status](https://github.com/pqrs-org/cpp-cf-string/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-cf-string/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-cf-string/blob/main/LICENSE.md)

# cpp-cf-string

A utility for `CFString`.

## Requirements

cpp-cf-string depends the following classes.

- [pqrs::cf::cf_ptr](https://github.com/pqrs-org/cpp-cf-cf_ptr).

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
