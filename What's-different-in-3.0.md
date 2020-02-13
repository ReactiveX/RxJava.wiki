#### Table of contents

- [Introduction](#introduction)
  - [Maven coordinates](#maven-coordinates)
  - [Java 8](#java-8)
  - [Package structure](#package-structure)
- [Behavior changes](#behavior-changes)
- [API changes](#api-changes)
  - [New Types](#new-types)
  - [API additions](#api-additions)
  - [API expansions](#api-expansions)
  - [API removals](#api-removals)
  - [Moved components](#moved-components)
- [Miscellaneous](#miscellaneous)

# Introduction

## Maven coordinates

## JavaDocs

The documentation of the various components can be found at 

- http://reactivex.io/RxJava/3.x/javadoc/

Sub-version specific documentation is available under a version tag, for example

- http://reactivex.io/RxJava/3.x/javadoc/3.0.0-RC9

(replace `3.0.0-RC9` with `3.0.1` and so on in the future).

The documentation of the current snapshot is under

- http://reactivex.io/RxJava/3.x/javadoc/snapshot


## Java 8

## Package structure

RxJava 3 components are located under the `io.reactivex.rxjava3` package (RxJava 1 has `rx` and RxJava 2 is just `io.reactivex`. This allows version 3 to live side by side with the earlier versions. In addition, the core types of RxJava (`Flowable`, `Observer`, etc.) have been moved to `io.reactivex.rxjava3.core`.

Component | RxJava 2 | RxJava 3 |
----------|---------|----------|
Core | `io.reactivex` | `io.reactivex.rxjava3.core` |
Annotations | `io.reactivex.annotations` | `io.reactivex.rxjava3.annotations` |
Functions | `io.reactivex.functions` | `io.reactivex.rxjava3.functions` |
Disposables | `io.reactivex.disposables` | `io.reactivex.rxjava3.disposables` |
Subjects | `io.reactivex.subjects` | `io.reactivex.rxjava3.subjects` |
Processors | `io.reactivex.processors` | `io.reactivex.rxjava3.processors` |
Observers | `io.reactivex.observers` | `io.reactivex.rxjava3.observers` |
Subscribers | `io.reactivex.subscribers` | `io.reactivex.rxjava3.subscribers` |
Parallel | `io.reactivex.parallel` | `io.reactivex.rxjava3.parallel` |
Internal| `io.reactivex.internal` | `io.reactivex.rxjava3.internal` |




# Behavior changes

# API changes

## New Types

## Moved components

## API additions

## API expansions

## API removals

# Miscellaneous

