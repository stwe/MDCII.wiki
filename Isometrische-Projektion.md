# Umrechnung Map -> Bildschirm

zur Mathematik siehe den Artikel von: [Clint Bellanger](https://clintbellanger.net/articles/isometric_math/)

```
screen.x = (map.x - map.y) * TILE_WIDTH_HALF;
screen.y = (map.x + map.y) * TILE_HEIGHT_HALF;
```

Umsetzung in C++

```cpp
void mdcii::SandboxState::Render()
{
    auto mapToIso = [](const int t_x, const int t_y)
    {
        return glm::vec2(
            (t_x - t_y) * TILE_WIDTH_HALF,
            (t_x + t_y) * TILE_HEIGHT_HALF
        );
    };

    for (auto y{ 0 }; y < HEIGHT; ++y)
    {
        for (auto x{ 0 }; x < WIDTH; ++x)
        {
            auto isoPos{ mapToIso(x, y) };

            m_renderer->RenderTile(
                renderer::RenderUtils::GetModelMatrix(
                    isoPos,
                    glm::vec2(TILE_WIDTH, TILE_HEIGHT)
                ),
                ogl::resource::ResourceManager::LoadTexture("textures/red.png").id,
                *context->window, *context->camera
            );

            m_textRenderer->RenderText(
                std::to_string(x).append(",  ").append(std::to_string(y)),  // text
                isoPos.x + 16, isoPos.y + 8,                                // position
                0.25f,                                                      // scale
                glm::vec3(1.0f, 0.0f, 0.0f),                                // red
                *context->window, *context->camera
            );
        }
    }
}
```

Eine 4x8 große Karte wird dann so dargestellt:

![IsoMap](https://user-images.githubusercontent.com/2964748/173190154-2ea34a74-16e5-48d5-8fce-3ff96df74774.png)

Der Renderer nimmt die von der Funktion `mapToIso()` berechnete Bildschirmposition und zeichnet an dieser Stelle die Grafik `red.png`.

![red](https://user-images.githubusercontent.com/2964748/173191158-c3f4d738-c252-4b1e-ba51-29d0272d1ed8.png)

Die Methode `GetModelMatrix()` transformiert dafür ein aus zwei Dreiecken (sechs Vertices) bestehendes Quadrat an die richtige Bildschirmposition, und zwar in der angegebenen Größe. Ein Shader legt darauf die Textur.

```cpp
    constexpr float vertices[]
    {
        // pos      // tex
        0.0f, 1.0f, 0.0f, 1.0f,
        1.0f, 0.0f, 1.0f, 0.0f,
        0.0f, 0.0f, 0.0f, 0.0f,

        0.0f, 1.0f, 0.0f, 1.0f,
        1.0f, 1.0f, 1.0f, 1.0f,
        1.0f, 0.0f, 1.0f, 0.0f
    };
```






