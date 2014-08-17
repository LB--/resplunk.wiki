&lt;&lt; [[Home]]

When you `#include "resplunk/util/Cloneable.hpp"`, you get access to `resplunk::util::Cloneable<>` and `resplunk::util::CloneImplementor<>`. If you want to make a class cloneable, it and all its derived classes should derive from `CloneImplementor<>`. The first template parameter is your deriving class, and additionally  you can use e.g. `CloneImplementor<MyClass, std::shared_ptr>` or any other wrapper. If you want to pass additional arguments to the wrapper, you can do that too, e.g. `CloneImplementor<MyClass, std::unique_ptr, MyDeleter>`.

Once you have derived from `CloneImplementor<>`, you need to override the private virtual member function `clone()` (or omit it for abstract classes). All `CloneImplementor<>` does for you is provide the static `Clone()` member function which is used to properly clone a class.

Example cloneable class:
```cpp
struct MyClass
: resplunk::util::CloneImplementor<MyClass>
{
protected:
	MyClass(MyClass const &from) noexcept;
private:
	virtual MyClass *clone() const noexcept override
	{
		return new MyClass(*this);
	}
};
```
You need to properly implement the protected copy constructor to account for parent classes and deriving classes. Note that abstract classes do not need to implement the `clone()` member function as it will never (should never) be used.

## Cloning Instances
To properly clone an instance of a cloneable class, you need to call the static `Clone` member function from the class type you want the resulting clone to be accessible through:
```cpp
void f(SomeDerivedType const &v) noexcept
{
	auto clone0 = SomeDerivedType::Clone(v); //unique_ptr<SomeDerivedType>
	auto clone1 = SomeParentType::Clone(v); //unique_ptr<SomeParentType>

	g(*clone0);
	h(std::move(clone1));
}
```