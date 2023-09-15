# Asset Structure

## Overview
All assets that are loaded from disk (or elsewhere) are handled by the asset system. The code for this is all inside workshop.assets.

## asset_ptr's
References to assets are declared within the codebase using the asset_ptr<type> template. The type is the actual asset type that its referencing.

The asset_ptr's share similar semantics to smart pointers. They have various functions that can be used to check if the asset is loaded yet, if the pointer is valid, etc. If you attempt to deference an asset_ptr that is still loading it will block until the load completes.

Asset loading/unloading is handled automatically behind the scenes. Assets will not be unloaded if any asset_ptr's still reference them, and assets will automatically be loaded if a new asset_ptr is created.

You can load a new asset by calling the request_asset function of asset_manager (an instance of which can be got from the engine class).

```cpp
asset_ptr<model> model = asset_manager.request_asset<model>("data:models/mymodel.yaml", 0);
```

# Asset Files
All assets in workshop are defined in yaml files, this is primarily as its much easier to version and merge them in source control. The contents of the yaml file differ between the asset types, but most of them share roughly the same setup - a source file and any options to transform the source data when its loaded into the engine.

For example this is the asset file for a texture:

```yaml
type: texture
version: 1

usage: color

faces:
 - data:materials/noredist/quixel/cracked_asphalt_victadr/albedo.png
```

As you can see it defines a source png file and describes what it will be used for. Other assets files are relatively similar.

# Compiling Assets
Now obviously loading yaml files in at runtime is going to be slow to do in a production game, and a lot of the source assets for files - png/fbx/etc are similarly slow to load and parse. To avoid this, the engine compiles the assets into optimal propriatory formats which can be quickly loaded.

For example the example texture asset above would likely be compressed into a BC7 texture which can be copied directly to the gpu when as a binary blob.

When an asset is compiled it will be stored to a cache (normally on disk, but in theory could be on a network or elsewhere). The asset manager will always load the compiled form of the asset, and will only recompile it if the asset file (or any of its dependencies) have been modified.

# Loader
All asset types have a loader class which is derived from asset_loader. This class is responsible for parsing the yaml file, compiling it to its runtime format and writing it to disk.

These loaders have to be registered to the asset manager before they can be used. Most of the loaders for rendering assets for example are registered in renderer::register_asset_loaders.

# Importer
Asset types can also create and register an optional "Importer" type derived from asset_importer. These classes are mainly used by the editor and are resonsible for "importing" an asset by taking its source file (png/fbx/etc) and generating all the needed yaml asset files needed to get it into the engine. Imports are not neccessarily one-to-one, you can for example have a "scene" importer that would create many texture/material/model assets from the data contained in its source file.

# Hot Reloading
When an asset is loaded the asset manager will watch its file for changes. If the asset type supports hot reloading (defined by its loader overriding and returning true for can_hot_reload) the asset manager will reload the asset, and at the end of the frame will halt the renderer, swap the new asset for the old one and then continue running.