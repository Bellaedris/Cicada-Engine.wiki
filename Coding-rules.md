> ONGOING WORK, FEEL FREE TO CONSULT @Bellaedris FOR ANY SUGGESTIONS OR REMARKS

# Coding rules and good practices

## Namespaces
Every class should be contained in a namespace. Overall, we should have namespaces for every easy to identify code group. If the project has an architecture like this:

cida/ \
├── core/ \
├── rendering/ \
│   ├── techniques/ \
│   ├── wrappers/ \
│   └── etc/ \
└── UI/

A class created under the "wrappers" folder should declare `namespace cida.rendering.wrappers`.

## Files and Classes
A file should only contain a single class/struct. By default, we will prefer to use structs as simple data containers, or limited to very simple behaviours.

Classes may hold structs inside their scope. in that case, the struct(s) should all be declared on top of the scope.

## Coding style

### Variables
|                         | Style            | Exemple                                   | Other                                  |
|-------------------------|------------------|-------------------------------------------|----------------------------------------|
| Public member           | camelCase        | public float texture                      | -                                      |
| Private member          | camelCase        | private float m_speed = 1f;               |                                        |
| Variable                | camelCase        | string type;                              | -                                      |
| Parameter               | camelCase        | int p_step = 1                            |                                        |
| Constant                | UPPER_SNAKE_CASE | const float MOVEMENT_SPEED = 1f;          | -                                      |

It is possible to prefix variable names to give more informations on their type. For instance, a boolean could be named `bIsEnabled`, a pointer could be named `pChild`. This is not mandatory.

`auto` is allowed when the type is easy to understand.

```cpp
// good exemples:
auto e = new MyClass(); // we know that e will be of type MyClass since it's repeated right after
auto e = std::make_unique<MyClass>(); // same, we repeated the class name just after
for(auto& e : elements) // non-obvious case, but it allows you to not writing the iterator type, which makes the code much more readable

// bad exemples:
auto e = GetSomething(); // GetSomething() type isn't immediately visible
auto e = "hello"; // non-obvious and misleading
```

### Classes
|                  | Style        | Exemple                 | Other                                                                                                                                                                                       |
|------------------|--------------|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Class           | PascalCase   | public Class Texture      | -                                                                                                                                                                            |
| Struct           | PascalCase   | public Struct TextureParameters          | All fields should remain public. Should keep minimal logic and stick to data containing |
| Interface        | PascalCase   | class IRenderTechnique | Must start with "I". All methods should be pure virtual (virtual MyMethod() = 0)                                                                                                               |

### Fonctions
|               | Style      | Exemple                         | Remarque                                                                                                                                                       |
|---------------|------------|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Getter/Setter | PascalCase | public float Speed() {get;set;} | Pas de Getters/Setters comme en java, utilisez les properties https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties |
| Général       | PascalCase | public static Init(float seed)  | Préciser private explicitement. Les valeurs par défaut sont à éviter, ou devront être à documenter PRECAUTIONNEUSEMENT.                                        |

## Naming
All variables and classes should have a significative name, giving informations on what the class does. Do not name anything "a" or "num". The only exception to this will be indices in for loops.\
A function returning a boolean should be name "Is", followed by what the function is actually checking.

## Const
Const need to be used whenever it's possible. If you want to make a const variable with a const pointer the syntax is as followed
`const Type * const myVar;`

## Getters/Setters
Accessing/editing private data should be done through getters and setters. 

## Macro functions
Those are to avoid most of the time. If you need one, try to think if it's possible to write a template<T> inline function(){} instead.

## Other
For functions that are extremely small (one liners, getters, setters), the function can be inlined to improve performance [(more on that here)](https://learn.microsoft.com/en-us/cpp/cpp/inline-functions-cpp?view=msvc-170).
`inline int GetData() { return data; };`

Methods whose sole purpose is to return data (getters, for instance) should be marked as [[nodiscard]]
`[[nodiscard]] inline int GetSize() { return size; };`

## Templated code
When using templates, using [concepts](https://en.cppreference.com/w/cpp/language/constraints.html) may be useful.

## Documentation
All classes/structs/functions must be documented. use [Doxygen-style ](https://doxygen.nl/manual/docblocks.html) block to document. You should be able to generate documentation blocks by typing `/**` or `\\\` and `enter` in most IDEs. You don't have to document every single members of a class. For instance, getters/setters and member variables don't have to be documented UNLESS THEY HAVE A NON-EVIDENT BEHAVIOUR. if you believe that a variable's objective is non-trivial, document it!

Exemple of a well documented class
```c#
namespace cida.core
{
    /** \brief Wrapper of an OpenGL texture representation
     */ 
    public class Texture
    {
        /** \brief handle to the OpenGL's texture id */
        public int m_handle;
       
        /** \brief Send image data to the GPU
         */ \param data pointer to an array of floats representing the pixel data of the texture
        public void BindData(float* data)
        {
            // do things
        }
    }
}

```

## Git usage
Use a `rebase` workflow!!! We want that clean history.

Follow the git flow way of doing git: each feature should be in a branch named `feature/whatYoureWorkingOn`, a bugfix in 'bugfix/...". A finished feature should be merged into develop through a merge request (don't forget to finalize the MR using merge and rebase). Avoid as much as possible to commit directly into develop.

Don't forget to `git pull -r` and `git rebase origin/develop` regularly if you are working on a big feature, to avoid huge conflicts when you finally want to merge.
