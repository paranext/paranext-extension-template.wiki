
In this section, you will learn more about specific parts of the extension and how they interact with each other.


# Extension File Structure 


```
/paranext-extension-template
  /public
    /assets
    manifest.json
  /src
    /types
      paranext-extension-template.d.ts
    main.ts
    web-view.tsx
    web-view.scss
  /webpack
  package.json
```

## `/public`

The `public` folder contains static files that are transferred to the build folder (`dist`). Included here are the files that define the extension manifest (described below) and a folder for assets.  


## `/src`


The `src` folder contains source code for the extension. Included here are the main entry file for the extension and the files that define the web view displayed by Platform.Bible, both of which are described below. It also includes a `/types` folder that holds the `.d.ts` type declaration file. 


### Type Declaration Files (*`.d.ts`)

Type declaration files describe the types of a module and only contain type information. In our extensions, this file allows you to declare your extensions API so that the Platform.Bible core and other extensions can interact with it.

## `/webpack`

The `webpack` folder contains all the files to configure web pack for your extension.  

# Extension Manifest

One of the first changes to be made to the extension template are the `manifest.json` and `package.json` files. These files describe the identity of your extension to the Platform.Bible core and NPM. They are similar except the `package.json` has fields that pertain to NPM such as `types` and `scripts`. The `package.json` file is required for Platform.Bible to use your extension appropriately. <!-- Activation Events is a set of declarations that you add in the `activationEvents` field of `manifest.json`. The Activation Events added there specify when the extension becomes activated (see [Activate](#activate) and [Register Commands](#register-commands) for more). --> 


## `Manifest.json`
### Example from extension template
```json
{
 "name": "paranext-extension-template",
 "version": "0.0.1",
 "description": "Extension template for Paranext. Powered by webpack",
 "author": "Paranext",
 "license": "MIT",
 "main": "paranext-extension-template.ts",
}
```
### Definition of fields
#### Name
Name of the extension 
#### Version
Version of the extension
#### Main
The JavaScript file to run in the extension host. Must be specified or null if the extension has no JavaScript to run. The extension template has webpack installed with it. Webpack is configured to take your `main.ts` file and transform it into the appropriately-named final extension file in the `dist` folder. That's the file that the `manifest.json` is pointing to.

## `Package.json`
### Example from extension template
```json
{
  "name": "paranext-extension-template",
  "private": true,
  "version": "0.0.1",
  "main": "paranext-extension-template.js",
  "types": "paranext-extension-template.d.ts",
  "author": "Paranext",
  "license": "MIT",
  "scripts": { ... }
  ...
}
```
### Definition of fields
You can find the definition of `package.json` fields [here](https://docs.npmjs.com/cli/v10/configuring-npm/package-json).


# Extension Entry File

The extension entry file holds the “back-end” of your extension. One of the requirements of building extensions for Platform.Bible is that this file **must** remain named `main.ts`. This file is where you can define your data provider engine. It also exports two important functions: `activate` and `deactivate`. 


## Data Provider Engine

The data provider acts as a mini API for your extension that defines how information flows between the front and back ends. It should implement `IDataProviderEngine` which will allow PAPI to create a data provider that internally uses this engine. The provider layers over this engine and adds functionality such as `subscribe<data_type>` functions that automatically update. For each data type defined, the engine needs a `get<data_type>` and a `set<data_type>`. The `Selector` is the information that is sent with the get or set so that the functions know what information they need to return or set. You have the ability to define the type of selector, two examples include: `*` for everything, or a `number` to get one instance of information using an id.


```typescript
class QuickVerseDataProviderEngine
 extends DataProviderEngine<ExtensionVerseDataTypes>
 implements IDataProviderEngine<ExtensionVerseDataTypes>
{ }
```



### Get

Read the selector and determine what data to return based off of it


### Set

Read the selector to determine what to do with the data provided 


### Ways to Implement Data Provider 


#### Object

It is recommended that you define your data provider engine by an object when you’re first starting out, like in the `hello-someone` (`hello-someone.ts`) internal extension. 

If the engine is defined by an object: 



* You can use intellisense to see which get and set functions you need. `Ctrl + space` lists the methods that are still to be implemented
* The function and parameter types are inferred, so you will not have to specify them.

Some cons to this method are that:



* You must specify all properties and methods in the object type
* It becomes difficult to apply `papi.dataProviders.decorators.ignore` to tell the PAPI to ignore methods
* When using `this.notifyUpdate`, you must include the `WithNotifyUpdate` type and provide a placeholder `notifyUpdate` method


#### Class

Once you have an understanding of the Data Provider api then you may want to try to implement the provider using a class, like in the `quick-verse` internal extension and `paranext-extension-template-hello-world`. 

If the engine is defined by a class you can: 



* Freely add properties and methods without specifying them in an extra type
* Use private methods
    * These are automatically ignored by PAPI, but you must prefix them with `#`.
* Use `@papi.dataProvider.decorators.ignore` to tell PAPI to ignore certain methods
* Extend `DataProviderEngine`
    * This will enable TypeScript to understand `this.notifyUpdate` without specifying a `notifyUpdate` function
* Easily create multiple data providers from the same engine 
    * This is useful in cases where you may have two independent sets of data.

Though there are some cons to this method as well, two are: 



* Intellisense does not tell you all of the set and get methods you need to provide, it will only show an error if you do not have the right methods.
* You must specify parameters and return types because they are not inferred.


## Activate

`activate` is executed when the application is started. An object of type `ExecutionActivationContext` is passed into `activate` from core for each extension during initialization. The object contains a name, `executionToken`, and list of the extension's registrations. Inside of `activate` is where you:


### Create and Register your Data Engine

When you create and register your data engine, you must use a specific id. This will be used by the front end when it accesses the engine. You can create and register the data engine from the provider class you initialized. 


```typescript
// Example of web view using the data engine with an id

const engine = new QuickVerseDataProviderEngine(warning.trim());

const quickVerseDataProviderPromise = papi.dataProvider.registerEngine<ExtensionVerseDataTypes>(
    'paranextExtensionTemplate.quickVerse',
    engine,
  );
```



### Register Web Views

Web views can be HTML or React, the `paranext-extension-template-hello-world` shows you how to do both. 

You can import your `<>.web-view.ejs/tsx` file into the entry file. All web view related imports into the main file need to have `?inline` as the suffix, see the `paranext-extension-template` `README.md` [Special Imports section](https://github.com/paranext/paranext-extension-template/blob/main/README.md#special-imports) for more information on this.


```typescript
import extensionTemplateReact from "./extension-template.web-view?inline";
import extensionTemplateReactStyles from "./extension-template.web-view.scss?inline";
```


Outside of `activate` is where you create your web view type and provider. The example is a simple provider that contains a `getWebView()` and provides the React web views when the PAPI requests them.


```typescript
const reactWebViewType = "paranext-extension-template.react";

/**
* Simple web view provider that provides React web views when 
papi requests them
*/
const reactWebViewProvider: IWebViewProvider = {
  async getWebView(savedWebView: SavedWebViewDefinition): Promise<WebViewDefinition | undefined> {
    if (savedWebView.webViewType !== reactWebViewType)
      throw new Error(
        `${reactWebViewType} provider received request to provide a ${savedWebView.webViewType} web view`,
      );
    return {
      ...savedWebView,
      title: 'Extension Template Hello World React',
      content: extensionTemplateReact,
      styles: extensionTemplateReactStyles,
    };
  },
};
```


Inside of `activate` you register and call the provider to load the webviews. The code below creates the webviews or gets an existing webview if one already exists. In the second line, we are using `existingId: "?"`  to indicate that we do not want to create a new webview if one already exists. The webview that already exists could have been created by anyone anywhere; it just has to match `webViewType`. See `paranext-core`'s `hello-someone.ts` for an example of keeping an existing webview that was specifically created by `paranext-core`'s `hello-someone`. 


```typescript
const reactWebViewProviderPromise = papi.webViewProviders.register(
    reactWebViewType,
    reactWebViewProvider,
  );

papi.webViews.getWebView(reactWebViewType, undefined, { existingId: '?' });
```



### Register Commands

Commands are exposed functions that can be used in other places. You are not required to register commands, but they can be useful tools. When you register a command it essentially binds the id you set to a handler function in your extension. Whenever your command id is executed, the handler function will be invoked.


#### Built-in Commands

There are two built-in commands that are registered when the `CommandService` is initialized:


##### addThree(a: number, b: number, c: number) { }

- Accepts three numbers and returns the three numbers added together.


##### squareAndConcat(a: number, b: string) { }

- Accepts a number and a string and returns the number squared and concat it to the front of the string.


### Handle Cleanup

At the end of `activate`() we need to perform some cleanup actions. In all of the sample extensions currently, we add all of the resources to the context object that is passed in. Subscribing is essentially adding an event listener. Then, unsubscribing is removing the event listener. Adding the resources to the context object will allow them to be unsubscribed. The code excerpt below is from `paranext-extension-template-hello-world` `main.ts` `activate`(). We need to resolve the promises, as to not hold up the rest of the activation.


```typescript
context.registrations.add(
  await quickVerseDataProviderPromise,
  await htmlWebViewProviderPromise,    
  await reactWebViewProviderPromise,
  await reactWebViewProvider2Promise,
  onDoStuffEmitter,
  await doStuffCommandPromise
);

logger.info('Extension template is finished activating!');
```



## Deactivate 

`deactivate` is optional, but allows you to perform cleanup actions before the extension is deactivated or Platform.Bible is shutting down (e.g. saving files). In the `paranext-extension-template-hello-world`, `deactivate` produces a `logger` message that the template is deactivating.


# Frontend Webview File 

Your frontend can be HTML or React. The following sections will mainly talk about TypeScript/React.


## Define and use hooks

There are a number of React hooks exposed on the papi. You can utilize them inside of your React web view. The excerpt below is from `paranext-extension-template-hello-world` `extension-template.web-view.tsx`. You can see what hooks are exposed and read more about them in [PAPI Docs](PAPI#hooks). 



1. Import PAPI

    PAPI hooks are only available through `papi-frontend`. 


    ```typescript
    import papi from "papi-frontend";
    ```


2. Define hooks

    You can initialize any PAPI hooks that you want to use in your web view in the PAPI react hooks object. 


    ```typescript
    const {
       react: {
          hooks: { useData, useDataProvider, ... },
       },
       logger, 
    } = papi
    ```


3. Use hooks 

    The `useDataProvider` hook gets a data provider with a specified provider name. The `useData` hook is a special React hook that subscribes to run a callback on a data provider’s data with a specified selector on any type of data that the data provider serves. In this case we are subscribing to a verse. To read more about these hooks see the [PAPI Docs](PAPI#hooks).


    ```typescript
    const extensionVerseDataProvider = useDataProvider<ExtensionVerseDataProvider>(
    'paranextExtensionTemplate.quickVerse',
    );

    const [latestExtensionVerseText] = useData.Verse<ExtensionVerseDataTypes, 'Verse'>(
    extensionVerseDataProvider,
    'latest',
    'Loading latest Scripture text from extension template...',
    );
    ```


## Web view component

`globalThis` refers to `shared/global-this.model.ts` which exports variables defined in a global scope. One of the variables, `webViewComponent` is a function that each React webview extension must provide for Platform.Bible to display it. Inside of this function is where you will define any local hooks and PAPI components you want to use, and you return the HTML that will show up in your webview. The code excerpts below are from `paranext-extension-template-hello-world` `extension-template.web-view.tsx`.


```typescript
globalThis.webViewComponent = function () { ... }
```



### Import and Use PAPI Components

You can see more information about the PAPI components in [PAPI Docs](PAPI#components). 

To import any PAPI components use this format:


```typescript
import { Component1-Name-Here, 
         Component2-Name-Here, 
         ..., 
} from "papi-components";
```


See the next section to see how to use the Button component. 


### Return HTML

From the `webViewComponent` function you return the HTML that you want to appear in the Platform.Bible web view. The `<div>` with `className` that equals “title” shows up in the title bar of the web view. You can also see one use case for a PAPI button. This button declares an `onClick` method that sends a command, counts clicks, and prints a `logger` message in the log console. 


```typescript
... 
return (
    <>
      <div className="title">
        Extension Template Hello World <span className="framework">React</span>
      </div>
      <div>{latestExtensionVerseText}</div>
      <div>{latestQuickVerseText}</div>
      <div>
        <Button
          onClick={async () => {
            const start = performance.now();
            const result = await papi.commands.sendCommand(
              'extensionTemplateHelloWorld.doStuff',
              'Extension Template Hello World React Component',
            );
            setClicks(clicks + 1);
            logger.info(
              `command:extensionTemplateHelloWorld.doStuff '${result.response}' took ${
                performance.now() - start
              } ms`,
            );
          }}
        >
          Hi {clicks}
        </Button>
      </div>
    </>
  );
```