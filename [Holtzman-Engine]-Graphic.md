<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

The RenderSystemSFML is a custom rendering system for the RType game, utilizing the SFML library for graphics, sound, and user input. It manages the game window, renders sprites and text, handles user interactions like keyboard and mouse events, and manages audio playback.
# **Why SFML?**

The SFML library was chosen for the RType project due to its simplicity, modern C++ API, and efficient handling of 2D graphics and audio. Here's a comparison with other similar libraries:

- **SFML vs SDL**:<br> SFML provides a more intuitive, object-oriented API, making it easier to manage graphics and sounds. SDL is more low-level and versatile, offering broader platform support but requires more manual management.

- **SFML vs OpenGL**:<br> SFML simplifies 2D game development with built-in features for graphics and audio. OpenGL, while more powerful and flexible for 3D rendering, requires more complex setup and knowledge.

- **SFML vs Allegro**:<br> SFML offers a more modern API and better integration with C++'s object-oriented features, while Allegro, an older library, is known for its cross-platform capabilities but has a less user-friendly API.

# **Resource Management**

The RenderSystemSFML handles resources like textures, sprites, and audio through a caching system for efficient memory management.

- **Loading Textures**:<br> Textures are loaded from files and stored in a std::map for quick access during rendering.

```C 
bool RenderSystemSFML::loadTexture(const std::string& textureName, const std::string& filePath)
{
    try
    {
        auto texture = std::make_unique<sf::Texture>();
        if (!texture->loadFromFile(filePath))
        {
            throw std::runtime_error("Erreur lors du chargement de la texture : " + filePath);
        }
        _textures[textureName] = std::move(texture);
        return true;
    }
    catch (const std::exception& e)
    {
        std::cerr << "Erreur : " << e.what() << std::endl;
        return false;
    }
}
```

- **Caching System**:<br> The textures and sprites are stored in _textures and _sprites maps, allowing for efficient reuse without reloading from disk.

- **Memory Management**:<br> Resources like textures and sounds are stored using std::unique_ptr to ensure proper memory cleanup when they are no longer needed.

# **Integration with ECS**

The RenderSystemSFML is tightly integrated with the Entity-Component-System (ECS) architecture of RType, making it easy to manage graphical components.

- **Rendering Sprites**:<br> The system iterates over entities that have graphical components and draws their sprites using SFML.

```C 
void RenderSystemSFML::drawSprite(const std::string& spriteName, mlg::vec2 position)
{
    auto it = _spriteCache.find(spriteId);
    if (it != _spriteCache.end())
    {
        it->second->setPosition(position.x, position.y);
        if (_activeShader)
        {
            _window.draw(*it->second, _activeShader);
        }
        else
        {
            _window.draw(*it->second);
        }
    }
    else
    {
        std::cerr << "SFMLRenderSystem: Error drawing sprite: " << spriteId << std::endl;
    }
}
```

- **Handling User Input**:<br> The pollEvents method captures user input, like key presses or mouse movements, and updates entity states based on these events.

```C 
void RenderSystemSFML::pollEvents() {
    sf::Event event;
    while (_window.pollEvent(event)) {
        if (event.type == sf::Event::Closed) {
            _currentKeys[KeyCode::Close] = true;
        }
        // Additional event handling...
    }
}
```

- **System Architecture**:<br> The RenderSystemSFML serves as a system in the ECS framework, working alongside other systems like physics or collision handling to provide a seamless game experience.

# **Challenges and Solutions**

During development, several challenges arose that required specific solutions:

- **Performance Optimization**:<br> Loading large textures caused initial slowdowns. A caching system using std::map was implemented to store already loaded textures, reducing load times significantly.

- **Compilation Issues with CMake**:<br> Issues related to conan_toolchain.cmake and Unix Makefiles were resolved by ensuring proper dependency installation and adjusting build settings.

- **Memory Management**:<br> Using std::unique_ptr for textures and sounds ensured automatic cleanup, preventing memory leaks and improving overall stability.