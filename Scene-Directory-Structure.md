For each scene connected to the navigator we have a folder inside of `./src/scenes` to hold all the scene specific code like so:

```
- src
    - scenes
        - scene-name
            - scene-name.actions.js (optional)
            - scene-name.component.js
            - scene-name.constants.js (optional)
            - scene-name.container.js
            - scene-name.reducer.js (optional)
            - scene-name.reducer.test.js (optional)
            - scene-name.scene.js
            - scene-name.selectors.js (optional)
            - index.js
```

### Redux files

Redux files should only be included in the scene's folder if those actions and reducer are only used by that scene. If multiple scenes should have access to these actions, please create a folder in `./src/common/store`. A good rule of thumb for this is if you have to export the actions file from the scene's folder it should probably moved to common.

- **scene-name.actions.js:** For all redux actions that are specific to this scene.

- **scene-name.constants.js:** Typically used for storing the types for redux actions

- **scene-name.reducer.js:** Holds the scene specific reducer

- **scene-name.reducer.test.js:** Tests for the scene specific reducer

- **scene-name.selectors.js:** Holds the selectors for the scene. This is only needed if the scene needs access to state from the redux store
---

### Component Files

These files are where the component is created and composed together to create a scene for the navigation.

- **scene-name.component:** Holds the functional component for the scene. This file should only focus on the markup and styling.

- **scene-name.container:** Takes the scene component and composes in all state & dispatchers from redux, additional handlers, and lifecycle methods.

- **scene-name.scene:** Takes the container component and adds it to a scene object to be exported for use in the navigator.
---

### Index File

This file is used to export the files from the scene's folder. Typically this will only include `scene-name.scene.js` and `scene-name.reducer.js` (if there is a scene specific reducer).