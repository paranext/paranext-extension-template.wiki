# Experimental APIs in Platform.Bible

This page explains what "experimental" means for a Platform.Bible API, how to recognize one, and how to mark one when you're authoring an API yourself.

## What does experimental mean

An API marked **experimental** is one whose shape is not yet considered stable enough to depend on. It may change or be removed in any future release without following semantic versioning. The marker is informational only: experimental APIs behave identically to stable ones at runtime — nothing is gated, no consent is required.

**New API is experimental by default.** Mark every new public API experimental — a new command, data provider, network object or event, settings key, exported type, function, component or hook, and a new member or parameter added to an existing stable API. Leave the marker off only when you are very confident the contract is solid, general-purpose and will hold, and say why in your PR description. A stable API can only be removed or reshaped through a deprecation cycle, because extensions you don't know about may depend on it; an experimental one can change without one. Most new API fits at least one of these:

- APIs designed for one particular UI or use case rather than a broad audience.
- APIs whose shape is likely to change as you learn how they're used.
- APIs added to unblock a feature without long-term-suitability review.
- APIs not yet covered by tests in a meaningful way.

When the API has stabilized and earned confidence, graduate it out of experimental (see [When to graduate an API out of experimental](#when-to-graduate-an-api-out-of-experimental)). Promote out of experimental deliberately, not by accident.

## Recognizing experimental APIs

Three ways:

**In the import path.** Everything you import from `platform-bible-react/experimental` or `platform-bible-utils/experimental` is experimental. Those entry points carry no stability guarantee: a symbol there may change shape, move, or disappear at any time.

**In your editor.** Hover over an API in TypeScript and look for the `@experimental` tag in the docstring. Check the **specific member** you're using, not just its containing type — marking an interface `@experimental` does not automatically tag its methods in editor tooling, so a method is only flagged if it carries the tag itself. A well-marked experimental API tags each member individually, so you can trust the tag on the exact method or property you're hovering. A new parameter on an otherwise stable API has no tag of its own: its `@param` text starts with "Experimental:".

**At runtime.** Inspect the live OpenRPC document (Help -> Open Developer Documentation, or call the `rpc.discover` JSON-RPC method against the platform's WebSocket on port 8876). Experimental methods, notifications, and network objects carry `"x-experimental": true`. An experimental parameter on a stable method has a `summary` that starts with `[EXPERIMENTAL] `.

## Marking an API experimental — by surface

For each surface there are two complementary places to apply the marker: the TypeScript types (so IDE consumers see it) and the registration call's documentation (so the OpenRPC document reflects it). Apply both whenever you can — except for a new parameter on a stable API (below).

> **Tag each member, not just the container type.** Marking an interface `/** @experimental */` does **not** make its methods show as experimental in editor tooling — the tag does not cascade to members. So when you mark an interface experimental (e.g. a network object or data-provider type you expose), also put `/** @experimental */` on **each method** of that interface. Otherwise consumers hovering those methods won't see the marker.

### Commands

```typescript
declare module 'papi-shared-types' {
  export interface CommandHandlers {
    /** @experimental */
    'myExt.expCmd': (arg: string) => Promise<void>;
  }
}

await papi.commands.registerCommand('myExt.expCmd', handler, {
  method: {
    'x-experimental': true,
    summary: 'Does the experimental thing',
    params: [{ name: 'arg', schema: { type: 'string' } }],
    result: { name: 'returns', schema: { type: 'null' } },
  },
});
```

### A new parameter on a stable API

A new parameter added to an API that is already stable is experimental by itself; the rest of the API stays stable. Don't put `@experimental` on the function or `'x-experimental': true` on the method for it — both mark the whole API experimental. Say it in the parameter's `@param` text, and in its `summary` on the wire, starting with `[EXPERIMENTAL] ` — the prefix the platform puts on experimental methods' summaries:

```typescript
declare module 'papi-shared-types' {
  export interface CommandHandlers {
    /**
     * Does the stable thing.
     *
     * @param arg The thing to do it to.
     * @param waitMs Experimental: may change or disappear without notice. The longest to wait,
     *   in milliseconds.
     */
    'myExt.stableCmd': (arg: string, waitMs?: number) => Promise<void>;
  }
}

await papi.commands.registerCommand('myExt.stableCmd', handler, {
  method: {
    summary: 'Does the stable thing',
    params: [
      { name: 'arg', schema: { type: 'string' } },
      {
        name: 'waitMs',
        required: false,
        summary: '[EXPERIMENTAL] May change or disappear without notice. The longest to wait, in ms',
        schema: { type: 'number' },
      },
    ],
    result: { name: 'returns', schema: { type: 'null' } },
  },
});
```

A new **member** (a property or method) on a stable type takes `/** @experimental */` on the member itself.

### Network objects

Network objects have no `papi-shared-types` registry — consumers acquire one with a type parameter (`papi.networkObjects.get<IMyObjectService>('myObj')`). So on the **TypeScript** side, mark the interface you export and **each of its methods** (or just specific methods if you do not want the whole network object to be experimental):

```typescript
/** @experimental */
export interface IMyObjectService {
  /** @experimental */
  doThing(arg: string): Promise<MyResult>;
}
```

On the **wire**, `networkObjectService.set` accepts a `NetworkObjectDocumentation` parameter. Setting `'x-experimental': true` at the top level fans out to every method exposed by the object — you don't repeat it per method in the registration:

```typescript
await papi.networkObjects.set('myObj', impl, 'object', /* attributes */ undefined, {
  'x-experimental': true,
});
```

To mark only a specific method on the wire, set it on that method's entry in `documentation.methods[]` instead of at the top level.

### Data providers

On the **TypeScript** side, mark the data provider's entry in the `DataProviders` augmentation and **each method** of its interface (or just specific methods if you do not want the whole data provider to be experimental):

```typescript
declare module 'papi-shared-types' {
  export type MyDataMethods = {
    /** @experimental */
    doThing(arg: string): Promise<MyResult>;
  };

  export type MyDataProvider = IDataProvider<MyDataTypes> & MyDataMethods;

  export interface DataProviders {
    /** @experimental */
    'myExt.myData': MyDataProvider;
  }
}
```

Data providers are network objects underneath, so the same **wire** fanout applies — pass the documentation parameter as `NetworkObjectDocumentation`:

```typescript
await papi.dataProviders.registerEngine('myDP', engine, dataProviderType, attributes, {
  'x-experimental': true,
});
```

### WebView providers

```typescript
await papi.webViewProviders.registerWebViewProvider(
  'myView',
  provider,
  /* attributes */ undefined,
  /* documentation */ { 'x-experimental': true },
);
```

Marking a WebView provider experimental implies the provider's WebView state shape and `getWebView` options shape are also experimental. There's no per-property granularity for state/options at this level — graduate the whole provider out of experimental when ready.

### Project data providers

PDPs need marking in two places: the `projectInterfaces` declaration (TypeScript) and the documentation each PDP is created with (wire).

```typescript
declare module 'papi-shared-types' {
  export interface ProjectDataProviderInterfaces {
    /** @experimental */
    'myExt.expInterface': IProjectDataProvider<MyDataTypes>;
  }
}

const factory: IProjectDataProviderEngineFactory<['myExt.expInterface']> = {
  // ...getAvailableProjects...
  async createProjectDataProviderEngine(projectId) {
    return {
      projectDataProviderEngine: new MyPdpEngine(projectId),
      documentation: { 'x-experimental': true },
    };
  },
};

await papi.projectDataProviders.registerProjectDataProviderEngineFactory(
  'myExt.expFactory',
  ['myExt.expInterface'],
  factory,
);
```

The documentation passed to `registerProjectDataProviderEngineFactory` marks only the factory's own methods. To mark the PDPs it creates, have `createProjectDataProviderEngine` return `{ projectDataProviderEngine, documentation: { 'x-experimental': true } }` instead of just the engine; to mark only some of a PDP's methods, give that `documentation` a `methods` entry per method instead of the top-level flag. The same return value can carry per-PDP `attributes`.

### Network events

Declare your event in the `NetworkEvents` interface and create the emitter — the payload type is inferred from the registry, and the platform handles registration uniformly.

```typescript
declare module 'papi-shared-types' {
  export interface NetworkEvents {
    /** @experimental */
    'myExt.somethingHappened': { foo: string };
  }
}

const emitter = await papi.network.createNetworkEventEmitterAsync('myExt.somethingHappened', {
  notification: {
    'x-experimental': true,
    summary: 'Fires when something experimental happens',
    params: [
      { name: 'event', schema: { type: 'object', properties: { foo: { type: 'string' } } } },
    ],
  },
});
// emitter is PlatformEventEmitter<{ foo: string }> — the payload type is inferred
```

If any other process tries to register the same event name, the platform rejects the second registration. Each event has exactly one source.

Subscribing is symmetric — pass the same name, no explicit type parameter needed:

```typescript
papi.network.getNetworkEvent('myExt.somethingHappened')((event) => {
  // event is { foo: string } — inferred from the registry
});
```

Only events created with `createNetworkEventEmitterAsync` can carry the experimental marker — the deprecated synchronous `createNetworkEventEmitter` isn't centrally registered, so it never appears in the OpenRPC document. See [PAPI: network events](PAPI#createnetworkeventemitterasync) for the full event APIs, multi-source platform events, and the deprecations.

### Settings

Mark the setting's entry in the `SettingTypes` (or `ProjectSettingTypes`) augmentation. Settings contributions have no experimental field, so there is no wire marker:

```typescript
declare module 'papi-shared-types' {
  export interface SettingTypes {
    /** @experimental The setting name and value semantics may change. */
    'myExt.tuningKnob': number;
  }
}
```

### `platform-bible-react` and `platform-bible-utils`

These libraries have two entry points. New symbols ship on the `platform-bible-react/experimental` and `platform-bible-utils/experimental` entry points, which are themselves the marker. The exception is the type of a new experimental member of a stable export — the type of a new experimental prop on a stable component, for example: it ships on the main entry point, tagged `@experimental`.

### Menu extensibility

Mark an extension point (a column, group, or whole WebView menu) experimental so other extensions know not to depend on its shape:

```jsonc
{
  "columns": {
    "myExt.myColumn": {
      "label": "%myColumn.label%",
      "order": 1,
      "isExtensible": true,
      "isExperimental": true,
    },
  },
}
```

Available on `OrderedExtensibleContainer` (columns, groups), `ColumnsWithHeaders`, and `WebViewMenu`. Extensions reading menu data should check `isExperimental` before contributing to it.

## Encoding reference

These conventions show up across the surfaces — each follows the surrounding code style:

| Where you see it                         | Field                    |
| ---------------------------------------- | ------------------------ |
| TSDoc tag in `.ts` source                | `@experimental`          |
| OpenRPC document (over the wire)         | `"x-experimental": true` |
| Menus model JSON                         | `"isExperimental": true` |
| Internal TypeScript registration options | `isExperimental: true`   |
| A new parameter on a stable API          | `Experimental:` in its `@param` text; `[EXPERIMENTAL] ` at the start of its OpenRPC `summary` |

You write all of them; nothing is auto-extracted. The TSDoc tag is for IDE/documentation consumers. The OpenRPC field is for runtime tooling that reads the live document. The menus field is data on a menu contribution that other extensions can read.

## What experimental does NOT do

- It does **not** prevent extensions from calling the API.
- It does **not** require any opt-in or manifest acknowledgement.
- It does **not** emit runtime warnings when called.
- It does **not** change the API's type signature or shape — it is only documentation: a tag, a field, a note on a parameter, or the `/experimental` import path.

The marker is purely informational — its purpose is to set expectations, not to enforce them.

## When to graduate an API out of experimental

Once the API has:

- Settled on a stable shape that hasn't needed change in some time.
- Meaningful test coverage exercising its real use.
- Demonstrated suitability for a broader audience than the original use case.

Remove the `@experimental` TSDoc tag from the type declaration. Remove the `'x-experimental'` field from the registration documentation. For a parameter, remove the experimental note from its `@param` text and its `summary`. Note the promotion in the changelog or release notes so consumers see the API has stabilized.

In `platform-bible-react` and `platform-bible-utils`, a graduating symbol is exported from the main entry point **and** kept on the `/experimental` entry point for at least one release, so code that imports it from `/experimental` keeps compiling. Switch your imports to the main entry point during that release; the `/experimental` export is removed after it.

## See also

- **`@deprecated` convention** — the sibling marker for APIs being phased out. Format: `/** @deprecated 3 December 2024. Renamed to X. */` — a date plus the reason.
- **Migrating event emitters to the async API** — replace `createNetworkEventEmitter` with `await createNetworkEventEmitterAsync`. Module-level emitter constants become `let` bindings assigned inside an `initialize` function, with accessor logic that handles the not-yet-initialized case. See [PAPI](PAPI) for the network event APIs.
