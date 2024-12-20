# What is a Plugin?
A plugin can be seen as code that is meant to work with the Discord application.  

## Where are plugins stored?
Plugins can be found in the `src/plugins` directory, and each plugin should have a unique folder name.

## Plugin Structure
```
├───src
│   └───core
└───plugins
    └───your-plugin
        ├───dependencies.json (alt: package.json)
        ├───slash
        │   └───ping.ts
        ├───text
        │   ├───getMyId.otf
        │   └───mute.ttf
        └───index.ts
```

In fact, the most important thing is the `index.ts` is at the root of the plugin, it is it that is imported into the project.  
So use it as a starting point.  
You come up with the rest of the structure yourself.

## Disabling Plugins

If you wish to disable a plugin simply add a ` ! ` before the folder name.

Alternatively you can add a file named `.disable` to the plugin folder to disable it.