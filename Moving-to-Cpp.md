# DelAfterReboot is moving to C++

> [!NOTE]  
> PR #2 has been merged on February 8, 22:33 (UTC). DelAfterReboot is fully works on C++ now.
> 
> This page is just info about moving.

I decided to switch to C++. It was the best decision.

Compatibility has improved even more. The program size is 8 times smaller.
But the best thing is the speed. Look at the spreadsheet below.

| Programming language | Speed        | Script size | Compatibility                                    |
| :---:                | :---:        | :---:       | :---:                                            |
| C++                  | 0.07 seconds | 8.03 MB     | From Windows Vista                               |
| Python               | 0.87 seconds | 1.10 MB     | From Windows 7, may not work on optimized builds |

> [!NOTE]  
> The values ​​above may vary depending on the device and script version.

Random files used to test speed, created by this script:

```python
import os
import random
import string

def generate_random_content(length: int) -> str:
    chars = string.ascii_letters + string.digits
    return ''.join(random.choice(chars) for _ in range(length))

def create_files(folder_name: str, files_count: int, content_length: int):
    os.makedirs(folder_name, exist_ok=True)

    for i in range(1, files_count + 1):
        file_path = os.path.join(folder_name, f"file_{i}.txt")
        content = generate_random_content(content_length)

        with open(file_path, "w", encoding="utf-8") as f:
            f.write(content)

if __name__ == "__main__":
    create_files(
        folder_name="generated_files",
        files_count=10000,
        content_length=1000
    )

```
## Reasons why C++ is faster than Python
* Compiled vs interpreted: C++ is compiled directly into native machine code, while Python is executed by an interpreter, which adds overhead on every operation.

* Static typing: C++ knows variable types at compile time and can heavily optimize the code; Python checks types at runtime.

* Lower-level memory control: C++ works with raw, compact data structures and avoids extra object overhead. In Python, almost everything is a heap-allocated object with reference counting.

* Cheaper loops and function calls: Tight loops and function calls in C++ are extremely fast; in Python they are comparatively expensive.

* Better optimization by the compiler: C++ compilers apply aggressive optimizations like inlining, loop unrolling, and vectorization, which Python cannot do in the same way.

### It was difficult, but I did it. Now delafterreboot is even better.
