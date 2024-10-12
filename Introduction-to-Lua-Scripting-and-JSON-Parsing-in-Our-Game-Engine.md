<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

In the development of our game engine, we aim to provide a flexible and user-friendly environment that allows developers to easily extend and customize the game without directly modifying the core engine. To achieve this, we have chosen two key technologies: **Lua** for scripting and **JSON** for scene management. These technologies are integral to creating an accessible interface for users, allowing them to develop their own game logic, define scenes, and interact with the engine without needing advanced programming skills or recompilation of the engine itself.
# **Why Not Develop Customs Solutions?**

### 1. Lua

Redeveloping a scripting language like Lua is a significant undertaking that involves numerous challenges and considerations. This will take us as much time as recreating a complete engine, if not more.

### 2. Json

- **Time and Complexity**: Writing a custom JSON parser would be time-consuming and require considerable effort to ensure it handles all edge cases, such as nested objects, arrays, and error handling. Existing solutions like nlohmann_json are already mature, widely used, and well-tested.

- **Security**: Managing scene files, particularly user-generated ones, requires robust error handling and security measures. Developing a custom tool would involve implementing error checking and validation, which could easily introduce bugs or vulnerabilities if not handled correctly. nlohmann_json provides built-in safety mechanisms, reducing the risk of crashes or data corruption.

# Study 1: The Importance and Utility of Using Lua for Scripting

#### 1.1 Introduction to Lua Scripting
Lua is a lightweight, high-level, multi-paradigm scripting language. Widely used in the game development industry, Lua allows for rapid development, ease of use, and flexibility. For game engines, scripting provides a way to separate gameplay logic from engine functionality, enabling faster iteration and increased flexibility for game designers and developers. Lua, in particular, has become a popular choice in many game engines (e.g., Unity, CryEngine, and Roblox) due to its simplicity and seamless integration with C++.

#### 1.2 Why not do scripting in C++ ?

In the development of our game engine, we have chosen to use Lua as the primary scripting language due to its accessibility, which enables non-developers, such as designers and artists, to contribute without in-depth programming knowledge. Lua eliminates the need to recompile the entire engine for every script change, significantly speeding up the development process and allowing for rapid iteration and creativity. Its clean integration with our C++ engine ensures that users do not modify core engine code, promoting stability and modular architecture. Additionally, Lua's lightweight and dynamic nature allows users to define custom behaviors, AI, and interactions easily. By utilizing the Lua C API, we maintain complete control over the integration, effectively managing script execution, error handling, and security. This combination empowers users to create engaging gameplay experiences while preserving the engine's performance and integrity.

#### 1.3 Benefits of Using Lua for Scripting

- **Ease of Use and Readability**: Lua syntax is simple and clean, making it accessible to non-programmers. This simplicity allows game makers to easily write scripts without deep technical knowledge of the engine’s internals.

- **No Compilation Overhead**: One of Lua’s primary strengths is that it is interpreted at runtime. This allows for immediate testing and deployment of changes to game scripts, without requiring users to compile their code. This drastically reduces development time, as there is no need to rebuild the entire engine after every modification.

- **Performance Efficiency**: Lua is highly efficient for a scripting language, which provides Just-In-Time compilation. This balance between ease of use and performance makes Lua an ideal candidate for writing game logic.

- **Seamless C++ Integration**: Lua is designed to work well with C/C++. Using the Lua C API, you can easily call C++ functions from Lua and vice versa. This allows game engines to expose key functionalities (like physics, rendering, input).

- **Memory Management**: Lua has an automatic garbage collector, which helps manage memory dynamically, reducing memory-related bug.

- **Cross-Platform Compatibility**: Lua runs on all major operating systems and architectures. This ensures that game scripts can be run consistently across different platforms, which corresponds to the expectations of our project.
#### 1.4 Comparison of Lua with Other Scripting Languages

- **Python**: While Python is a popular scripting language, it is heavier and slower compared to Lua. Python’s memory usage and execution speed are not as efficient as Lua.

- **JavaScript**: JavaScript is used in some engines (e.g., Godot), but it’s primarily geared toward web development. Lua, by contrast, is tailored for embedding in applications and has a smaller runtime footprint.

- **Unreal’s Blueprints**: Unreal Engine uses Blueprints, a visual scripting system. While visual scripting is beginner-friendly. Unfortunately, this is extremely complex to implement and would take us a lot of time, so we have to rule out this option.

| Feature                  | **Lua** (5.4.7)                 | **Python**                    | **JavaScript**                 | **Custom C++ Scripting**        |
| ------------------------ | ------------------------------- | ----------------------------- | ------------------------------ | ------------------------------- |
| **Ease of Integration**  | Easy via Lua C API              | Heavy and complex integration | Challenging integration        | Complex; requires full control  |
| **Performance**          | Lightweight, efficient          | Higher memory overhead        | Moderate, but heavier than Lua | Fast, but no dynamic scripting  |
| **Ease of Use**          | Simple, readable, easy syntax   | Simple, but heavier syntax    | Widely known, but verbose      | Requires advanced C++ knowledge |
| **Compilation Overhead** | None, interpreted dynamically   | None, interpreted dynamically | None, interpreted dynamically  | Requires recompilation          |
| **Flexibility**          | Highly flexible, embeddable     | Flexible but slower           | Moderate flexibility           | Limited to predefined scripts   |
| **Error Handling**       | Lua C API provides full control | High-level error handling     | High-level error handling      | Error-prone if custom-built     |
| **Security**             | Secure with proper C API use    | Requires careful sandboxing   | Security risk if not sandboxed | Requires careful validation     |
#### 1.5 Why Use Lua C API Instead of Tools Like LuaBridge?

- **Fine-Grained Control**: The Lua C API provides direct control over how Lua scripts interact with C++ code. We can manage memory, handle errors with precision. This is important if we want to have control on performances and errors.

- **Lightweight and Efficient**: Libraries like LuaBridge simplify the integration of Lua and C++ by automatically handling binding, but this abstraction comes at a cost. LuaBridge adds overhead, making the engine bulkier and potentially reducing performance. The Lua C API is minimalistic, ensuring that the integration remains lightweight.

- **Flexibility**: LuaBridge offers a simplified interface but limits flexibility. The Lua C API allows custom handling of Lua objects, making it easier to adapt the engine’s internal systems to specific needs.
#### 1.6 Conclusion

Lua is a fast, flexible, and easy-to-learn scripting language that is perfect for game engines. Its performance efficiency and seamless integration with C++ make it a strong choice for managing game logic, allowing developers to iterate quickly and scale their games with minimal overhead.

### Study 2: The Importance and Utility of Using JSON for Scene Management in Game Engines

#### 2.1 Introduction to JSON in Scene Management

JSON (JavaScript Object Notation) is a lightweight data interchange format that is easy to read and write for both humans and machines. For our game engines, JSON is an ideal format for defining and managing scenes, game objects, and their properties due to its simplicity and structure. JSON provides a clear, human-readable way to organize game world data while also being easy to parse and manipulate programmatically.

#### 2.2 Benefits of Using JSON for Scene Management

- **Human-Readable**: JSON is a text-based format that is easy for designers and developers to read and write.

- **Flexibility**: JSON can handle complex hierarchical data structures, making it perfect for organizing game scenes with entities, components, and nested properties. Adding or modifying data is simple.

- **Lightweight and Efficient**: JSON is lightweight, which means that loading and saving scenes is fast and efficient.

#### 2.3 Why Use nlohmann_json for C++?

- **Ease of Use**: **nlohmann_json** provides an intuitive, easy-to-use API that mirrors native C++ syntax, reducing the complexity of working with JSON files. Its design allows for seamless integration with STL containers like `std::vector` and `std::map`, making it easier to parse and store scene data in familiar data structures.

- **Performance**: The library is optimized for parsing and serializing JSON files quickly, which is crucial for loading large or complex scenes.

- **Error Handling**: nlohmann_json has built-in error handling, making it safer to use. This is important because we are dealing with user input and can lead to multiple errors.

#### 2.5 Comparison with Other Formats

- **XML**: XML is more verbose and harder to read than JSON. While XML can handle complex data, its format is not as intuitive, and parsing it requires more computational power. JSON’s cleaner structure makes it easier to use and more efficient.

- **YAML**: YAML is more readable than JSON but is more error-prone due to its reliance on indentation. Parsing YAML can also be slower compared to JSON. Also YAML is a little less widespread than JSON among non-developers, making it less accessible.

| Feature            | **JSON** (with nlohmann_json)              | **XML**                        | **YAML**                                                      |
| ------------------ | ------------------------------------------ | ------------------------------ | ------------------------------------------------------------- |
| **Readability**    | Clean, easy-to-read structure              | Verbose, harder to read        | Human-readable, but indentation-sensitive                     |
| **Parsing Speed**  | Fast and lightweight                       | Slower due to verbosity        | Slower than JSON due to complexity                            |
| **Complexity**     | Simple key-value structure                 | Supports complex hierarchy     | Can handle complex data, but indentation makes it error-prone |
| **Flexibility**    | Highly flexible                            | Flexible but more complex      | Flexible but prone to indentation errors                      |
| **Ease of Use**    | Easy to use and modify                     | Difficult without proper tools | More readable, but error-prone                                |
| **Error Handling** | Built-in error handling with nlohmann_json | Requires strict validation     | More error-prone due to formatting                            |

#### 2.7 Conclusion

JSON is an ideal format for managing scene data in game engines due to its readability, flexibility, and performance. nlohmann_json provides a fast, easy-to-use library for integrating JSON with C++. Writing a custom solution would introduce unnecessary complexity and risk, while nlohmann_json allows for fast, secure, and robust handling of scene files.