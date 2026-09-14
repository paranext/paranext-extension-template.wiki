**Platform API (PAPI)** is a set of TypeScript APIs that you can use in your extension.

Each workspace contains a set of functions and variables provided to extensions for communicating across the PAPI and performing various tasks.

You can call these workspaces in your extension like:

```typescript
papi.<workspace_name>.<member_name>
```

Explore [the automatically generated documentation of the PAPI](https://paranext.github.io/paranext-core/) on Github Pages or look at [the PAPI's TypeScript type declaration file (`papi.d.ts`)](https://github.com/paranext/paranext-core/blob/main/lib/papi-dts/papi.d.ts) for the latest details about the PAPI.

# Services

The services are unified modules that make importing the tools of the PAPI easy. There are frontend, backend, and a shared service. An extension file should either use papi-frontend or papi-backend, but not both.

## Shared Service

```
src/shared/services/papi.service.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/ac1dbfa1937e7d3bc59a4c91e7bbc4453f97c46c/src/shared/services/papi.service.ts)

This is a unified module for accessing API features in extensions. The classes, functions, and workspaces exported from this module are shared between the frontend and backend. That means you can access all of these through the frontend and backend services, and you should not access it directly. This service exports the following:

```typescript
const papi = {
	//Classes
	EventEmitter: papiEventEmitter,

	//Functions
	fetch: internetService.fetch,

	//Services/Workspaces
	commands: commandService,
	utils: papiUtil,
	webViews: papiWebViewService,
	network: papiNetworkService,
	logger,
	internet: internetService,
	dataProviders: dataProviderService,
	dialogs: dialogService,
};
```

A few small functions and workspaces here are described below, and the rest of the functions and workspaces are described in following sections on this page.

### `fetch`

provides a way to get anything from the Internet

### `logger`

provides a general logging system. The items that you log appear in the Platform.Bible console and go to file.

#### Location of log file

- macOS: ~/Library/Logs/`{app name}`/main.log
- Linux: ~/.config/`{app name}`/logs/main.log
- Windows: %USERPROFILE%\AppData\Roaming\ `{app name}`\logs\main.log

### `internet`

Currently, this module only has `fetch` making it a longer way to get to `fetch`.

## Frontend

```
src/renderer/services/papi-frontend.service.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/main/src/renderer/services/papi-frontend.service.ts)

This is a unified module for accessing PAPI features in the WebView. This module exports all of the shared services as well as the PAPI React-related APIs like hooks. These two features are for use inside of React WebViews.

You can import the papi-frontend into your extension like:

```typescript
import papi from "papi-frontend";
```

You can import papi-related React hooks via `papi-frontend/react`:

```typescript
import { useData, useDataProvider, ... } from "papi-frontend/react";
```

## Backend

```
/src/extension-host/services/papi-backend.service.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/main/src/extension-host/services/papi-backend.service.ts)

This is a unified module for accessing API features in the extension backend. This module exports all of the shared services as well as the storage service. The `ExtensionStorageService` provides extensions in the extension host the ability to read/write data based on the extension identity and current user. This service does not work in the renderer process.

You can import the papi-backend into your extension like:

```typescript
import papi from "papi-backend";
```

# Events

```
/src/shared/models/papi-event-emitter.model.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/ac1dbfa1937e7d3bc59a4c91e7bbc4453f97c46c/src/shared/models/papi-event-emitter.model.ts)

This file contains the interfaces, classes, and functions related to events and event emitters. The `PapiEventEmitter` is an event manager that accepts subscriptions to an event and runs the subscription callbacks when the event is emitted.

`EventEmitter` is a class that allows you to create events and subscribe to them. This class is local which means that it cannot cross or go between the four processes (main, renderer, extension-host, C#). There are no predefined events for extensions, they are unique to the design of your extension.

```
/src/shared/models/papi-event.model.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/ac1dbfa1937e7d3bc59a4c91e7bbc4453f97c46c/src/shared/models/papi-event.model.ts)

This file contains declarations for `PapiEvent`, `PapiEventHandler`, and `PapiEventAsync`.

```
/src/shared/models/papi-network-event-emitter.model.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/ac1dbfa1937e7d3bc59a4c91e7bbc4453f97c46c/src/shared/models/papi-network-event-emitter.model.ts)

This file contains the networked version of `EventEmitter`.

# Commands

```
/src/shared/services/command.service.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/ac1dbfa1937e7d3bc59a4c91e7bbc4453f97c46c/src/shared/services/command.service.ts)

The command service provides a unified interface for registering, sending, and receiving commands with the Platform.Bible backend. It is exposed through the PAPI, allowing extensions to both register their own commands and invoke commands from other extensions.

A command name uniquely identifies a command in the PAPI and therefore corresponds to a single handler function. By contrast, [Events](#events) can have multiple listeners, each with its own handler.

## sendCommand

Sends a command to the backend and returns a promise that resolves with the command’s result. The command executes asynchronously on the backend via the PAPI, and its return value is marshalled back to the caller.

```typescript
export const sendCommand = async <CommandName extends CommandNames>(
	commandName: CommandName,
	...args: Parameters<CommandHandlers[CommandName]>
): Promise<Awaited<ReturnType<CommandHandlers[CommandName]>>> => {};
```

<table>
  <tr>
   <td><strong>Parameter</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr style="vertical-align: top;">
   <td><code>commandName</code>
   </td>
   <td>Command name for command function
   </td>
  </tr>
  <tr style="vertical-align: top;">
   <td><code>…args</code>
   </td>
   <td>Arguments of command to send with function
   </td>
  </tr>
</table>

<table>
  <tr>
   <td><strong>Return Type</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr style="vertical-align: top;">
   <td rowspan="2" ><code>
   Promise&lt;Awaited&lt;ReturnType&lt;
   CommandHandlers[CommandName]&gt;&gt;&gt;</code>
   </td>
   <td rowspan="2" >A promise that resolves to the command’s return value, or rejects if the command throws.
   </td>
  </tr>
</table>

### Example:

```typescript
papi.commands.sendCommand("someExtension.doStuff", myWebViewId);
```

## registerCommand

Asynchronously registers a command on the PAPI, providing the handler function to execute whenever the command is invoked. When the command runs, the handler returns its result to the sender via the PAPI and, if necessary, can emit an event to notify listeners that the command was performed.

```typescript
export const registerCommand: <CommandName extends CommandNames>(
   commandName: CommandName,
   handler: CommandHandlers[CommandName],
   commandDocs?: SingleMethodDocumentation,
   commandOptions?: NetworkMethodHandlerOptions,
) => Promise<UnsubscriberAsync>
```

<table>
  <tr>
   <td><strong>Parameter</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr style="vertical-align: top;">
   <td><code>commandName</code>
   </td>
   <td>Command name to register for handling. Note: Command names must consist of two strings separated by at least one period. To ensure future-proofing (in case the API is expanded to allow dot notation), use lower camel case for the strings, separated by exactly one period.
   </td>
  </tr>
  <tr style="vertical-align: top;">
   <td><code>handler</code>
   </td>
   <td>Handler function to run when the command is invoked
   </td>
  </tr>
  <tr style="vertical-align: top;">
   <td><code>commandDocs</code> (optional)
   </td>
   <td>Documentation for the command
   </td>
  </tr>
  <tr style="vertical-align: top;">
   <td><code>commandOptions</code> (optional)
   </td>
   <td>Options for the command
   </td>
  </tr>
</table>

<table>
  <tr>
   <td><strong>Return Type</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr style="vertical-align: top;">
   <td><code>Promise&lt;UnsubscriberAsync&gt;</code>
   </td>
   <td>A promise that resolves to an asynchronous unsubscriber function if the command was successfully registered. If registration fails, it rejects. <em>Note: Calling the unsubscriber function attempts to unregister the command handler and returns a promise that resolves to</em> <code>true</code> <em>if the unsubscribe operation succeeds.</em>
   </td>
  </tr>
</table>

### Example:

```typescript
papi.commands.registerCommand(
	"someExtension.doStuff",
	(webViewId: string) => {
		return webViewId ? `Did stuff for ${webViewId}` : `Did other stuff`;
	},
  {
    method: {
      summary: 'Do some good stuff.',
      params: [
        {
          name: 'webViewId',
          required: false,
          summary: 'The ID of the web view that the operation is for.',
          schema: { type: 'string' },
        },
      ],
      result: {
        name: 'return value',
        summary: 'A short description of the stuff that was done.',
        schema: { type: 'string' },
      },
    },
  },
  {
    timeoutMilliseconds: 5000,
  },
);
```

# Dialogs

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/main/src/shared/services/dialog.service-model.ts)

The dialog service (accessed via `papi.dialogs`) exposes methods with which an extension can prompt the user for responses with dialogs.

## showDialog

```typescript
showDialog<DialogTabType extends DialogTabTypes>(
    dialogType: DialogTabType,
    options?: DialogTypes[DialogTabType]['options'],
  ): Promise<DialogTypes[DialogTabType]['responseType'] | null>;
```

<table>
  <tr>
   <td>

<strong>Parameter</strong>

   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
<tr>
   <td><code>dialogType</code>
   </td>
   <td>the type of dialog to show the user
   </td>
  </tr>
  <tr>
   <td><code>options</code>
   </td>
   <td>various options for configuring the dialog that shows
   </td>
  </tr>
</table>

<table>
  <tr>
   <td><strong>Return</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td><code>DialogTypes[DialogTabType]['responseType']</code>
   </td>
   <td>Returns the user's response. The type is dependent on which dialog is used
   </td>
  </tr>
<tr>
   <td><code>null</code>
   </td>
   <td>If the user cancels
   </td>
  </tr>
  <tr>
   <td><code>Error</code>
   </td>
   <td>If unsuccessful
   </td>
  </tr>
</table>

## selectProject

```typescript
selectProject(options?: DialogOptions): Promise<string | null>;
```

<table>
  <tr>
   <td>

<strong>Parameter</strong>

   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td><code>options</code>
   </td>
   <td>various options for configuring the dialog that shows
   </td>
  </tr>
</table>

<table>
  <tr>
   <td><strong>Return</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td><code>string</code>
   </td>
   <td>Returns the user's selected project id
   </td>
  </tr>
<tr>
   <td><code>null</code>
   </td>
   <td>If the user cancels
   </td>
  </tr>
  <tr>
   <td><code>Error</code>
   </td>
   <td>If unsuccessful
   </td>
  </tr>
</table>

# Utils

```
/src/shared/utils/papi-util.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/ac1dbfa1937e7d3bc59a4c91e7bbc4453f97c46c/src/shared/utils/papi-util.ts)

This file contains functions to handle subscribe and unsubscribe actions. These functions are exposed on the PAPI for use in your extension, and specifically cleanup in the `activate` function of the entry file.

## Utility Functions

```
/src/shared/utils/util.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/ac1dbfa1937e7d3bc59a4c91e7bbc4453f97c46c/src/shared/utils/util.ts)

This file contains a mismatch of utility functions. Currently, the functions included are not expected to be of much use to extension developers.

# Hooks

```
/src/renderer/hooks/papi-hooks/index.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/ac1dbfa1937e7d3bc59a4c91e7bbc4453f97c46c/src/renderer/hooks/papi-hooks/index.ts)

React hooks let you use state and other React features without writing a class. There are built-in hooks that come with React or you may build your own. You can read more about React hooks in the [React docs](https://react.dev/reference/react). The PAPI has exposed hooks for you to use in your React WebViews. You can import papi-related React hooks via `papi-frontend/react`:

```typescript
import { useData, useDataProvider, ... } from "papi-frontend/react";
```

## useDataProvider

Gets a data provider with specified provider name

## useProjectDataProvider

Gets a project data provider with specified provider name

## useData

Subscribes to run a callback on a data provider’s data with specified selector on any data type that data provider serves

## useProjectData

Subscribes to run a callback on a project data provider’s project data with specified selector on any project data type that project data provider serves

## useDialogCallback

Provides a callback to run to get a response from a dialog as well as states that indicate the dialog's response and whether the dialog is open.

# Data Provider

```
src/shared/services/data-provider.service.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/ac1dbfa1937e7d3bc59a4c91e7bbc4453f97c46c/src/shared/services/data-provider.service.ts)

Data providers allow you to interact with PAPI data and hold resources to manage. It outlines what data you are sending, and what to expect back. The Data Provider service handles registering data providers and serving data around the PAPI. A data provider can provide multiple types of data, but they should be closely associated. Data is generally associated to a project, but it doesn’t have to be.

Data Provider model

```
/src/shared/models/data-provider.model.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/444260d0dded9104f686345d12d53097f0d91f5e/src/shared/models/data-provider.model.ts#L212)

Data Provider interface

```
src/shared/models/data-provider.interface.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/444260d0dded9104f686345d12d53097f0d91f5e/src/shared/models/data-provider.interface.ts#L7)

Data Provider Engine model

```
/src/shared/models/data-provider-engine.model.ts
```

[Link to File in GitHub](https://github.com/paranext/paranext-core/blob/444260d0dded9104f686345d12d53097f0d91f5e/src/shared/models/data-provider-engine.model.ts#L70)

# Network

```
shared/services/network.service.ts
```

[Link to file in Github](https://github.com/paranext/paranext-core/blob/main/src/shared/services/network.service.ts)

The network service handles requests, responses, subscriptions, etc. to the backend. It serves as a connection between extensions. An example of this connection would be an extension using the C# process to access USFM data provider. The parts of this service that are exposed on the PAPI are included in `papiNetworkService`, and listed below.

## `onDidClientConnect`

Event that emits with clientId when a client connects

## `onDidClientDisconnect`

Event that emits with clientId when a client disconnects

## `createNetworkEventEmitterAsync`

Creates an event emitter that works over the network and registers the event centrally with the platform, so the event appears in the live OpenRPC document. Other connections receive the event when it is emitted. Declare your event in the `NetworkEvents` interface (via a `papi-shared-types` augmentation) so the payload type is inferred — no explicit type parameter needed.

```typescript
declare module 'papi-shared-types' {
  export interface NetworkEvents {
    'myExt.somethingHappened': { foo: string };
  }
}

const emitter = await papi.network.createNetworkEventEmitterAsync('myExt.somethingHappened');
emitter.emit({ foo: 'bar' });
```

Each event name has exactly one source — if another process tries to register the same name, the platform rejects the second registration. Pass optional OpenRPC notification documentation as a second argument, including `'x-experimental': true` to mark the event experimental. See [Experimental APIs](Experimental-APIs) for details.

> **Deprecated:** the synchronous `createNetworkEventEmitter` is deprecated as of 8 June 2026. Events created with it are not centrally registered and do not appear in the OpenRPC document. Use `createNetworkEventEmitterAsync` for new code.

## `getNetworkEvent`

Subscribes to a network event by name. The payload type is inferred from the event's declaration in `NetworkEvents` — pass the same name you registered, with no explicit type parameter.

```typescript
papi.network.getNetworkEvent('myExt.somethingHappened')((event) => {
  // event is { foo: string } — inferred from the registry
});
```

> **Deprecated:** the legacy `getNetworkEvent<T>(name)` overload that takes an explicit type parameter is deprecated. Declare the event in `NetworkEvents` and drop the `<T>` to get inference. (If your event name is dynamic — e.g. per-instance data-provider events that include an object id — the explicit-`<T>` overload remains functional; suppress the warning at the call site with a brief comment explaining why a static declaration isn't possible.)

## Multi-source platform events

A small set of platform infrastructure events (network-object lifecycle, shared-store changes) are emitted from every process that hosts the corresponding service. They are declared in `MultiSourceNetworkEvents`, which `NetworkEvents` inherits from, so they show up in IntelliSense alongside extension-declared events. As a subscriber you don't need to know which events are multi-source — `getNetworkEvent` handles both the same way.

The platform owns this list; extensions don't author multi-source events. If you ever find yourself wanting a single name emitted from multiple processes (rare), either give each process its own distinctly-named event (`myExt.fromMain.thing`, `myExt.fromExtHost.thing`) and subscribe to whichever you care about, or open a platform issue describing the use case — the multi-source surface is intentionally small.

# WebView

## Service

```
shared/services/web-view.service.ts
```

[Link to file in GitHub](https://github.com/paranext/paranext-core/blob/main/src/shared/services/web-view.service.ts)

Handles registering WebView providers and serving WebViews around the papi. The parts of this service that are exposed on the PAPI are included in `PapiWebViewService`, and listed below.

### onDidAddWebView

Event that emits with WebView info when a WebView is added

### openWebView

Creates a new WebView or gets an existing one depending on if you request an existing one and if the WebView provider decides to give that existing one to you.

```typescript
openWebView(webViewType, layout, options): Promise<WebViewId | undefined>
```

- **`layout`** — where to put the new WebView. Defaults to adding it as a tab. One of:
  - `{ type: 'tab' }` — a tab in the current dock layout (default)
  - `{ type: 'panel', direction? }` — a new panel
  - `{ type: 'float', floatSize?, position? }` — a floating tab within the window
  - `{ type: 'replace-tab', targetTabId }` — replaces an existing tab
  - `{ type: 'window' }` — opens the WebView in its own application window, separate from the window the user is currently working in. In Simple mode (single-window by design), this degrades to `{ type: 'tab' }` instead of failing. _(Experimental — unstable, may change or disappear without notice.)_
- **`options.targetWindowId`** — open the WebView in a specific existing application window instead of the window the caller is running in. Applies to `tab`, `panel`, and `float` layouts (not `window`, which always creates a new one, or `replace-tab`, which is already tied to a window via its target tab). Get the current window's id with `papi.window.getWindowId()`. _(Experimental — unstable, may change or disappear without notice.)_

### initialize

This function sets up the `WebViewService`.

## Provider Service

```
shared/services/web-view-provider.service.ts
```

[Link to file in GitHub](https://github.com/paranext/paranext-core/blob/main/src/shared/services/web-view-provider.service.ts)

Service that handles WebView-related operations. The parts of this service that are exposed on the PAPI are included in `PapiWebViewProviderService`, and listed below.

### register

Register a WebView provider to serve WebViews for a specified type of WebViews
