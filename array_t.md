The `array_t` type is essentially a vector, or dynamic array with agnostic uniform typing. This means you can fill the array with any type you please; however, the array must only contain that type. For a nonuniform dynamic storage unit capable of holding multiple different types see [list_t](list_t). The `array_t` is essentially the brother of the `list_t`. It is stricter, but offers optimizations not available with the `list_t`.

- [X] Dynamic Type (Can be Resized After Definition)
- [X] Type Agnostic (Can Hold any Type of Variable)
- [X] Optimizable (Can Optimize for Circumstances)
- [ ] Non-Uniform (Must Hold All of the Same Variable)

## `array_t` API