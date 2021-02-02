The `World` is the data structure holding all entities as well a collection of systems.

## Creation

In order to create entities and add components to them, you will need to create a world:

```js
import { World } from 'flecs';

const world = new World();
```

You can also change the configuration of the world:

```js
const world = new World({
  systems,
  components,
  maxComponentType,
  useManualPooling,
  EntityClass
);
```

### API

* `systems` → List of system classes to register. You can register systems at a later stage
* `maxComponentType` → Number of different component classes expected. Going over will raise an error
  * Default: `128`
* `useManualPooling` → If `true`, no object pools is used, and component / entity are created on demand
  * Default: `true`
* `EntityClass` → Class to instantiate when creating an entity



