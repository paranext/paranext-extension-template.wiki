## Introduction

This template is designed to help you create Platform.Bible extensions. This page explains the template's contents and guides you through developing a fully functional "Hello World" extension based on it.

## Template Contents

The `paranext-extension-template` includes only the essential components needed to run an extension. This section describes these minimal parts. For a full breakdown of an extension's structure, see [Extension Anatomy](Extension-Anatomy).

The main directories are:

### /src

`/src` contains the [main entry file](Extension-Anatomy#extension-entry-file) and a directory for types that contains the [.d.ts file](Extension-Anatomy#type-declaration-files-dts) for your extension.

Inside `main.ts` the PAPI backend service is imported, and from it, the logger service to output logs to the console. Each extension must contain a main entry file with `activate()` and `deactivate()` functions. In this template, these functions simply log a message to the console.

The types file declares a module that can be populated with type declarations describing the APIs your extension provides to PAPI.

### /webpack

The `/webpack` directory contains the Webpack configuration files. The only modifications required in this directory are in `webpack.config.main.ts`, which is described in the next section.

## Prerequisites - getting your environment set up

Before you begin to follow the steps to create a "Hello World" extension, if you have not already done so, do the following:

1. Follow the [`To install`](https://github.com/paranext/paranext-extension-template#to-install) instructions to set up an environment in which you will be able to build and run this Hello World extension inside Platform.Bible.	

2. Navigate to the [paranext-extension-template repo](https://github.com/paranext/paranext-extension-template).

3. Select the “Use this template” option. It will ask you to create a new repo for your extension.

4. Clone your extension repo into the same parent directory as paranext-core. (This means you will not have to reconfigure paths to paranext-core.)

5. If you want to keep your "Hello World" extension updated as Platform.Bible evolves, follow the one-time setup instructions—including fetching from the template and performing an initial merge—in [To update this extension from the template](https://github.com/paranext/paranext-extension-template#to-update-this-extension-from-the-template) to enable your extension to receive updates from the template. If this is just a throwaway exercise, you can skip this step—but since it's quick and easy, it's best to set it up if you're unsure.

## Creating a "Hello World" Extension

In this section, we will guide you through the steps to transform this extension template into a "Hello World" extension.

### Details

The first step in customizing the template is to replace instances of `paranext-extension-template` with your extension's details. Below is a list of all the files that need to be edited.

Most of these changes can be made using a **search and replace** operation, except for the [extension manifest](Extension-Anatomy#extension-manifest) files (`package.json` and `manifest.json`), which require manual edits, as well as the types file name.

#### Files to be edited:

- `README.md`
- `package-lock.json`
- `package.json`
- `public/manifest.json`
- `src/types/paranext-extension-template.d.ts` (the file name and contents)
- `src/main.ts` (see details in the [Webview provider](#webviewProviderHeading) section below)

##### Search and replace:

- **Search for:** paranext-extension-template
  **Replace with:** hello-world
  **Exclude:** `tailwind.css` and the `README.md` file (as well as all the things excluded with the `Use Exclude Settings and Ignore Files` option, which is probably selected by default)
  
##### Manual changes:
- Rename `src/types/paranext-extension-template.d.ts` to `hello-world.d.ts`
   > Also change its name in the line in the `Summary` section of the `README.md` to avoid confusion later.)
- Edit `package.json` and `public/manifest.json` to set the name, publisher, author, etc.
   > The name in `public/manifest.json` should be helloWorld.

Finally, save your changes and run `npm start` to ensure that Platform.Bible still opens as expected and does not choke on the new extension. (Since the extension doesn't really do anything much yet, just search in terminal for the message: `Extension template is activating!` to confirm that it loaded properly.)

### Web Views

The next step is to add a [webview](Extension-Anatomy#frontend-webview-file) to see the extension inside of Platform.Bible. In order to add a webview, you will need:
- The content to display in the webview.
- Any styles needed to display the content properly.
- A webview provider.
- Code inside of the `activate()` function to register, get, and resolve the webview.

#### Webview content

##### React Webview
To create the React webview, create a new file `src/web-views/hello-world.web-view.tsx`. In it, assign [`globalThis.webViewComponent`](Extension-Anatomy#web-view-component) to your function component that returns the JSX that you want to show up in your extension. The code below has a simple `div` containing some text and a simple `<Button>` from the [`platform-bible-react` library](Extension-Anatomy#import-and-use-platform-bible-react-components).

```typescript
import { Button } from "platform-bible-react";

globalThis.webViewComponent = function helloWorld() {
	return (
		<>
			<div className="title">
				Hello World <span className="framework">React</span>
			</div>
			<Button>Our first button</Button>
		</>
	);
};
```

##### HTML Webview

You can also create an HTML webview. Create a new file `src/web-views/hello-world-html.web-view.html`.

```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      .title {
        color: blue;
        font-size: 20px;
        margin-bottom: 10px;
      }
    </style>
  </head>
  <body>
    <div class="title">Hello World HTML Webview</div>
    <button id="hello-button">Click Me</button>
    <div id="output"></div>

    <script>
      document.getElementById("hello-button").addEventListener("click", function () {
        document.getElementById("output").textContent = "Hello from the Webview!";
      });
    </script>
  </body>
</html>

```

#### Webview styles

Create a new file `src/web-views/hello-world.web-view.css` (or .scss). The code below applies to the `<div>` in our React web view.

```scss
.title {
	color: blue;

	.framework {
		font-weight: 900;
	}
}
```

#### <a name="webviewProviderHeading"></a>Webview provider

In this section and the following one, you will fill out the contents of `src/main.ts`. This tutorial will walk through creating a React WebView provider only. Note that you can also create an HTML WebView provider; the only thing that changes between these is the `webViewType` constant on the `WebViewDefinition`.

First, import the web view definition types from `papi/core`. Next, declare an instance of the `IWebViewProvider` interface; inside of it we will declare a `getWebView()` function that accepts a `SavedWebViewDefinition` containing the WebView ID that Platform.Bible created for our WebView and returns a `WebViewDefinition` object which is the `SavedWebViewDefinition` along with our WebView's function component and styles.

```typescript
import type {
	IWebViewProvider,
	SavedWebViewDefinition,
	WebViewDefinition,
} from '@papi/core';
import helloWorld from './web-views/hello-world.web-view?inline';
import helloWorldReactStyles from "./hello-world.hello-world.css?inline";

const reactWebViewType = "helloWorld.react";

/**
 * Simple web view provider that provides React web views when papi requests them
 */
const reactWebViewProvider: IWebViewProvider = {
	async getWebView(
		savedWebView: SavedWebViewDefinition
	): Promise<WebViewDefinition | undefined> {
		if (savedWebView.webViewType !== reactWebViewType)
			throw new Error(
				`${reactWebViewType} provider received request to provide a ${savedWebView.webViewType} web view`
			);
		return {
			...savedWebView,
			title: "Hello World React",
			content: helloWorld,
			styles: helloWorldReactStyles,
		};
	},
};
```

#### Register, get, and await

To integrate with the PAPI backend service, you'll need to add two new imports:

- The PAPI backend service itself
- The [`ExecutionActivationContext` object](Extension-Anatomy#extension-activate-function) that is passed to the `activate()` function.
   > The `activate()` function should already be defined in the `src/main.ts` file, but it will require some modifications.

Inside `activate()`, use the PAPI webview provider service to register the provider you’ve just created, specifying the type of webview. Then, use the webview service to either create a new webview or get an existing one. By passing `{ existingId: "?" }`, you indicate that no new webview should be created if one already exists. Finally, append the awaited promises to the list of registrations at the end, ensuring that they don't block the execution of other processes.

```typescript
import papi, { logger } from "papi-backend";
import type {
  ExecutionActivationContext,
  IWebViewProvider,
  SavedWebViewDefinition,
  WebViewDefinition,
} from '@papi/core';

export async function activate(context: ExecutionActivationContext) {
	logger.info("Hello World is activating!");

	const reactWebViewProviderPromise = papi.webViewProviders.register(
		reactWebViewType,
		reactWebViewProvider
	);

	papi.webViews.getWebView(reactWebViewType, undefined, { existingId: "?" });

	context.registrations.add(await reactWebViewProviderPromise);

	logger.info("Hello World is finished activating!");
}
```

`npm start` your extension and you should now see a webview with our basic `<Button>`.

### PAPI Commands and Using Events

Next we can make our basic button do stuff using commands. Let's create a counter that counts the total number of times the user clicks the button on any instance of our WebView. We need to hook up our button to run a command to increment a click counter and hook up an event to announce when our click count changes so all WebViews know about the new click count.

#### Types (.d.ts) file

We need to define the event and command that we want to use to count and save the `<Button>` clicks. First we declare our event inside of the module that was already made for us. `DoStuffEvent` contains a variable `count` to track the number of times the extension runs the command. Inside of `papi-shared-types` we declare a `CommandHandler` so that the PAPI knows about our command and its function type and so other extensions can have access to our command. Our command is going to accept a `string` and return a `string` and `number`.

```typescript
declare module "hello-world" {
	/** Network event that informs subscribers when the command `helloWorld.doStuff` is run */
	export type DoStuffEvent = {
		/** How many times the extension has run the command `helloWorld.doStuff` */
		count: number;
	};
}

declare module "papi-shared-types" {
	export interface CommandHandlers {
		"helloWorld.doStuff": (message: string) => {
			response: string;
			occurrence: number;
		};
	}
}
```

#### Activate commands

In `activate()` we need to declare a network emitter using the network service and the `DoStuffEvent` we declared in the types file. Next we [register the command](Extension-Anatomy#register-commands) with the command service. At the end we need to await the command registration promise, and add all of our resources to the context `registrations` so they will be automatically unregistered when our extension is deactivated.

```typescript
import type { DoStuffEvent } from 'hello-world';

export async function activate(context: ExecutionActivationContext) {
    ...

    // Emitter to tell subscribers how many times we have done stuff
    const onDoStuffEmitter = papi.network.createNetworkEventEmitter<DoStuffEvent>(
        'helloWorld.doStuff',
    );

    let doStuffCount = 0;
    const doStuffCommandPromise = papi.commands.registerCommand(
    'helloWorld.doStuff',
    (message: string) => {
      doStuffCount += 1;
      // Inform subscribers of the update
      onDoStuffEmitter.emit({ count: doStuffCount });

      // Respond to the sender of the command with the news
      return {
        response: `Hello World did stuff ${doStuffCount} times! ${message}`,
        occurrence: doStuffCount,
      };
    },
    );

  context.registrations.add(
    await reactWebViewProviderPromise,
    onDoStuffEmitter,
    await doStuffCommandPromise,
    )
    ...
}
```

#### Using commands in webviews

In our webview file `src/hello-world.web-view.tsx` we need to update the imports. We are going to use the PAPI frontend service, our `DoStuffEvent`, and React hooks from both the React library and PAPI. We can create a state object to hold and manage the amount of `<Button>` clicks. When we click the button, we use `sendCommand()` to send our created command to the backend. We also send a message to the console using the logger service that shows the `response` that comes back from the command and the amount of time (ms) it took to run the command. The `useEvent` hook allows us to add a callback to run when our command handler emits the event we made so that the `clicks` are updated to the latest click `count` whenever we click the button and the command is run.

```typescript
import papi, { logger } from "papi-frontend";
import { useEvent } from "papi-frontend/react";
import type { DoStuffEvent } from "hello-world";
import { useCallback, useState } from "react";

globalThis.webViewComponent = function HelloWorld() {
	const [clicks, setClicks] = useState(0);

	useEvent<DoStuffEvent>(
		"helloWorld.doStuff",
		useCallback(({ count }) => setClicks(count), [])
	);

	return (
		<>
			<div className="title">
				Hello World <span className="framework">React</span>
			</div>
			<Button
				onClick={async () => {
					const start = performance.now();
					const result = await papi.commands.sendCommand(
						"helloWorld.doStuff",
						"Hello World React Component"
					);
					logger.info(
						`command:helloWorld.doStuff '${
							result.response
						}' took ${performance.now() - start} ms`
					);
				}}
			>
				Hi {clicks}
			</Button>
		</>
	);
};
```

`npm start` the extension and you should now see a button that says 'Hi' and displays the number of clicks that is calculated by using our command and event.

### Data provider

Finally, let's add and use a [data provider class](Extension-Anatomy#data-provider-engine) in our extension.

#### Types file

Inside of the types file, declare the types of data the provider will use and share. This data provider has three data types:

- Verse: get a portion of Scripture by its reference. You can also change the Scripture at a reference, but you have to clarify that you are heretical because you really shouldn't change published Scriptures like this.
- Heresy: get or set Scripture freely. It automatically marks the verse as heretical if changed.
- Chapter: get a whole chapter of Scripture by book name and chapter number. (This data is read-only.)

```typescript
// Only showing additions. Command, events, etc. that were already added are not included
declare module "hello-world" {
	import type { DataProviderDataType } from "shared/models/data-provider.model";
	import type IDataProvider from "shared/models/data-provider.interface";

	export type ExtensionVerseSetData =
		| string
		| { text: string; isHeresy: boolean };

	export type ExtensionVerseDataTypes = {
		Verse: DataProviderDataType<
			string,
			string | undefined,
			ExtensionVerseSetData
		>;
		Heresy: DataProviderDataType<string, string | undefined, string>;
		Chapter: DataProviderDataType<
			[book: string, chapter: number],
			string | undefined,
			never
		>;
	};

	export type ExtensionVerseDataProvider =
		IDataProvider<ExtensionVerseDataTypes>;
}

declare module "papi-shared-types" {
	import type { ExtensionVerseDataProvider } from "hello-world";

	export interface DataProviders {
		"helloWorld.quickVerse": ExtensionVerseDataProvider;
	}
}
```

#### Create data provider

In the main entry file, and outside of `activate()`, create your data provider class or object. The data provider class below is an example data provider engine that provides easy access to Scripture from another data provider. There are [pros and cons](Extension-Anatomy#class) to using a class as opposed to an object for a data provider engine. First, update your imports to include the following, including the `DataProviderEngine` in the `papi-backend` import. Create your data provider, declare any variables, and add a constructor.

```typescript
import { VerseRef } from '@sillsdev/scripture';
import { logger, DataProviderEngine } from 'papi-backend'
import type IDataProviderEngine from 'shared/models/data-provider-engine.model';
import type {
  DoStuffEvent,
  ExtensionVerseDataTypes,
  ExtensionVerseSetData,
} from 'hello-world';
import type { UsfmDataProvider } from 'usfm-data-provider';
import type { DataProviderUpdateInstructions } from 'shared/models/data-provider.model';

class QuickVerseDataProviderEngine
  extends DataProviderEngine<ExtensionVerseDataTypes>
  implements IDataProviderEngine<ExtensionVerseDataTypes>
{
  verses: { [scrRef: string]: { text: string; isChanged?: boolean } } = {};

  /** Latest updated verse reference */
  latestVerseRef = 'JHN 11:35';

  usfmDataProviderPromise = papi.dataProviders.get<UsfmDataProvider>('usfm');

  /** Number of times any verse has been modified by a user this session */
  heresyCount = 0;

  /** @param heresyWarning string to prefix heretical data */
  constructor(public heresyWarning: string) {
    // `DataProviderEngine`'s constructor currently does nothing, but TypeScript requires that we
    // call it.
    super();

    this.heresyWarning = this.heresyWarning ?? 'heresyCount =';
  }

  ...
}
```

Now that the data provider is created, you can begin adding functions. The `setInternal()` function is not required; its purpose in this class is to have an internal set method that doesn't send updates, so that the `setVerse()` and `setHeresy()` functions can use it. The ignore decorator- `@papi.dataProviders.decorators.ignore` tells the PAPI to ignore that method. There is also a `getSelector()` function that is preceded with `#` making it a private function that can not be called on the network.

```typescript
  @papi.dataProviders.decorators.ignore
  async setInternal(
    selector: string,
    data: ExtensionVerseSetData,
  ): Promise<DataProviderUpdateInstructions<ExtensionVerseDataTypes>> {
    // Just get notifications of updates with the 'notify' selector. Nothing to change
    if (selector === 'notify') return false;

    // You can't change scripture from just a string. You have to tell us you're a heretic
    if (typeof data === 'string' || data instanceof String) return false;

    // Only heretics change Scripture, so you have to tell us you're a heretic
    if (!data.isHeresy) return false;

    // If there is no change in the verse text, don't update
    if (data.text === this.verses[this.#getSelector(selector)].text) return false;

    // Update the verse text, track the latest change, and send an update
    this.verses[this.#getSelector(selector)] = {
      text: data.text,
      isChanged: true,
    };
    if (selector !== 'latest') this.latestVerseRef = this.#getSelector(selector);
    this.heresyCount += 1;
    // Update all data types, so Verse and Heresy in this case
    return '*';
  }

  #getSelector(selector: string) {
    const selectorL = selector.toLowerCase().trim();
    return selectorL === 'latest' ? this.latestVerseRef : selectorL;
  }
```

#### Getters and setters

For each data type, an engine needs a [`get<data_type>`](Extension-Anatomy#get) and a [`set<data_type>`](Extension-Anatomy#set).

##### Verse get and set

```typescript
  async setVerse(verseRef: string, data: ExtensionVerseSetData) {
    return this.setInternal(verseRef, data);
  }

  getVerse = async (verseRef: string) => {
    // Just get notifications of updates with the 'notify' selector
    if (verseRef === 'notify') return undefined;
    const selector = this.#getSelector(verseRef);

    // Look up the cached data first
    let responseVerse = this.verses[selector];

    // If we don't already have the verse cached, cache it
    if (!responseVerse) {
      // Fetch the verse, cache it, and return it
      try {
        const usfmDataProvider = await this.usfmDataProviderPromise;
        if (!usfmDataProvider) throw Error('Unable to get USFM data provider');
        const verseData = usfmDataProvider.getVerse(new VerseRef(selector));
        responseVerse = { text: (await verseData) ?? `${selector} not found` };
        // Cache the verse text, track the latest cached verse, and send an update
        this.verses[selector] = responseVerse;
        this.latestVerseRef = selector;
        this.notifyUpdate();
      } catch (e) {
        responseVerse = {
          text: `Failed to fetch ${selector} from USFM data provider! Reason: ${e}`,
        };
      }
    }

    if (responseVerse.isChanged) {
      // Remove any previous heresy warning from the beginning of the text so they don't stack
      responseVerse.text = responseVerse.text.replace(/^\[.* \d*\] /, '');
      return `[${this.heresyWarning} ${this.heresyCount}] ${responseVerse.text}`;
    }
    return responseVerse.text;
  };
```

##### Heresy get and set

```typescript
  async setHeresy(verseRef: string, verseText: string) {
    return this.setInternal(verseRef, { text: verseText, isHeresy: true });
  }

  async getHeresy(verseRef: string) {
    return this.getVerse(verseRef);
  }
```

##### Chapter get and set

```typescript
  // Does nothing, so we don't need to use `this`
  // eslint-disable-next-line class-methods-use-this
  async setChapter() {
    // We are not supporting setting chapters now, so don't update anything
    return false;
  }

  async getChapter(chapterInfo: [book: string, chapter: number]) {
    const [book, chapter] = chapterInfo;
    return this.getVerse(`${book} ${chapter}`);
  }
```

#### Activate data provider

Inside of `activate()`, we define an instance of our data provider engine and send it a starter string. Then, using the `dataProviders` service, register the engine with an id. At the end of `activate()`, as to not hold everything else up, await the data provider promise.

```typescript
const engine = new QuickVerseDataProviderEngine("heresyCount =");

const quickVerseDataProviderPromise = papi.dataProviders.registerEngine(
	"helloWorld.quickVerse",
	engine
);

context.registrations.add(await quickVerseDataProviderPromise);
```

#### Use data provider in webview

Update the imports to include the data types and provider from the types declaration file. Update the `papi-frontend/react` import to include the `useData` and `useDataProvider` hooks. Declare a const for the data provider using the `useDataProvider` hook. Next you can declare a variable that will get verse data from the provider using the `useData` hook. You can display the data in a `<div>`.

Note: to get data from a data provider with `useData`, you do not have to use `useDataProvider` unless you want to use the data provider directly. You can simply pass in the data provider ID as the first argument in `useData` instead of passing in the data provider as in this example.

```typescript
import type { DoStuffEvent } from "hello-world";
import { useData, useDataProvider, useEvent } from "papi-frontend/react";
import papi, { logger } from "papi-frontend";

const extensionVerseDataProvider = useDataProvider(
	"helloWorld.quickVerse"
);

const [latestExtensionVerseText] =
	useData<"helloWorld.quickVerse">(
		extensionVerseDataProvider
	).Verse("latest", "Loading latest Scripture text from Hello World...");

return (
	<>
		<div className="title">
			Hello World <span className="framework">React</span>
		</div>
		<div>{latestExtensionVerseText}</div>
	</>
);
```

`npm start` and now we are collecting and displaying data from a provider in the webview.

## Further Reading
* [[Debugging Your Extension in the Production Application]]