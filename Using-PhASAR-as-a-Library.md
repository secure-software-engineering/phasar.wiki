Getting started using PhASAR as a library, first build and install PhASAR as described in the section ["Building PhASAR"](./Building-PhASAR).

To use PhASAR as a library, add

```cmake
find_package(phasar REQUIRED)
target_link_libraries(yourphasartool PUBLIC phasar)
```
to your CMakeLists.txt file.

If you only need specific components, use instead

```cmake
find_package(phasar COMPONENTS component1 component2 REQUIRED)
target_link_libraries(yourphasartool PUBLIC phasar::component1 phasar::component2)
```

Make sure to replace `component1` and `component2` with the phasar components that you need and `yourphasartool` with the cmake target of your phasar-based tool or library.
To be able to use PhASAR a C++ standard of 20 is required.

Please refer to the folders [use-phasar-as-library](https://github.com/secure-software-engineering/phasar/tree/development/examples/use-phasar-as-library) and [use-phasar-with-fetch-content](https://github.com/secure-software-engineering/phasar/tree/development/examples/use-phasar-with-fetch-content) for a complete example program, and how to include PhASAR into your project without requiring a system-wide installation.
