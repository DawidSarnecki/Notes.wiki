### const [compile-time]
> a constant can only be given a value at its declaration and cannot have that value changed anywhere else. 

### readonly [run-time]
> readonly variable can have different values for different constructors in the same class.

### static [run-time]
> static member (variable, method, etc) belongs to the type of an object rather than to an instance of that type. 

### static readonly [run-time]
> It cannot be changed outside of its declaration or containing class's constructor (due to readonly).
> It is part of the type, not part of an instance of that type (due to static).

### Important
> If a const variable exists in Assembly A and is used in Assembly B, when Assembly A gets recompiled with a new value for the const variable Assembly B will still have the previous value until it is also recompiled.

### Summary
> Here's what you need to know about using const, static, and readonly:
> * If you know the value will never, ever, ever change for any reason, use const.
> * If you're unsure of whether or not the value will change, but you don't want other classes or code to be able to change it, use readonly.
> * If you need a field to be a property of a type, and not a property of an instance of that type, use static.
> * A const value is also implicitly static.

source: https://www.exceptionnotfound.net/const-vs-static-vs-readonly-in-c-sharp-applications/