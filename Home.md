To save a value in binary : 

```cpp
BinarySaveContextExtension shared;
slr::BinarySaveContext context("filename", shared);
auto value = getValue();
slr::serialize(value, context, slr::BinarySaveInfo());
```
To load a value in binary : 
```cpp
BinaryLoadContextExtension shared;
slr::BinaryLoadContext context("filename", shared);
auto value;
slr::serialize(value, context, slr::BinaryLoadInfo());
```