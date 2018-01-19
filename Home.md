# Filtry tekstur

Najbardziej sensowne ustawienia:

* min: `TextureFilter.MipMapLinearNearest` - najbliższa mip-mapa, a później liniowa interpolacja (`GL_LINEAR_MIPMAP_NEAREST`)
* mag: `TextureFilter.Linear` - liniowa interpolacja (`GL_LINEAR`)

```
val title = Texture(Gdx.files.internal ("title.png"), true)  // true - create mipmaps
title.setFilter(Texture.TextureFilter.MipMapLinearNearest, Texture.TextureFilter.Linear)
```
