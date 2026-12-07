# GameStore.Frontend

A learning project built while following **Julio Casal**'s Blazor course on YouTube.

📺 Course video: [Blazor Full Course For Beginners — Julio Casal](https://www.youtube.com/watch?v=RBVIclt4sOo&list=PLeD0-5Hw0ZJ8U7NmCqObexO-mnuts2vi1&index=4)

## About

This repository contains the **frontend** of the GameStore app: a simple **Blazor** web application with **server-side rendering**, built step by step alongside the video.

It's the client for the **GameStore.Api** REST API, built in the [ASP.NET Core with .NET 8](https://www.youtube.com/watch?v=AhAxLiGC7Pc&list=PLeD0-5Hw0ZJ8U7NmCqObexO-mnuts2vi1) course, in its own repository: [GameStore](https://github.com/SamuelGaitkoski/GameStore).

## Getting the project

The frontend isn't coded from scratch as part of the ASP.NET Core course: it's the source code of the **Blazor Full Course For Beginners** video (`blazor-full-course-source-code.zip`), which builds this exact app. It's used as is, and the only change is the **backend URL** (see below).

## Project structure

```
GameStore.Frontend/                  (repository root, the Blazor project)
├── GameStore.sln                    Solution file
├── GameStore.Frontend.csproj        Project file (net8.0, Sdk.Web)
├── .vscode/
│   ├── settings.json                Default solution for the C# Dev Kit
│   └── launch.json                  F5 debug configurations (http / https)
├── Program.cs                       Host setup, services, HTTP pipeline
├── appsettings.json                 Configuration, including the API URL
├── appsettings.Development.json
├── Properties/
│   └── launchSettings.json          Launch profiles (http: localhost:5002)
├── Clients/
│   ├── GamesClient.cs               Calls the /games endpoints
│   └── GenresClient.cs              Calls the /genres endpoint
├── Models/
│   ├── GameSummary.cs               A game in the list (genre as a name)
│   ├── GameDetails.cs               One game to create/edit (genre id)
│   └── Genre.cs                     A genre (id + name)
├── Converters/
│   └── StringConverter.cs           Reads a JSON number into a string
├── Components/
│   ├── App.razor                    Root HTML document
│   ├── Routes.razor                 Router
│   ├── _Imports.razor               Shared @using directives
│   ├── Layout/
│   │   ├── MainLayout.razor         Page layout (nav bar + content)
│   │   ├── MainLayout.razor.css
│   │   └── NavMenu.razor            Top navigation bar
│   └── Pages/
│       ├── Home.razor               "/" : game catalog table
│       ├── EditGame.razor           "/editgame" and "/editgame/{id}": create/edit form
│       ├── DeleteGame.razor         Delete confirmation modal
│       └── Error.razor              "/Error" page
└── wwwroot/
    └── app.css                      Global styles
```

## Connecting to the backend

The frontend talks to the **GameStore.Api** REST API over HTTP. Where the API lives is configured in `appsettings.json`, in the **`GameStoreApiUrl`** setting:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "GameStoreApiUrl":"http://localhost:5277",
  "AllowedHosts": "*"
}
```

This is the URL of the API's `http` launch profile (in the API's `launchSettings.json`). The downloaded code had `http://localhost:5274`, the port of the API in the video; here the API runs on **5277**, so that's the value used.

`Program.cs` reads the setting through the **configuration system**, and fails at startup if it's missing:

```csharp
var gameStoreApiUrl = builder.Configuration["GameStoreApiUrl"] ??
    throw new Exception("GameStoreApiUrl is not set");
```

## Running the app

1. Start the **API** first (in the `GameStore` repo), so it's listening on `http://localhost:5277`.
2. Start the **frontend**: press **F5** in VS Code (with the `C#: GameStore.Frontend [http]` configuration), or run:

   ```bash
   dotnet run --launch-profile http
   ```

   The project is at the repository root, so the commands run from there. `dotnet run` and `dotnet watch` find the `.csproj` on their own, but `dotnet build` needs the file name, since the root holds both a solution and a project file: `dotnet build GameStore.Frontend.csproj`.

3. Open **`http://localhost:5002`** in the browser. (`launchBrowser` is `false`, so it doesn't open by itself.)

Both apps run at the same time, on different ports: the API on **5277** and the frontend on **5002**.

## The course, step by step

Notes from the [Blazor Full Course For Beginners](https://www.youtube.com/watch?v=RBVIclt4sOo&list=PLeD0-5Hw0ZJ8U7NmCqObexO-mnuts2vi1&index=4) video, in the order it covers each topic. The sections after this part ([How it works](#how-it-works)) describe the finished code in this repository.

### What the course builds

The app is the **game catalog** section of a company's video game store. The backend developers already stood up the **REST API** with the standard operations to create, list, update and delete games (that's the [GameStore](https://github.com/SamuelGaitkoski/GameStore) API). The job of the **frontend developer** is to build a **web UI** where **administrators** can manage the information about all the games offered by the store.

The course builds this frontend **from scratch** with **Blazor** and **C#**, covering:

1. What Blazor is, and how to create, run and debug a Blazor app.
2. **Razor syntax**, to combine HTML with C# and render a list of items, styled with **Bootstrap**.
3. Creating **Razor components** to improve the layout.
4. **Forms and bindings** to capture data from the user, with **client-side validation**.
5. **Dependency injection**: using built-in Blazor services in components, and reusing object instances across components.
6. **Routing and navigation**, and **component parameters**.
7. **Interactivity**: a dialog that reacts to user events in real time.
8. The **configuration system** and the **asynchronous programming model**, to send requests to the backend API with an **`HttpClient`**.
9. **Stream rendering** and **enhanced navigation** for forms, to keep the experience responsive even with a slow backend.

#### Prerequisites

- Basic knowledge of **C#**, Java or a similar object-oriented language.
- The essentials of web development: **HTML** and **CSS**.
- Software: the **.NET SDK** (everything needed to build and run .NET apps) and **Visual Studio Code**.

### What is Blazor?

**Blazor** is a modern web framework for building **interactive web UIs** using **HTML, CSS and C#**. Web apps are built with **reusable components** that can run both on the **client** and on the **server**.

#### Building the UI with components

What happens when the browser requests a page from a Blazor app:

1. The user enters or clicks the site URL, and the browser sends a **request** to the server where the Blazor app runs.
2. Blazor loads the **root component**, which defines the **top-level HTML layout** of the page and imports the **Blazor JavaScript runtime** and a few CSS files.
3. The root component finds and loads all the **components** for the requested page, for example a **header**, a **navigation bar** and a **main** component.
4. Each component is developed **individually**, with a combination of HTML, CSS and C#. Components can be **reused** and **nested** inside other components: the main component could itself be a **search box** component plus an **items list** component.
5. Blazor translates the structure of all these components into **standard HTML** and sends it back to the browser, which renders the page.

```
Root component (App)
├── Header
├── Navigation bar
└── Main
    ├── Search box
    └── Items list
```

#### Blazor behaves like a single-page application (SPA)

Say the user clicks a link to the page that **edits an item**:

- In a **standard website**, that request navigates away and **loads an entire new page**.
- In **Blazor**, by default, there's **no navigation to a new page**. Instead, a JavaScript **`fetch`** request is sent to the server. This is done by **`blazor.web.js`**, the key Blazor framework script, which **intercepts** standard HTTP requests in the browser and turns them into `fetch` calls that ask for the HTML of the requested page.
- On the server, Blazor finds the **component that maps to the requested route** and uses it to prepare the updated HTML.
- When `blazor.web.js` receives that HTML, it **patches the DOM** (Document Object Model) of the already loaded page, so **only the pieces of HTML that changed** are rendered.

Since everything happens in a **single page**, with **no page reloads**, a Blazor app works like a **single-page application** that preserves more of the page state, so pages load **faster and more efficiently** than in traditional websites. This feature is called **enhanced navigation**.

### Setting up the development environment

#### Checking the .NET SDK

Open the VS Code terminal (**Terminal > New Terminal**). Shortcuts to toggle it:

| Shortcut | Windows | macOS |
| --- | --- | --- |
| Toggle terminal | `Ctrl+`` ` | `Ctrl+`` ` |
| Toggle panel (terminal) | `Ctrl+J` | `Cmd+J` |

The **.NET CLI**, which comes with the SDK, can verify the installation:

```bash
dotnet --version   # the installed SDK version
dotnet --info      # the version plus everything about the SDKs and runtimes installed
```

If neither command shows an error, the .NET installation is correct.

#### The C# Dev Kit extension

In the **Extensions** view, search for **C# Dev Kit** (by Microsoft) and install it. It adds productivity improvements for C# projects in VS Code: wizards to create projects and C# files, a **Solution Explorer**, a **Test Explorer** to run unit tests, and more.

Installing it also installs:

- The **C#** extension, which provides the actual **C# language support**.
- The **.NET Install Tool**, which provides a version of the .NET runtime or SDK to any other extension that needs it.

That's all that's needed to start doing Blazor development in VS Code. (The **Material Icon Theme** extension, used in the video, only makes the file icons look better and is optional.)

### Creating the Blazor project

#### With the Command Palette

With the C# Dev Kit installed, the **Command Palette** (**View > Command Palette**, or `Ctrl+Shift+P` on Windows / `Cmd+Shift+P` on macOS) has **.NET** commands: typing `.NET` shows options like **New Project**, which lists the templates available on the machine.

The template to use is **Blazor Web App**, the latest and newer way to create Blazor projects (not **Blazor WebAssembly Standalone App**, the previous way). But the Command Palette offers few options when creating the project, so the course uses the **.NET CLI** instead, which is much more powerful.

#### With the .NET CLI

1. Open the folder to work in: **File > Open Folder**, and create a new **`GameStore`** directory (any location works). VS Code opens in the context of that folder, which becomes the **workspace**.
2. Open the terminal: it opens in the context of `GameStore` too.
3. List the available templates (the CLI shows more than the Command Palette):

   ```bash
   dotnet new list
   ```

4. See the options of the Blazor template (Blazor is very flexible, so there are many):

   ```bash
   dotnet new blazor --help
   ```

5. Create the project:

   ```bash
   dotnet new blazor --interactivity None --empty -n GameStore.Frontend
   ```

   - **`--interactivity None`**: no interactivity enabled yet (it's added later in the course).
   - **`--empty`**: only the **minimum set of files**, with no sample pages.
   - **`-n GameStore.Frontend`**: the project name, since it's the **frontend**.

The idea is to start with the **minimal possible Blazor app**, without files and configuration that aren't understood yet, and add things **little by little, like Lego pieces**.

#### File Explorer vs Solution Explorer

Selecting any C# file makes the C# Dev Kit enable the **Solution Explorer**, at the bottom of the Explorer view. There are two views of the files:

- **File Explorer** (top): a **physical** view of every file in the folder, including the **`bin`** and **`obj`** directories produced by the .NET compilation.
- **Solution Explorer** (bottom): a **virtual** view of how the **.NET tooling** sees the application. It shows things like each project's **dependencies**, and right-clicking the project offers **contextual options** to create files or add references between projects.

Some tasks can only be done in one of them, so the course uses the right one for each task.

### The generated files

#### `Program.cs`: the entry point and the host

`Program.cs` is the application's **entry point**, with all the **startup logic**. Its purpose is to set up the **host**, encapsulated in the **`app`** object of type **`WebApplication`**. The host encapsulates all the app's resources: the **HTTP server** implementation, **middleware** components, **logging**, **dependency injection** services, **configuration**, and so on.

The file has two main sections:

**1. Registering services**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRazorComponents();
```

- The **`builder`** is used to **register the services** the app needs, using the **dependency injection** pattern (covered later in the course).
- **`AddRazorComponents()`** is needed so the app knows how to use **Razor components**. Calling `CreateBuilder` also enables other services.

```csharp
var app = builder.Build();
```

- **`Build()`** produces the `WebApplication` instance. It sets up the **web server** (**Kestrel** for an ASP.NET Core app), loads **configuration** from `appsettings.json`, environment variables, command-line arguments and other sources, and sets up **logging** to the console and other providers.

**2. Configuring the HTTP request pipeline**

Everything after `Build()` configures the **HTTP request pipeline**: how each request that comes in is handled. It uses **middleware**: pieces of the app that handle **cross-cutting concerns** for every request.

```csharp
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error", createScopeForErrors: true);
    app.UseHsts();
}

app.UseHttpsRedirection();

app.UseStaticFiles();
app.UseAntiforgery();

app.MapRazorComponents<App>();

app.Run();
```

- **Exception handler** (outside Development, like in production): sets the route the user is sent to when there's an **unexpected error**.
- **`UseHsts`** (**HTTP Strict Transport Security**) and **`UseHttpsRedirection`** work together so the app only works with **HTTPS**. The course doesn't need HTTPS, but the template adds them by default.
- **`UseStaticFiles`** serves **static files**: HTML, CSS, images, JavaScript, things that aren't generated dynamically and are sent to the browser as they are.
- **`UseAntiforgery`** protects the site against **cross-site request forgery** (CSRF) threats. It's needed later, when working with **forms**.
- **`MapRazorComponents<App>()`** discovers all the **Razor components** in the app, and makes **`App`** the **root component**, from which all the other components are found.
- **`app.Run()`** starts the host, so the app is ready to receive requests.

#### `App.razor`: the root component

The `App` component in `Program.cs` is **`Components/App.razor`**. It's the **root component**, which defines the **main layout** of the app. A Blazor app is like a single-page app because there's always **just one page**, and it's this one.

For the most part, it's a **standard HTML page**: the HTML declaration, a `<head>` with metadata, `<base>` and `<link>` elements, and a `<body>`. Two elements are different, because they're **Razor components** too:

- **`<HeadOutlet />`**: other components can use it to **render things into the `<head>`**. For example, when a component declares a **`<PageTitle>`**, the title is rendered where `HeadOutlet` is.
- **`<Routes />`**: the component defined in **`Routes.razor`**. This shows that components can be **nested** one inside another.

#### `Routes.razor`: routing

`Routes` is a very important component found in really any Blazor app: it sets up **routing**, rendering the page that matches the **address requested** in the browser.

```razor
<Router AppAssembly="typeof(Program).Assembly">
    <Found Context="routeData">
        <RouteView RouteData="routeData" DefaultLayout="typeof(Layout.MainLayout)" />
        <FocusOnNavigate RouteData="routeData" Selector="h1" />
    </Found>
</Router>
```

- **`Router`** looks for components in the **assembly** where the app is running.
- **`Found`** is used when the component to render was found. Its context provides the **`routeData`**, with everything about the requested component.
- **`RouteView`** receives that route data and **renders the component dynamically**, inside the **`DefaultLayout`**: the layout component that **wraps** the rendered component, here `MainLayout`.
- **`FocusOnNavigate`** sets the **initial focus** in the rendered component (here, on its `h1`).

#### `MainLayout.razor`: the layout

`Components/Layout/MainLayout.razor`:

```razor
@inherits LayoutComponentBase

@Body
```

- **`@inherits LayoutComponentBase`** makes it a **layout component**: one that can render the content of any other component passed into it.
- **`@Body`** (Razor syntax) is the fragment of HTML rendered inside the layout: the component found by the router, passed through `RouteView`. More things can be added around it (it's empty for now, other than the body).

#### `Home.razor` and `Error.razor`: the pages

The pages are in `Components/Pages`. **`Home.razor`** is the main page:

```razor
@page "/"

<PageTitle>Home</PageTitle>

<h1>Hello, world!</h1>
```

- **`@page "/"`** defines the **route** the page responds to, here the root.
- **`<PageTitle>`** sets the page title, working together with `<HeadOutlet />` in `App.razor` to render it in the `<head>`.

**`Error.razor`** (`@page "/Error"`) renders **unexpected errors**. It works with `Program.cs`: outside Development, the **exception handler middleware** redirects to `/Error`, which maps to this component.

#### `_Imports.razor` and the styles

- **`_Imports.razor`** defines the **common `@using` statements** for the entire app, so namespaces don't have to be imported over and over in each component. It **centralizes** them.
- **`MainLayout.razor.css`**, next to `MainLayout.razor`, holds the **styles for that specific component** (CSS isolation). Any Razor component can have its own `.razor.css` file.
- **`wwwroot/app.css`** defines the **global styles** that apply across all the components. More can be added there, or in each component's own CSS file.

#### `GameStore.Frontend.csproj`: the project file

The **project file** defines what kind of application is being built:

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

</Project>
```

- **`Microsoft.NET.Sdk.Web`**: the **web SDK**, which imports by default the dependencies needed for ASP.NET Core **web projects**.
- **`TargetFramework`** (`net8.0`): which **.NET APIs** are available to the app. With `net7.0`, only APIs up to .NET 7; with `net9.0`, even more. The default is aligned with the installed SDK.
- It's also where the project declares its **dependencies** on other projects or on **NuGet packages**.

#### `appsettings.json` and `appsettings.Development.json`

These files define **configuration** that shouldn't be **hardcoded** in the C# code, like the **logging levels**. `appsettings.json` is used by default; **`appsettings.Development.json`** is used only in the **Development** environment, and **overrides** the values of the first file when running on the development machine.

#### `Properties/launchSettings.json`: launch profiles

Used only for **development**. It defines **profiles**, here **`http`** and **`https`**, each with settings activated when running locally:

- **`launchBrowser`**: whether to open a browser when the project starts.
- **`applicationUrl`**: the **host and port** the app responds to locally, here `http://localhost:5002`. The port is **dynamic**, so each new project likely gets a different one.
- **`environmentVariables`**: environment variables for local runs. **`ASPNETCORE_ENVIRONMENT`** is set to **`Development`**, so the app runs in the **Development environment** locally.

In **production**, this file isn't used, so the environment **defaults to Production**, which changes a bit how the app behaves. The `https` profile is the same, plus an **HTTPS URL**; the course doesn't use HTTPS.

#### `bin`, `obj` and the solution file

- **`obj`**: **intermediate files** generated while preparing the final assembly.
- **`bin`**: where the final **DLL** (assembly) of the app is generated.
- **`.sln`** (solution file): defines how the **Solution Explorer** shows the projects in the solution.

### Building the project

Building turns the **C# source code** into **binaries** the machine can execute: a **DLL**, also known as an **assembly** in .NET. There are three ways in VS Code:

1. **Solution Explorer:** right-click the project name and choose **Build**. The output shows where the DLL was generated: `bin/Debug/net8.0/GameStore.Frontend.dll`, next to copies of `appsettings.json` and `appsettings.Development.json`.
2. **.NET CLI**, from the project directory:

   ```bash
   dotnet build
   ```

   It's faster when little changed since the last build.
3. **Build task:** **Terminal > Run Build Task**, or `Ctrl+Shift+B` (`Cmd+Shift+B` on macOS). VS Code already knows the right build task for a .NET project (`dotnet build`). This is one of the fastest ways.

### Running and debugging

#### Debugging with F5

Press **F5**, choose **C#** as the debugger, and pick the **launch profile** (`http` or `https` from `launchSettings.json`) or the default configuration, which maps to `http`. VS Code **builds** the project, starts the **debugger** and opens the site in the browser, which shows the "Hello, world!" from `Home.razor`.

It's a **debug session**, so the execution can be stopped to inspect variables live:

- Click left of a line number to set a **breakpoint**, for example on `app.Run();` in `Program.cs`, and press F5 again: execution stops there.
- **Hover** over a variable (like `app`) to see its objects live, such as `Configuration`, `Environment` and the endpoints.
- The debug view shows the **locals** (like `builder`), **watches** for specific variables, and the **call stack**.
- The **continue** (play) button resumes execution, and the **stop** button ends the session.

#### Running without debugging

Debugging is **slower** than just running, so for a plain run use the CLI, from the project directory:

```bash
dotnet run
```

It builds the project if needed, starts it, and prints the **host and port**, which can be clicked to open the page. `Ctrl+C` stops it.

#### Removing the HTTPS redirection

`dotnet run` shows a **warning**: the app failed to determine the HTTPS port for redirection. That's because the `http` profile doesn't use HTTPS, and the course keeps using plain HTTP. To get rid of the warning, the **`app.UseHttpsRedirection();`** line is removed from `Program.cs`, so the app no longer tries to redirect to HTTPS.

In production, HTTPS (SSL) is normally handled by an **API gateway** that does **TLS termination**, and the app can keep running on HTTP behind it.

#### Live changes with `dotnet watch` (hot reload)

```bash
dotnet watch
```

`dotnet watch` builds and runs the app, then **watches the files**. When a file changes, it applies the change with **hot reload**, and the browser **refreshes automatically**, without restarting the app. For example, changing `Hello, world!` to `Hello, Blazor!` in `Home.razor`, or the `<PageTitle>` to `Game Store`, shows up in the browser right away.

It's not perfect: bigger changes can't be hot reloaded and need a full **restart**. The course uses it where the changes aren't too complicated.

#### How the components map to the page in the browser

Pressing **F12** opens the browser's **developer tools** (Chrome and Edge), an essential tool for frontend developers. The **Elements** tab shows the page's HTML, and it's almost the same structure as **`App.razor`**: the `html`, the `head` with its `meta` elements and CSS imports, and the `body`. Two places are different:

- Where **`<HeadOutlet />`** was, there's the **`<title>`** from `Home.razor`'s `<PageTitle>` (shown in the browser tab).
- Where **`<Routes />`** was, there's the **content of `Home.razor`**: the `h1` and the welcome text.

What Blazor did for the request to `/`:

1. Start from the root component, **`App.razor`**.
2. Go into **`Routes`**, which says to use **`MainLayout`** as the layout.
3. Find the component that maps to the requested location. For `/`, that's **`Home.razor`** (`@page "/"`).
4. Put its **`PageTitle`** into the **`HeadOutlet`**, in the `<head>`.
5. Use everything else as the **`@Body`** of `MainLayout`, rendered through `RouteView` exactly where **`<Routes />`** is in `App.razor`.

This is a **key mechanism** of Blazor: when browsing to other locations, the whole page doesn't reload. Since it's a single page, only the elements that need to change are updated.

#### Not opening a new browser tab on every run

By default, every **debug session** (F5) and every **`dotnet watch`** opens a **new browser tab**. To work with just one tab, set **`launchBrowser`** to **`false`** in `Properties/launchSettings.json`, in the profile in use (`http`), and in the `https` profile too, to keep them consistent:

```json
"launchBrowser": false,
```

After that, the server starts without opening any browser window.

### The game catalog page

#### The games table

The implementation starts with the page that shows all the games in the catalog: the **home page**, `Components/Pages/Home.razor`. Its title becomes **Game Catalog**, and the `h1` and welcome text are replaced by a standard HTML **table**:

```razor
@page "/"

<PageTitle>Game Catalog</PageTitle>

<table>
    <thead>
        <th>Id</th>
        <th>Name</th>
        <th>Genre</th>
        <th>Price</th>
        <th>Release Date</th>
        <th></th>
    </thead>
    <tbody>
    </tbody>
</table>
```

- One header per **column** to show: id, name, genre, price and release date.
- The last, empty header is for the **actions** the user can take on each row.
- The **`tbody`** is where the rows go, once there's data. Running the app (`dotnet watch`) shows only the headers for now.

#### The `GameSummary` model

The games shown in the catalog are represented by a **model** class. With the **Solution Explorer** (the best way to create folders and files in C# projects), right-click the project, **New Folder** → `Models`, then right-click `Models`, **New File** → **Class** → `GameSummary`. It's called *summary* because it's a **summary view** of a game, for the catalog.

```csharp
namespace GameStore.Frontend.Models;

public class GameSummary
{
    public int Id { get; set; }

    public required string Name { get; set; }

    public required string Genre { get; set; }

    public decimal Price { get; set; }

    public DateOnly ReleaseDate { get; set; }
}
```

- **Namespace:** the template gives `GameStore.Frontend`, but the class lives in the `Models` folder, so it's changed to **`GameStore.Frontend.Models`**, to keep namespaces **consistent with the folders**. The **light bulb** code action **"Change namespace to..."** does it automatically.
- **`required`** on the `string` properties: without it, the compiler **warns** that a non-nullable `string` property has no value. The options are a default value (`string.Empty`), making it nullable (`string?`), or `required`. A game should **always have a name** (and a genre), so they're `required`: any code that creates a `GameSummary` **has to set them**.
- **`decimal`** for the price, since it holds **dollar values**.
- **`DateOnly`** for the release date: only the **date** matters, not the time.

#### C# code in a component: `@code`

Razor components can have a section of **C# code** in the **same file** as the HTML, with an **`@code`** block. Everything inside its braces is standard C#: variables, functions, any C# code needed.

It's used to declare an **in-memory list of games** to render. This is just an **initial version**: later, the games are pulled from the **backend** instead.

```razor
@page "/"
@using Models

...

@code {
    private GameSummary[] games =
    [
        new () {
            Id = 1,
            Name = "Street Fighter II",
            Genre = "Fighting",
            Price = 19.99M,
            ReleaseDate = new DateOnly(1992, 7, 15)
        },
        // two more games...
    ];
}
```

- **`@using Models`** imports the namespace of `GameSummary`. Only `Models` is needed, not the full `GameStore.Frontend.Models`: **`_Imports.razor`** already imports **`GameStore.Frontend`** (and `GameStore.Frontend.Components`), so the root namespace is already understood in every component.
- The **`M`** suffix (`19.99M`) tells the compiler the number is a **`decimal`**, not a `double`.

#### Rendering the rows with Razor syntax

With **Razor syntax**, HTML and C# are combined **on the fly**. Inside the `tbody`, which is plain HTML, the **`@`** symbol switches into **C#**:

```razor
<tbody>
    @foreach (var game in games)
    {
        <tr>
            <td>@game.Id</td>
            <td>@game.Name</td>
            <td>@game.Genre</td>
            <td>@game.Price</td>
            <td>@game.ReleaseDate</td>
            <td></td>
        </tr>
    }
</tbody>
```

- **`@foreach`** is a C# **control structure**, used right from the HTML. It can reference anything declared in the `@code` section, like `games`.
- Inside the loop, it's back to **HTML** (`<tr>`, `<td>`), and **`@game.Id`** is an **implicit Razor expression**: it goes back into C# to output a value.
- The last `<td>` stays empty, for the row **actions** added later.

So the code switches **HTML → C# → HTML → C#** as needed, which makes rendering data very **dynamic**.

When a change is too big for **`dotnet watch`** to apply on the fly, it asks whether to **restart** the app (**Yes / No / Always / Never**). Choosing **Always** makes it restart automatically from then on.

### Styling with Bootstrap

The table works but looks **really ugly**. Razor components can use **CSS** too, but there's no need to write it by hand: **Bootstrap** ([getbootstrap.com](https://getbootstrap.com)), a popular **web UI framework**, styles a site in minutes. The Blazor templates themselves come with Bootstrap, so it's handy to know it.

#### Adding Bootstrap to the app

From the **Quick start** in the Bootstrap docs, two elements are added to **`App.razor`**, the root HTML of the single-page app:

1. The **stylesheet** `<link>`, in the `<head>`, next to the other stylesheets:

   ```html
   <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="..." crossorigin="anonymous">
   ```

2. The **JavaScript** bundle, in the `<body>`, right under the `blazor.web.js` script, since Bootstrap has **dynamic behaviors** activated via JavaScript:

   ```html
   <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js" integrity="..." crossorigin="anonymous"></script>
   ```

Bootstrap is **versioned** (the course uses **5.3.3**). Now every component can use all of Bootstrap's styles and JavaScript functions.

#### Styling the table

The Bootstrap docs list every available style (the **Tables** section covers tables). The course uses:

```razor
<table class="table table-striped table-bordered table-hover">
    <thead class="table-dark">
```

- **`table`**: a Bootstrap table. **`table-striped`**: striped rows. **`table-bordered`**: borders. **`table-hover`**: a small animation when hovering over rows.
- **`table-dark`** on the `thead`: a **dark** (black) header.

The price column (header and cells) gets **`class="text-end"`**, to **align prices to the right**, so they line up even when some are over 100.

#### Formatting the price and spacing the page

- The price is rendered with **`@game.Price.ToString("C2")`**: standard C# formatting, where **`C2`** formats it as **currency** (with the currency symbol and 2 decimals), so it's clearly a price.
- To add **space** between the content and the edges of the browser, **`MainLayout.razor`** (the component that wraps the active component) wraps the body in a Bootstrap **container**:

  ```razor
  <div class="container">
  @Body
  </div>
  ```

### Creating a Razor component: the navbar

Every page should show a **header** on top. In Bootstrap, that's a **navbar** (see the **Navbar** docs). The course uses the simple **"As a heading"** variant: just the site title, **Game Store**, clearly separated from the data, without menu items.

#### The `NavMenu` component

In the **Solution Explorer**, right-click **`Layout`** (the navbar is part of the layout of the whole site), **New File** → **Razor Component** → `NavMenu`:

```razor
<nav class="navbar bg-body-tertiary" data-bs-theme="dark">
  <div class="container">
    <span class="navbar-brand mb-0 h1">Game Store</span>
  </div>
</nav>
```

- The markup is copied from the Bootstrap docs, with three changes: **`data-bs-theme="dark"`** for a **dark theme**, **`container`** instead of `container-fluid` (which doesn't render well in this site), and the title **Game Store**.
- Unlike `Home.razor`, it has **no `@page` directive**, so it's a **non-routable component**: it can't be navigated to, but it can be **reused** and **nested** in other components.

#### Using it in the layout

To reuse a component, declare it like an HTML element. In **`MainLayout.razor`**:

```razor
@inherits LayoutComponentBase

<NavMenu/>
<div class="container">
@Body
</div>
```

Since it's part of the **main layout**, the navbar shows on **every page**, with nothing else to do.

To leave some space between the navbar and the table, the table gets the Bootstrap class **`mt-3`** (**margin top**, 3 units from the element above). A bigger or smaller number gives more or less space.

### Moving the data into a client class (`GamesClient`)

To **separate** the code that renders `Home` from the **data**, and to keep the file from getting too big, the games move into a new C# class that works as a **client** for the `Home` component.

In the **Solution Explorer**: **New Folder** → `Clients`, then **New File** → **Class** → `GamesClient`, with its namespace fixed to **`GameStore.Frontend.Clients`** (light bulb). The games array moves from `Home.razor` into it:

```csharp
using GameStore.Frontend.Models;

namespace GameStore.Frontend.Clients;

public class GamesClient
{
    private readonly List<GameSummary> games =
    [
        new () { Id = 1, Name = "Street Fighter II", Genre = "Fighting", Price = 19.99M, ReleaseDate = new DateOnly(1992, 7, 15) },
        // ...
    ];

    public GameSummary[] GetGames() => [.. games];
}
```

- **`Ctrl+.`** (`Cmd+.` on macOS) opens the **code actions** without clicking the light bulb, for example to add the missing **`using GameStore.Frontend.Models;`**.
- It's a **`List<GameSummary>`** instead of an array, because this class will **change** the collection dynamically (adding and removing games), which is more complicated with an array.
- The list is **private**: callers don't get **direct access** to it. Instead, a public method, **`GetGames()`**, provides **curated access**, returning a **`GameSummary[]`** (an array works fine for `Home`).
- The code actions suggest two improvements:
  - A **collection expression** (`[.. games]`) to turn the list into an array.
  - **`readonly`** on the field, since the list is never **reassigned**: games are added to and removed from it, but the list itself is never destroyed and rebuilt. `readonly` prevents replacing the `games` object, not changing its contents.

#### Using `GamesClient` in `Home`: the `OnInitialized` lifecycle method

`Home.razor` declares an instance of the client in its `@code` section, as a **standard variable** for now (there are other ways to do this, covered later), and imports its namespace with **`@using Clients`**:

```razor
@code {
    private GamesClient client = new();
    private GameSummary[]? games;

    protected override void OnInitialized()
    {
        games = client.GetGames();
    }
}
```

- The array no longer lives in `Home`, so **`games`** is just declared. It's **nullable** (`GameSummary[]?`), since it's expected to be **`null`** when the component is first created.
- It's populated in a **lifecycle method**. Every Blazor component goes through a series of **lifecycle events** (see **ASP.NET Core Razor component lifecycle** in the Blazor docs): the component is **created**, **`SetParametersAsync`** sets its **parameters** (if any), then **`OnInitialized`** / **`OnInitializedAsync`** run, and later the **render** events.
- **`OnInitialized`** is overridden (not the async version yet, since asynchronous programming comes later). It's guaranteed to run **after the component has received its parameters**, so it's the right time to populate the games.

#### Handling `null`: the loading state

Since `games` is nullable, the compiler **warns** about the `@foreach (var game in games)`: if `games` were `null`, it would fail. A **conditional** with Razor syntax prevents that, and shows a **loading** status to the user meanwhile:

```razor
@if (games is null)
{
    <p><em>Loading...</em></p>
}
else
{
    <table class="table table-striped table-bordered table-hover mt-3">
        ...
    </table>
}
```

- The table is only rendered when `games` has an instance, so the **warning goes away**.
- Locally, the "Loading..." can't be seen yet, because the data is created **right away**. It becomes much more interesting once the data comes from the **backend**.

### Creating new games

#### The `EditGame` page

A new Razor component, used both for **creating** new games and, later, for **editing** existing ones. In the **Solution Explorer**, right-click **`Pages`** → **New File** → **Razor Component** → `EditGame`:

```razor
@page "/editgame"

<PageTitle>New Game</PageTitle>
<h3>New Game</h3>
```

- It must be a **routable** component, so users can reach it: the **`@page "/editgame"`** directive tells Blazor the route that renders it.
- **`<PageTitle>`** and the **`h3`** say **New Game** for now. Later they change **dynamically** to show either "New Game" or "Edit" depending on what the user wants to do.

#### The `GameDetails` model

The form needs a **model** to bind to. `GameSummary` is very similar, but with one key difference: the user picks the genre from a **dropdown list**, so the form captures the **genre id**, not the genre name. So there's a new model, **`GameDetails`**, created by **copying and pasting** `GameSummary` in the File Explorer:

```csharp
public class GameDetails
{
    public int Id { get; set; }

    public required string Name { get; set; }

    public string? GenreId { get; set; }

    public decimal Price { get; set; }

    public DateOnly ReleaseDate { get; set; }
}
```

- **`GenreId`** replaces `Genre`. It's **not `required`**: it doesn't need a value all the time.
- It's a **`string?`**, even though the genre id is a number. An `int` would cause problems with the **initial value** of the dropdown, which is **empty**: an `int` can only be a number (`0`), which doesn't map well to the dropdown. A **nullable string** can start as `null` (nothing selected), and the string type ties very well into the way values are bound to the **`InputSelect`** component.

In `EditGame.razor`, the `@code` section creates the instance of `GameDetails` the form binds to (with **`@using Models`** at the top):

```razor
@code {
    private GameDetails game { get; set; } = new()
    {
        Name = string.Empty,
        ReleaseDate = DateOnly.FromDateTime(DateTime.UtcNow)
    };
}
```

- **`Name`** is `required`, so just `new()` isn't enough: the compiler says the property must contain a non-null value. It starts as **`string.Empty`**.
- **`ReleaseDate`** starts with **today's date**, instead of a random date.

#### The form: `EditForm` and the input components

The starting point is a simple form from the **Bootstrap docs** (**Forms** overview), a standard HTML `<form>` with a `div` per input. In Blazor, there's a much better option than `<form>`: the **`EditForm`** component.

- It's **bound** to the `game` object, so **whatever the user enters is stored directly** in `game`.
- It can perform **validation** on the user's input before the data is sent back to the server.

```razor
<EditForm Model="@game" FormName="editGame">
    <div class="mb-3">
        <label for="name" class="form-label">Name:</label>
        <InputText id="name" @bind-Value="game.Name" class="form-control" />
    </div>
    <div class="mb-3">
        <label for="genre" class="form-label">Genre:</label>
        <InputSelect id="genre" @bind-Value="game.GenreId" class="form-select">
        </InputSelect>
    </div>
    <div class="mb-3">
        <label for="price" class="form-label">Price:</label>
        <InputNumber id="price" @bind-Value="game.Price" class="form-control" />
    </div>
    <div class="mb-3">
        <label for="releaseDate" class="form-label">Release Date:</label>
        <InputDate id="releaseDate" @bind-Value="game.ReleaseDate" class="form-control" />
    </div>
</EditForm>
```

- **`Model="@game"`**: the model object bound to the form (Razor syntax pointing to `game`).
- **`FormName="editGame"`**: every Blazor form needs a **name**, because a page can have **multiple forms**, and Blazor must know which one is being posted back to the server.
- Each input sits in a `div` with **`mb-3`** (**margin bottom**), so it isn't tied to the next control.
- The **`label`**'s **`for`** must match the input's **`id`**.
- **`@bind-Value`** tells each input which **property** of `game` it's bound to.
- Blazor's **input components**, one per type of data:
  - **`InputText`**: standard text (the name).
  - **`InputSelect`**: a dropdown (the genre id), with the **`form-select`** class. Its options are filled in later.
  - **`InputNumber`**: a number (the price). The browser even adds controls to move the number up and down.
  - **`InputDate`**: a date (the release date), with a **calendar** to pick from.

The page is reached by going to **`/editgame`** in the browser.

#### Laying out the form with rows and columns

The inputs are too **wide**, going all the way to the right. Bootstrap's **rows** and **columns** fix it:

```razor
<div class="row">
    <div class="col-md-4">
        <EditForm Model="@game" FormName="editGame">
            ...
        </EditForm>
    </div>
</div>
```

- **`row`** is the standard way to lay out rows in Bootstrap.
- Bootstrap has up to **12 columns**, so **`col-md-4`** (a medium column of size 4) uses less than half of the page width. `col-md-6` would use half, and no number would go all the way to the end.

#### The genres dropdown: `Genre` model and `GenresClient`

The genre dropdown needs a model for genres, with an **id** and a **name**: `Models/Genre.cs` (namespace fixed to `GameStore.Frontend.Models`):

```csharp
public class Genre
{
    public int Id { get; set; }

    public required string Name { get; set; }
}
```

And, like `GamesClient`, a client the `EditGame` component can use to get the genres: `Clients/GenresClient.cs`. It starts with an **in-memory** list, and later evolves to pull the genres from the **backend**:

```csharp
public class GenresClient
{
    private readonly Genre[] genres =
    [
        new () { Id = 1, Name = "Fighting" },
        new () { Id = 2, Name = "Roleplaying" },
        new () { Id = 3, Name = "Sports" },
        new () { Id = 4, Name = "Racing" },
        new () { Id = 5, Name = "Kids and Family" }
    ];

    public Genre[] GetGenres() => genres;
}
```

- It's a plain **array** (not a list), since the genres aren't modified: the list is **static** for the dropdown.
- **`GetGenres()`** returns the genres, like `GetGames()` in the games client.

#### Populating the dropdown

In `EditGame.razor`'s `@code` (with **`@using Clients`** at the top):

```razor
@code {
    private GenresClient genresClient = new();
    private Genre[]? genres;

    protected override void OnInitialized()
    {
        genres = genresClient.GetGenres();
    }
}
```

- **`genres`** is **nullable**, like `games` in `Home`, since it's set in a **lifecycle** method, **`OnInitialized`**. It's **`protected override`**, because it overrides the method defined in the **base class**.

The options of the `InputSelect` are generated **dynamically** with Razor syntax:

```razor
<InputSelect id="genre" @bind-Value="game.GenreId" class="form-select">
    <option value="">Select a genre</option>
    @foreach (var genre in genres)
    {
        <option value="@genre.Id">@genre.Name</option>
    }
</InputSelect>
```

- The **first option** is the **initial value**, telling the user to select a genre. Its value is an **empty string**, which binds nicely to the initial **`null`** of `GenreId`.
- One **`option`** per genre: the **value** is the genre's **id** (what the form captures in `game.GenreId`), and the text shown is its **name**.

As in `Home`, the compiler warns that `genres` may be **`null`** the first time the page loads, so the whole form goes inside an **`@if (genres is null)`** that shows **`<p><em>Loading...</em></p>`**, with the form in the **`else`**.

#### Centralizing namespaces in `_Imports.razor`

Both `Home.razor` and `EditGame.razor` declare **`@using Clients`** and **`@using Models`** at the top. Instead of repeating them in every component, they go into **`_Imports.razor`**, the file with the **common imports** for the whole project:

```razor
@using GameStore.Frontend.Clients
@using GameStore.Frontend.Models
```

Any namespace added there is available in **every component**. Blazor then points out that the `@using` directives in each component are **already defined**, so they're removed from `Home.razor` and `EditGame.razor`.

#### Adding games to `GamesClient`

To submit the form's data and add the new game to the list, `GamesClient` needs a **public method**: the list is **private**, so that's the only way a component can add to it.

```csharp
private readonly Genre[] genres = new GenresClient().GetGenres();

public void AddGame(GameDetails game)
{
    ArgumentException.ThrowIfNullOrWhiteSpace(game.GenreId);
    var genre = genres.Single(genre => genre.Id == int.Parse(game.GenreId));

    var gameSummary = new GameSummary
    {
        Id = games.Count + 1,
        Name = game.Name,
        Genre = genre.Name,
        Price = game.Price,
        ReleaseDate = game.ReleaseDate
    };

    games.Add(gameSummary);
}
```

- It receives a **`GameDetails`** (what the edit form uses), but the list holds **`GameSummary`** items, so it's **transformed** into a `GameSummary` first.
- **`Id`**: since it's just an **in-memory list** (a step towards using the backend), the id is simply **`games.Count + 1`**.
- **`Genre`**: `GameSummary` has the genre **name**, but `GameDetails` has the genre **id** the user selected. To turn the id into the name:
  - A second array holds the **genres**, retrieved with a **temporary instance** of `GenresClient` (the list is static for now).
  - **`Single(...)`** finds the genre whose `Id` matches **`int.Parse(game.GenreId)`**.
- **`ArgumentException.ThrowIfNullOrWhiteSpace(game.GenreId)`**: `GenreId` is nullable, and passing `null` to `int.Parse` would be a problem. This single call **throws** if it's null or empty (it should never be), so the next lines only run when `GenreId` has a value, and the compiler warning goes away.
- Finally, **`games.Add(...)`** adds the new summary to the list.

#### Submitting the form

In `EditGame.razor`, a method calls `AddGame` on a `GamesClient` instance, with the **`game`** object the user populated through **binding**:

```razor
<EditForm Model="@game" FormName="editGame" OnSubmit="HandleSubmit">
    ...
    <button type="submit" class="btn btn-primary">Save</button>
</EditForm>

@code {
    [SupplyParameterFromForm]
    private GameDetails game { get; set; } = new() { ... };

    private GamesClient gamesClient = new();

    private void HandleSubmit()
    {
        gamesClient.AddGame(game);
    }
}
```

- **`OnSubmit="HandleSubmit"`** connects the method to the form: whenever the form is **posted back to the server**, `HandleSubmit` runs.
- A **`button`** of **`type="submit"`** lets the user submit the form. **`btn btn-primary`** styles it (the Bootstrap docs show many variations of buttons).
- **`[SupplyParameterFromForm]`** on `game`: binding `game` as the form's model isn't enough for Blazor to know how the data **arrives on the server** when the user submits. Since it's posted as a **form**, this attribute tells Blazor that `game` holds the **posted data**, so Blazor **populates** it with everything the user entered. Without it, `game` wouldn't get the posted values.

Debugging it (a breakpoint in `HandleSubmit`, then F5) confirms the flow: after saving "Super Mario Bros. 3" (Kids and Family, $9.99, 1995-02-13), `game` has every value from the form, `AddGame` finds the genre, and the list has a **fourth** game. Nothing else happens in the browser yet, since there's no logic to go back to the home page after saving.

#### A "New Game" button on the home page

`Home.razor` gets a button-styled link to the `EditGame` page:

```razor
<div class="mt-2">
    <a class="btn btn-primary" role="button" href="/editgame">New Game</a>
</div>
```

- **`mt-2`**: some margin from the top of the page.
- A standard HTML **anchor**, styled as a button with **`btn btn-primary`**, with the **`button` role**, and **`href="/editgame"`** pointing to the new page.

With the browser's **developer tools** (F12, **Elements** tab) open, going from Home to New Game and back shows that **only the title and the content of the container change** (they flash): the page isn't **reloaded**. That's a built-in Blazor feature: Blazor **intercepts** the request for a new page, sends a **`fetch`** request to the server to get the HTML of the updated page, and **merges** it into the current page (**enhanced navigation**).

The browser's **Network** tab shows it even more clearly. **Reloading** the home page requests everything: the page itself, the CSS, the JavaScript, the `dotnet watch` browser-refresh script, and more. Clicking **New Game** instead makes **one main request**: a **`fetch`** request to `/editgame`, asking only for the HTML of that component, which is **merged** into the current page. No other files are reloaded. This makes the site behave like a **single-page application**, with fewer reloads, which is even more noticeable once the app is **deployed** on the web.

#### Going back home with `NavigationManager`

Blazor **registers some built-in services** automatically (see **ASP.NET Core Blazor dependency injection** in the docs), because the app uses Razor components (`AddRazorComponents()` in `Program.cs`). Common ones:

- **`HttpClient`**: to talk to **external services**.
- **`IJSRuntime`**: to interact with **JavaScript** in the client.
- **`NavigationManager`**: to **navigate** from one component to another.

`EditGame.razor` uses the **`@inject`** directive to get the `NavigationManager`, and goes back to the home page after saving:

```razor
@inject NavigationManager NavigationManager

...

@code {
    private void HandleSubmit()
    {
        gamesClient.AddGame(game);
        NavigationManager.NavigateTo("/");
    }
}
```

- Just by declaring it with `@inject`, Blazor **makes an instance available at run time**, without constructing it explicitly. (Dependency injection is explained in detail later.)
- **`NavigateTo("/")`** goes to the root, the home page.

A **Cancel** button, next to **Save**, lets the user go back home without saving. It's a simple anchor styled as a **secondary** button, so it looks different from the primary one:

```razor
<a role="button" class="btn btn-secondary" href="/">Cancel</a>
```

If saving shows an **unexpected error** right after adding `@inject`, it's because **`dotnet watch`** hot reload couldn't handle the newly **injected service**. Nothing is wrong with the code: stopping `dotnet watch` (`Ctrl+C`) and starting it again fixes it.

### Dependency injection and service lifetimes

#### The new game doesn't show up

After restarting `dotnet watch`, saving "Super Mario Bros. 3" works and the app goes back to the home page, but the table **still shows only the first three games**. The new game is missing. The cause is related to **dependency injection**, a feature of Blazor and ASP.NET Core the app isn't taking full advantage of yet.

#### What dependency injection is

Take two classes: **`MyService`** uses the **`LogThis`** method of **`MyLogger`** to log messages to a file whenever it does something important. Since `MyService` uses functionality from `MyLogger`, **`MyLogger` is a dependency of `MyService`**.

If `MyService` **creates** the `MyLogger` instance in its constructor, problems show up as soon as `MyLogger` changes, for example when its constructor starts requiring a new **`MyFileWriter`** object (which defines the output file):

- `MyService` is **tightly coupled** to `MyLogger`: whenever `MyLogger` changes, `MyService` has to change too.
- `MyService` has to know how to **construct and configure** `MyLogger` and its own dependencies, like the `MyFileWriter` and its output file.
- `MyService` is **hard to test**: unit tests can't mock or stub `MyLogger`, and an `output.log` file is always created, which slows tests down (assuming they can write files at all).

With **dependency injection**, `MyService` doesn't construct `MyLogger`. It receives it as a **constructor parameter**: `MyLogger` is **injected** into the constructor, and `MyService` just uses it.

So who constructs it? ASP.NET Core provides **`IServiceProvider`**, the **service container**:

1. During **startup** (typically in `Program.cs`), the app **registers** `MyLogger` and its other dependencies with `IServiceProvider`.
2. When an HTTP request arrives and the app needs a `MyService`, the container sees its dependencies, then **resolves**, **constructs** and **injects** them into a new `MyService` instance through its constructor.

The benefits:

- `MyService` isn't affected by **changes** to its dependencies: however often `MyLogger`'s constructor changes, `MyService` stays the same.
- `MyService` doesn't need to know how to **construct or configure** `MyLogger`.
- With **Minimal APIs**, dependencies can also be injected as **parameters** of the endpoints.
- It opens the door to **dependency inversion**.

#### Dependency inversion

The **dependency inversion principle** says code should depend on **abstractions**, not on **concrete implementations**.

Say the app moves to the cloud and `MyService` should send logs to a cloud service with a new **`CloudLogger`** class. Instead of changing `MyService` to use `CloudLogger` directly, `MyService` depends on a new **`ILogger`** interface that provides all the logging functionality it needs, and both `MyLogger` and `CloudLogger` **implement** it. `MyService` then receives an `ILogger` in its constructor.

- Dependencies can be **swapped** (`MyLogger`, `CloudLogger`, or any future logger) **without modifying** the class that uses them. Each logger only has to implement the interface.
- `MyService` is much easier to **test**, since the logger can be **mocked or stubbed**.
- The code is **cleaner**, easier to **modify** and easier to **reuse**.

#### Service lifetimes

When a new request arrives, should `IServiceProvider` create a **new** `MyLogger` or **reuse** the same one? And what about another service in the same request that also depends on `MyLogger`? That's decided by the **service lifetime**, chosen when registering the dependency. There are three:

- **Transient** (**`AddTransient`**): for **lightweight, stateless** services. A **new instance** is created **every time** one is requested from `IServiceProvider`: each request, and each class within a request, gets its own.
- **Scoped** (**`AddScoped`**): for services that keep **state shared** by the classes taking part in **one HTTP request**. Created **once per HTTP request** and reused within it; a new request gets a brand new, unrelated instance.
- **Singleton** (**`AddSingleton`**): for services that are **expensive to create**, or keep state shared by **everything that requests them** for the whole life of the app. Created the **first time** it's requested and **reused** by every class and every request **until the app shuts down**.

### Sharing one `GamesClient` with dependency injection

#### Why each component has its own list

With a breakpoint in `Home`'s `OnInitialized` and another where `EditGame` adds the game, a debugging session (`Ctrl+C` to stop `dotnet watch`, then **F5**) shows what's going on:

- In `EditGame`, `gamesClient` has **three** games, and **four** after `AddGame`.
- Continuing shows a **`NavigationException`**. That's normal: it happens when navigating from one page to another.
- Back in `Home`'s `OnInitialized`, `client` has only **three** games.

`Home.razor` and `EditGame.razor` each **create their own instance** of `GamesClient` (`new()`), so the data added in one component never reaches the other. The fix is to use dependency injection to **reuse the same instance** in both.

#### Injecting and registering `GamesClient`

`Home.razor` **injects** the client with `@inject`, like `NavigationManager` in `EditGame`, instead of creating it:

```razor
@inject GamesClient Client

...

@code {
    private GameSummary[]? games;

    protected override void OnInitialized()
    {
        games = Client.GetGames();
    }
}
```

- A common convention is **PascalCase** for injected objects, hence **`Client`** with a capital C.

`EditGame.razor` does the same, just below `NavigationManager`, and uses it in `HandleSubmit`:

```razor
@inject NavigationManager NavigationManager
@inject GamesClient GamesClient

...

    private void HandleSubmit()
    {
        GamesClient.AddGame(game);
        NavigationManager.NavigateTo("/");
    }
```

Injecting isn't enough: the service also has to be **registered**, so the service container (`IServiceProvider`) knows about it. `NavigationManager` is already registered by `AddRazorComponents()`; `GamesClient` is registered in `Program.cs`:

```csharp
builder.Services.AddSingleton<GamesClient>();
```

- The games are kept **in memory** and should be shared **across the whole app**, so **singleton** is the right lifetime here: **one instance** for the entire life of the application. The lifetime to use always depends on what kind of object is being registered.

Debugging again: in `EditGame`, `GamesClient` has three games and then four, even though the component never created it; it was **registered at startup** and the container provided it. Back in `Home`, `Client` also has **four** games, because it's the **exact same instance**. The new game now shows up in the table. Since it's a singleton, it lives as long as the application does.

#### Injecting and registering `GenresClient`

`EditGame.razor` follows the same pattern for the genres:

```razor
@inject GenresClient GenresClient

...

    protected override void OnInitialized()
    {
        genres = GenresClient.GetGenres();
    }
```

`GamesClient` still creates its own `GenresClient` to find the genre of a new game. `GenresClient` could be injected there too, but it doesn't matter much, since the whole client will soon get its data from the **backend** instead.

After restarting `dotnet watch`, the added game is **gone**: the list only lives **in memory**, so nothing persists it. Opening **New Game** shows an error, because **`GenresClient` isn't registered** yet. It's registered in `Program.cs` like `GamesClient`:

```csharp
builder.Services.AddSingleton<GamesClient>();
builder.Services.AddSingleton<GenresClient>();
```

After restarting `dotnet watch` again (it can get confused when injected services change), the genres show up in the dropdown and new games are saved and listed.

### Validating the form

#### Data annotations on `GameDetails`

Saving the form with no values fails: there's no name, no genre, and other values that make no sense. `HandleSubmit` could check each property by hand, but Blazor has a simpler way: **data annotations**. Each property of the model is **annotated** with the rules that apply to it, and any form bound to the model enforces them.

```csharp
using System.ComponentModel.DataAnnotations;

public class GameDetails
{
    public int Id { get; set; }

    [Required]
    [StringLength(50)]
    public required string Name { get; set; }

    [Required]
    public string? GenreId { get; set; }

    [Range(1, 100)]
    public decimal Price { get; set; }

    public DateOnly ReleaseDate { get; set; }
}
```

- The attributes live in **`System.ComponentModel.DataAnnotations`** (added with `Ctrl+.`).
- **`[Required]`**: the user must enter a **name** and pick a **genre**.
- **`[StringLength(50)]`**: the name can't be longer than **50 characters**.
- **`[Range(1, 100)]`**: no game costs more than **$100**, and there are no free games or negative prices.

#### `OnValidSubmit` and `DataAnnotationsValidator`

The form in `EditGame.razor` needs two changes for the validation to run when the user submits:

```razor
<EditForm Model="@game" FormName="editGame" OnValidSubmit="HandleSubmit">
    <DataAnnotationsValidator />
    ...
</EditForm>
```

- **`OnSubmit`** becomes **`OnValidSubmit`**: `HandleSubmit` is only invoked if **all the data in the form is valid**.
- **`<DataAnnotationsValidator />`** has to be added too. The validation only works with **both** of them.

Clicking **Save** with empty values now highlights the invalid fields in **red**. Entering a valid name and saving again removes the red from that field.

#### Showing what's wrong: `ValidationMessage`

A **`ValidationMessage`** after each input shows a text describing what's wrong with that field. Its **`For`** parameter takes a **lambda expression** with the property it's for:

```razor
<InputText id="name" @bind-Value="game.Name" class="form-control" />
<ValidationMessage For="() => game.Name" />

...
</InputSelect>
<ValidationMessage For="() => game.GenreId" />

...
<InputNumber id="price" @bind-Value="game.Price" class="form-control" />
<ValidationMessage For="() => game.Price" />
```

When `dotnet watch` reports a change it can't hot reload, it asks whether to restart the app; **Always** restarts it automatically from then on.

Saving with empty values now shows the error messages, and none of their text had to be written: it's **inferred from the validation rules** ("The Name field is required.", "The field Price must be between 1 and 100.").

#### A custom error message

"The GenreId field is required." doesn't mean much to the user, who is just picking a **genre**. **`ErrorMessage`** customizes it:

```csharp
[Required(ErrorMessage = "The Genre field is required.")]
public string? GenreId { get; set; }
```

If the new message doesn't show up, `dotnet watch` didn't catch the change: stopping and restarting it fixes it.

#### All the errors in one place: `ValidationSummary`

This form only has four inputs, but a form with 20 or 30 benefits from a **central place** listing everything that's wrong. **`<ValidationSummary />`**, just under the validator, adds it at the top of the form:

```razor
<DataAnnotationsValidator />
<ValidationSummary />
```

Saving now shows the summary at the top besides the message under each field. With valid values ("Super Mario Bros. 3", Kids and Family, $9.99), the game is added: the form is only submitted once **all the data is valid**.

### Editing games

#### Getting one game: `GetGame`

To open the form with the data of an existing game, `GamesClient` gets a method that returns the **`GameDetails`** for a game id:

```csharp
public GameDetails GetGame(int id)
{
    GameSummary? game = games.Find(game => game.Id == id);
    ArgumentNullException.ThrowIfNull(game);

    var genre = genres.Single(genre => string.Equals(
        genre.Name,
        game.Genre,
        StringComparison.OrdinalIgnoreCase));

    return new GameDetails
    {
        Id = game.Id,
        Name = game.Name,
        GenreId = genre.Id.ToString(),
        Price = game.Price,
        ReleaseDate = game.ReleaseDate
    };
}
```

- **`Find`** on the list returns the game whose `Id` matches.
- The found game is a **`GameSummary`**, which has the genre **name**, not the genre id that `GameDetails` needs. So the genre is searched **by name**:
  - **`string.Equals`** with **`StringComparison.OrdinalIgnoreCase`** compares the names **regardless of casing**.
  - `genres` is a plain **array**, so it uses **`Single`** instead of `Find`. There must be exactly one genre with that name; if there isn't, it throws an exception (which should never happen). `First` or `FirstOrDefault` would work too.
- **`Find`** returns a **nullable** `GameSummary?` (the light bulb's **Use explicit type** shows it instead of `var`), so the compiler warns about a possible null reference. **`ArgumentNullException.ThrowIfNull(game)`** throws if it's `null`, and the warning goes away.
- **`GenreId`** is a string, hence **`ToString()`**.

Searching by string isn't great, but this logic goes away once the client talks to the backend. For now it's enough to work on the Razor components.

#### A route with a parameter

The `EditGame` component must know **which game** to display when coming from `Home`. A routable component can have **more than one route**, so `EditGame.razor` gets a second one with the game id:

```razor
@page "/editgame"
@page "/editgame/{id:int}"
```

- **`:int`** is a **route constraint**: the id must be an **integer** (all ids in this app are), so the browser can't send anything else.

The id is captured in a property at the top of the `@code` section:

```csharp
[Parameter]
public int? Id { get; set; }
```

- It's **nullable**: it's `null` when the component is created for a new game, and populated from the route otherwise.
- **`[Parameter]`** makes it a **component parameter**, so Blazor **populates it** with the id from the route when the component is created.

#### Loading the game in `OnParametersSet`

The form now needs an **empty game** for a new game, or a game **populated** with existing data when editing. So `game` is no longer initialized in its declaration:

```csharp
[SupplyParameterFromForm]
private GameDetails? game { get; set; }
```

Instead, it's created in another **lifecycle method**, **`OnParametersSet`**, which runs once the parameters (`Id`) are set:

```csharp
protected override void OnParametersSet()
{
    if (game is not null)
    {
        return;
    }

    if (Id is not null)
    {
        game = GamesClient.GetGame(Id.Value);
    }
    else
    {
        game = new()
        {
            Name = string.Empty,
            ReleaseDate = DateOnly.FromDateTime(DateTime.UtcNow)
        };
    }
}
```

- With an **`Id`**, the game comes from **`GetGame`**; without one, it's a **new** empty game, as before.
- **`if (game is not null) return;`** isn't obvious but is important: `OnParametersSet` runs both when the user **opens** the form and when the user **submits** it, **before** `HandleSubmit`. Without this check, the posted data would be **overwritten** by a fresh or reloaded game. If `game` isn't `null`, it was **posted by the user** (thanks to `[SupplyParameterFromForm]`), so there's nothing to load and the submission continues to `HandleSubmit`.

Since `game` can now be `null`, the compiler warns in a few places:

- In **`HandleSubmit`**, **`ArgumentNullException.ThrowIfNull(game);`** makes sure it never continues with a `null` game.
- In the markup, the **loading** check becomes **`@if (genres is null || game is null)`**.

After restarting the app, **New Game** still shows an empty form, and **`/editgame/1`** loads every detail of the first game (Street Fighter II: genre, price and even release date). **`/editgame/2`** shows the second one.

#### A dynamic title

The form says **"New Game"** even when editing. A `title` variable, set in `OnParametersSet`, fixes it:

```csharp
private string title = string.Empty;

...

    if (Id is not null)
    {
        game = GamesClient.GetGame(Id.Value);
        title = $"Edit {game.Name}";
    }
    else
    {
        game = new() { ... };
        title = "New Game";
    }
```

- **String interpolation** gives titles like "Edit Street Fighter II".

The page title and the heading use it:

```razor
<PageTitle>@title</PageTitle>
<h3>@title</h3>
```

Editing game 1 now says "Edit Street Fighter II", and **New Game** says "New Game" again.

#### Refactoring `GamesClient` into helper methods

Saving an edited game right now **adds a new row** instead of changing the existing one: `GamesClient` needs a method to **update** a game. It will reuse some existing code, so that code is first **extracted** into helper methods.

The genre lookup in `AddGame` goes into a new method with the light bulb's **Extract method**, renamed with **F2** (which also renames every call in the file) and changed to receive just the **id**:

```csharp
private Genre GetGenreById(string? id)
{
    ArgumentException.ThrowIfNullOrWhiteSpace(id);
    return genres.Single(genre => genre.Id == int.Parse(id));
}
```

`AddGame` now calls **`GetGenreById(game.GenreId)`**.

The two lines in `GetGame` that find the game summary go into another helper, the same way:

```csharp
private GameSummary GetGameSummaryById(int id)
{
    GameSummary? game = games.Find(game => game.Id == id);
    ArgumentNullException.ThrowIfNull(game);
    return game;
}
```

- It returns a **non-nullable** `GameSummary`, thanks to the null check.
- Private helper methods go **at the end** of the class: a good convention, since what matters most are the **public** methods at the top.

#### Updating a game: `UpdateGame`

With the helpers in place, `GamesClient` gets the method to update an existing game:

```csharp
public void UpdateGame(GameDetails updatedGame)
{
    var genre = GetGenreById(updatedGame.GenreId);
    GameSummary existingGame = GetGameSummaryById(updatedGame.Id);

    existingGame.Name = updatedGame.Name;
    existingGame.Genre = genre.Name;
    existingGame.Price = updatedGame.Price;
    existingGame.ReleaseDate = updatedGame.ReleaseDate;
}
```

- It needs the **genre** (for its name) and the **existing `GameSummary`**, then updates each property.

`HandleSubmit` in `EditGame.razor` adds or updates depending on the `Id`:

```csharp
private void HandleSubmit()
{
    ArgumentNullException.ThrowIfNull(game);

    if (Id is null)
    {
        GamesClient.AddGame(game);
    }
    else
    {
        game.Id = Id.Value;
        GamesClient.UpdateGame(game);
    }

    NavigationManager.NavigateTo("/");
}
```

- **`game.Id = Id.Value`**: the posted game **has no id**. The user posts the name, genre, price and release date, but the id isn't anywhere in the form, so it's set **manually** from the route parameter before updating.

After restarting the app (to clear the duplicated row), editing game 1 to "Street Fighter II Turbo" at $9.97 and saving **modifies** the existing row, with no repetition.

#### An edit button with Bootstrap icons

Instead of typing `/editgame/1` in the address bar, each row of the table gets an **edit button** in the last column. To make it look nicer, it uses an **icon**: Bootstrap also provides **Bootstrap Icons**, a long list of icons for different actions.

The **Install** section of the Bootstrap Icons page offers a few ways to add them; the simplest is the **CDN** link, pasted into `App.razor` under the Bootstrap stylesheet:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css">
```

It's just CSS the app can use. In `Home.razor`, the cell prepared for actions gets a `div` with an anchor styled as a button, with the **pencil** icon (found by searching "pencil" on the icons page):

```razor
<td>
    <div>
        <a class="btn btn-primary me-2" role="button" href="@GameUrl(game.Id)">
            <i class="bi bi-pencil"></i>
        </a>
    </div>
</td>
```

- **`me-2`** adds some spacing on the right, for the **delete** button that comes next.
- The **`href`** is **dynamic**: it depends on the game. A function in the `@code` section builds it:

```csharp
private static string GameUrl(int id) => $"/editgame/{id}";
```

- It's **`static`** because it doesn't use any instance variable.
- **`@GameUrl(game.Id)`** switches into C# to call it for each game.

Hovering over a button shows its address at the bottom of the browser, and clicking it opens the right game in the edit form (Final Fantasy XIV, FIFA 23...).

### Deleting games

#### The `DeleteGame` component: a Bootstrap modal

Deleting a game works with one more button in the actions column, which opens a **dialog** asking the user to confirm. The dialog is a new component: **Add New File** → **Razor Component** in `Components/Pages`, named **`DeleteGame`**.

Instead of reinventing the wheel, it uses Bootstrap's **modal** (in the Bootstrap docs, **Components** → **Modal**). The markup of the **Live demo** replaces the generated content (the `@code` section stays). A modal has a **header**, a **body** and a **footer**; this one only needs a title and a couple of buttons, so the **body is removed**:

```razor
<div class="modal fade" id="@GetModalId(Game)" tabindex="-1" aria-labelledby="exampleModalLabel" aria-hidden="true">
    <div class="modal-dialog">
        <div class="modal-content">
            <div class="modal-header">
                <h1 class="modal-title fs-5" id="exampleModalLabel">@title</h1>
                <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
            </div>
            <div class="modal-footer">
                <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Cancel</button>
                <button type="button" class="btn btn-primary" data-bs-dismiss="modal">Delete</button>
            </div>
        </div>
    </div>
</div>

@code {
    [Parameter]
    public GameSummary? Game { get; set; }

    private string title = string.Empty;

    protected override void OnParametersSet()
    {
        title = $"Delete {Game?.Name}?";
    }

    public static string GetModalId(GameSummary? game)
    {
        ArgumentNullException.ThrowIfNull(game);
        return $"deleteModal-{game.Id}";
    }
}
```

- **`Game`** is a **parameter**: whoever uses the component passes in the game to delete.
- There's one modal **per game** in the list, so each needs a **unique id**, tied to the game: **`GetModalId`** returns `deleteModal-{id}`, and the `id` attribute calls it with the `Game` parameter. It's **`public static`** and takes the game as an argument (instead of using the parameter) because **`Home`** will call it too.
- **`title`**, set in **`OnParametersSet`**, shows which game is being deleted, so the user can confirm.
- The secondary button becomes **Cancel**, and the primary one **Delete**. **`data-bs-dismiss="modal"`** (added to Delete too) is the Bootstrap attribute that makes the modal **disappear** after a click.

#### The delete button in the table

In `Home.razor`, the actions cell gets a second button, and a nested **`DeleteGame`** for each row:

```razor
<td>
    <div class="d-flex">
        <a class="btn btn-primary me-2" role="button" href="@GameUrl(game.Id)">
            <i class="bi bi-pencil"></i>
        </a>
        <button class="btn btn-danger"
                data-bs-toggle="modal"
                data-bs-target="@GetDeleteModalId(game)">
            <i class="bi bi-x-lg"></i>
        </button>
    </div>
    <DeleteGame Game="@game" />
</td>
```

- **`btn-danger`** makes a **red** button. Its icon is the large X (**`bi-x-lg`**) from Bootstrap Icons.
- **`data-bs-toggle="modal"`** lets the button **toggle** a modal, and **`data-bs-target`** says **which** modal, by id.
- **`<DeleteGame Game="@game" />`** renders the dialog's HTML in every row. It's **hidden** by default.
- **`d-flex`** on the `div` keeps the two buttons in a **row**, never one under the other, whatever the screen size.

The target id comes from a small function in `Home`'s `@code` section:

```csharp
private string GetDeleteModalId(GameSummary game)
{
    return $"#{DeleteGame.GetModalId(game)}";
}
```

- HTML elements are located by id with a **`#`**.
- `GetModalId` is **static**, so it's called on the **`DeleteGame`** type, with no instance needed.

After restarting the app, each row has a delete button. Clicking it opens the modal with that game's title ("Delete Street Fighter II?") and **Cancel** / **Delete**; **Cancel** and **Delete** both close it. In the browser's developer tools (**Elements**), every row's cell holds its modal with **`display: none`**, waiting for its button; clicking the button switches it to **show**.

#### Deleting the game: `DeleteGame` in `GamesClient`

`GamesClient` gets a method to delete a game, reusing the helper:

```csharp
public void DeleteGame(int id)
{
    var game = GetGameSummaryById(id);
    games.Remove(game);
}
```

`DeleteGame.razor` **injects** the client and the `NavigationManager`, and gets a method to confirm the deletion:

```razor
@inject GamesClient Client
@inject NavigationManager NavigationManager

...

    private void Confirm()
    {
        Client.DeleteGame(Game!.Id);
        NavigationManager.Refresh();
    }
```

- `Game` may be `null` for the compiler, but it's surely set, since it came as a parameter. Instead of an `ArgumentNullException` check, the **null-forgiving operator** (**`!`**) tells the compiler not to worry about it.
- **`NavigationManager.Refresh()`** refreshes the page after deleting. `DeleteGame` is **nested** in `Home`, so it refreshes the **whole page**, and the deleted game disappears from the table.

The **Delete** button calls it with **`@onclick`**:

```razor
<button type="button"
        class="btn btn-primary"
        data-bs-dismiss="modal"
        @onclick="@Confirm">Delete</button>
```

But clicking **Delete** **doesn't work**. That's expected at this point, and it has to do with how **interactivity** works in Blazor.

### Render modes and interactivity

#### The four render modes

Every component in a Blazor web app adopts a **render mode**, which determines its **hosting model**: **where** it's rendered and whether it's **interactive**. There are four:

- **Static server-side rendering (static SSR)**: the mode used so far. When the browser sends an HTTP request, the components render **HTML** on the server into the response, with **no interactivity**: if the user clicks a button, nothing happens, since there can't be event handlers for it. It's the **default** for all components, and best for websites whose content doesn't change often and need no real-time interaction. It **scales** well (no **WebSocket** connections, no **WebAssembly** downloads) and enables **enhanced navigation** by default, giving SPA-like responsiveness with server-rendered HTML.
- **Interactive server-side rendering (interactive SSR)**: components are rendered on the server like static SSR, but can **handle UI events** with **C#** instead of JavaScript. Blazor opens a **WebSocket** connection (via **SignalR**) between the browser and the server: when the user clicks a button, the event reaches the server through it, and the resulting HTML comes back the same way. Best for apps that need **real-time interactivity** but process events on the **server** to use its resources, or when WebAssembly isn't practical because the app is too big to download.
- **Client-side rendering (CSR)**: components are rendered in the **browser** with **Blazor WebAssembly**. **WebAssembly** lets code written in other languages run in the browser, and Blazor WebAssembly includes a **.NET runtime** that's downloaded and **cached** in the browser with the app. UI events are handled **entirely in the browser**, and the app can even work **offline** once cached. Best for **rich real-time interactivity** without constant server communication.
- **Automatic rendering (Auto)**: decided at **run time**. Components first render with **interactive SSR**, while Blazor downloads and caches the .NET runtime and the app in the background; on later visits they render in the browser with **WebAssembly**. It optimizes the **initial load time** and gives rich interactivity, without the user noticing the switch.

#### Enabling interactive server rendering

The delete dialog doesn't work because the app uses the default **static SSR**: there's no C# code that can handle the **click** on Delete. The fix is to enable **interactive server-side rendering**.

First, `Program.cs` registers the required services and enables the render mode:

```csharp
builder.Services.AddRazorComponents()
                .AddInteractiveServerComponents();

...

app.MapRazorComponents<App>()
   .AddInteractiveServerRenderMode();
```

- **`AddInteractiveServerComponents()`** registers the services behind every component that uses interactive server rendering.
- **`AddInteractiveServerRenderMode()`** actually **enables** the mode.

Render modes can be set for the **whole app**, but ideally they're set **per component**, only where needed. `DeleteGame.razor` needs to be interactive:

```razor
@rendermode InteractiveServer
```

This is a heavy change in the way the app works, so it's worth **restarting `dotnet watch`**. Now clicking **Delete** in the dialog **deletes the game**.

#### What happens behind the scenes

In interactive SSR, the C# code doesn't run in the browser: it runs on the **server**. After a **full refresh** with the developer tools open (F12, **Network**), there's a new request at the end: a **WebSocket**, a **real-time communication channel** between the browser and the server, opened by **`blazor.web.js`**. It's **pending** (kept open): as soon as the `DeleteGame` dialog (nested in `Home`) loaded, Blazor opened it so the server can react to events.

When the user clicks **Delete**:

1. Blazor sends the **event** to the server through the WebSocket.
2. The server runs the **C#** that handles it.
3. The server sends the **updated HTML** back to the browser through the same channel.
4. `blazor.web.js` **merges** it into the current page.

Then `Refresh()` reloads the page with the updated list of games.

#### Interactive validation in the edit form

After restarting `dotnet watch` (to get the deleted games back), the **New Game** form shows another place to use interactivity. Saving with empty values shows the validation errors, but typing a valid name and pressing **Tab** **doesn't clear** the red outline or the message: they only go away after **saving** again, not while the user interacts with the form. That's because the form isn't interactive.

`EditGame.razor` gets the same render mode at the top:

```razor
@rendermode InteractiveServer
```

After restarting `dotnet watch` (it probably won't catch this change), entering a name and pressing **Tab** clears the warning **right away** and outlines the field in **green**, before submitting anything. It's a much nicer experience for the user.

With this, the UI is mostly ready. Next, the frontend is integrated with a **backend** that manages the data, instead of keeping it in memory.

### Integrating with the backend

#### The backend API and the REST Client extension

The **backend API** manages all the data of the app. The video links a **zip file** with the backend (how it's built is explained in a separate course), extracted and opened in another VS Code window. It's a standard **ASP.NET Core** backend API. This repository uses the **GameStore.Api** project instead (see [Connecting to the backend](#connecting-to-the-backend)).

To try the API, the **REST Client** extension (by Huachao Mao, the most popular REST client for VS Code) sends requests to it directly from VS Code, without any other tool or client app.

With the API running (`dotnet run` in the `GameStore.Api` directory), the **`games.http`** file has requests ready to explore it. **Right-click** → **Send Request** (more reliable than the **Send Request** link above each request) shows the response on the right:

- **GET** `/games`: **200 OK**, with the list of games in **JSON**.
- **GET** `/games/1`: just one game.
- **POST**, **PUT** and **DELETE** requests to create, update and delete games.

**`genres.http`** gets the list of **genres** (five, matching the ones in `GenresClient`). The backend has **relationships** that only accept genres from that list. The API stays running while the frontend starts sending it requests.

#### Registering `HttpClient` for the clients

The key service to talk to the backend is **`HttpClient`**, the standard class in ASP.NET Core and Blazor to send requests to any **external service**. In `Program.cs`, a variable first holds the **URL of the backend**, copied from the API's console (`http://localhost:5274` in the video):

```csharp
var gameStoreApiUrl = "http://localhost:5274";
```

Then **`AddHttpClient`** registers an `HttpClient` for each client class, replacing the two `AddSingleton` lines:

```csharp
builder.Services.AddHttpClient<GamesClient>(
    client => client.BaseAddress = new Uri(gameStoreApiUrl));

builder.Services.AddHttpClient<GenresClient>(
    client => client.BaseAddress = new Uri(gameStoreApiUrl));
```

- The **type** is the client class that will use the `HttpClient`.
- The **lambda** configures its **`BaseAddress`** with the API URL.
- It registers **both** the preconfigured `HttpClient` and the client class (`GamesClient`, `GenresClient`) for dependency injection.
- With interactive server rendering, their **lifetime** is tied to the **WebSocket connection** (the **circuit**) between the browser and the server: the same browser tab keeps the same instances, and a new browser gets a new circuit with **new instances**.

The clients receive the `HttpClient` through dependency injection, with a **primary constructor**:

```csharp
public class GamesClient(HttpClient httpClient)
```

```csharp
public class GenresClient(HttpClient httpClient)
```

`GamesClient` still creates a `GenresClient` for its in-memory list, so for now it passes the `httpClient` to it to avoid a build error; that line goes away soon.

Debugging (stopping `dotnet watch`, then **F5**) with a breakpoint in `GamesClient` shows the injected `httpClient`, with the backend URL as its `BaseAddress`. When the server is stopped, the browser shows a message that it **lost the WebSocket connection**: that's expected now that the app uses interactive server rendering, and refreshing fixes it once the server is back.

#### Configuration: moving the URL to `appsettings.json`

Hardcoding the backend URL in `Program.cs` isn't ideal: when the app is deployed (to the cloud, for example), the API URL will be **different**, and changing it would require **code changes**.

ASP.NET Core has better places for **configuration**. One of the most popular, especially for local development, is **`appsettings.json`**, which stores configuration in JSON. It's one of several **configuration sources**, along with **command-line arguments**, **environment variables**, **user secrets**, and cloud sources like **Azure Key Vault**. The ASP.NET Core runtime **combines** all the available sources into a single configuration object implementing **`IConfiguration`**, so the app doesn't need to know where each value comes from.

`appsettings.json` is **not** the place for **credentials** or any **secret**: anyone with access to the project files could read and leak them. For secrets during local development, use the **user secrets** source (enabled by the **Secret Manager**).

`appsettings.json` gets a new key (it could have any name):

```json
"GameStoreApiUrl": "http://localhost:5274",
```

And `Program.cs` reads it from **`builder.Configuration`**:

```csharp
var gameStoreApiUrl = builder.Configuration["GameStoreApiUrl"] ??
    throw new Exception("GameStoreApiUrl is not set");
```

- The value may be **`null`** (if the key is missing, or no source provides it), so the compiler warns. **`??`** **throws** an exception in that case, so the next lines never run without a URL.

A breakpoint after that line shows the URL now comes from `appsettings.json`, not from C#. When deployed, the key can be populated from any other configuration source, without touching the code.

#### Asynchronous programming

Before using `HttpClient`'s methods, there's one more concept: the **asynchronous programming model** of Blazor and ASP.NET Core, needed whenever the app uses libraries that talk to processes or services **outside** the application.

Think of making **breakfast**: heat the pan and fry the eggs, then toast the bread and spread jam or peanut butter, then pour orange juice. Doing one thing at a time takes about **30 minutes**. In a rush, you'd heat the pan, start the toaster while it heats, pour the juice meanwhile, and go back to the eggs and the toast when each is ready: about **15 minutes**.

- The first way is **synchronous**: no task starts until the previous one is complete.
- The second is **asynchronous**: you don't wait for a task to finish before starting the next. You start as many as you can, and turn your attention to each one when it's ready.

In ASP.NET Core, when a request arrives, the Razor component handles it **asynchronously**, so the **Kestrel** web server is immediately free to handle the next request. The component calls `HttpClient` asynchronously, which requests data from the backend API asynchronously. When the API returns the data, `HttpClient` **resumes**, sends it to the component, which resumes, prepares the HTML and sends it back to the server, which responds to the original request.

The benefits:

- Better **performance** and **responsiveness**, since calls aren't **blocked** waiting, and are free for other work.
- Better **scalability**: the app handles more requests and users at the same time, without getting bogged down waiting for **I/O** operations.
- **`Task`** objects with the **`async`** and **`await`** keywords make asynchronous code simple and intuitive to write, instead of dealing with **threads** and **callbacks** directly.

#### Getting the games from the backend: `GetGamesAsync`

`GetGames` in `GamesClient` now uses the `HttpClient` to get the list of games from the backend:

```csharp
public async Task<GameSummary[]> GetGamesAsync()
    => await httpClient.GetFromJsonAsync<GameSummary[]>("games") ?? [];
```

- **`GetFromJsonAsync<GameSummary[]>`** sends a GET request and **deserializes** the returned JSON into the given type: a **`GameSummary` array**.
- Its parameter is the **route** in the backend. All the games endpoints go to **`games`** (as seen in `games.http`).
- Like all async methods, it doesn't return the array but a **`Task`** of it. The simplest way to work with tasks is the **`async`** and **`await`** keywords: the method returns **`Task<GameSummary[]>`**, is marked **`async`**, and **`await`**s the call. They add some **syntactic sugar** to make working with the task and with asynchronous programming easier.
  - When a method just calls another async method right away, you may get away without `async`/`await`. But when starting out, it's better to **always use them**, and only skip them later, once familiar with all the implications.
- `GetFromJsonAsync` returns a **nullable** array, so **`?? []`** returns an **empty array** if it's `null`, which the Razor component handles just fine.
- The **`Async` suffix** is the C# convention for asynchronous methods. It's not required, but it signals to callers that the method is asynchronous and returns a task.

`Home.razor` changes to call it. Once you start using async methods, the callers have to become async too, all the way up the call chain (**async all the way**):

```csharp
protected override async Task OnInitializedAsync()
{
    games = await Client.GetGamesAsync();
}
```

With the backend API running (it has to be, or there's nothing to talk to), `dotnet watch` and a refresh show the games **coming from the backend**, not from the in-memory list. Only minimal changes to the Razor components were needed, because the data logic is **encapsulated** in `GamesClient`.

#### The rest of `GamesClient`

The other methods become asynchronous too, and talk to the backend instead of the in-memory list:

```csharp
public async Task AddGameAsync(GameDetails game)
    => await httpClient.PostAsJsonAsync("games", game);

public async Task<GameDetails> GetGameAsync(int id)
    => await httpClient.GetFromJsonAsync<GameDetails>($"games/{id}")
        ?? throw new Exception("Could not find game!");

public async Task UpdateGameAsync(GameDetails updatedGame)
    => await httpClient.PutAsJsonAsync($"games/{updatedGame.Id}", updatedGame);

public async Task DeleteGameAsync(int id)
    => await httpClient.DeleteAsync($"games/{id}");
```

- **`PostAsJsonAsync`** sends a POST to `games` with the game as the **payload**: it **serializes** the `GameDetails` from the form into JSON and sends it over the wire.
- **`GetGameAsync`** uses **string interpolation** for the route of one game (`games/{id}`). If it returns `null`, that's a really bad scenario (the user just clicked that game), so it **throws** an exception.
- **`PutAsJsonAsync`** sends the updated game to `games/{id}`, and **`DeleteAsync`** sends a DELETE to the same route.
- None of the routes include the **host and port**: the `HttpClient` was registered with the backend URL (from `appsettings.json`) as its **base address**, so the client only appends the path.

Everything no longer needed is removed: the **in-memory list**, the `genres` array, and the helper methods.

#### Async in the components

`EditGame.razor` becomes async too:

```csharp
protected override async Task OnParametersSetAsync()
{
    ...
        game = await GamesClient.GetGameAsync(Id.Value);
    ...
}

private async Task HandleSubmitAsync()
{
    ArgumentNullException.ThrowIfNull(game);

    if (Id is null)
    {
        await GamesClient.AddGameAsync(game);
    }
    else
    {
        game.Id = Id.Value;
        await GamesClient.UpdateGameAsync(game);
    }

    NavigationManager.NavigateTo("/");
}
```

- An `async` method without any `await` gets a **warning**, so each call gets its **`await`**.
- The form's **`OnValidSubmit`** is renamed to **`HandleSubmitAsync`** too.

And so does `DeleteGame.razor`, with the **`@onclick`** updated to **`ConfirmAsync`**:

```csharp
private async Task ConfirmAsync()
{
    await Client.DeleteGameAsync(Game!.Id);
    NavigationManager.Refresh();
}
```

#### Genres from the backend

`GenresClient` gets the genres from the **`genres`** endpoint (as in `genres.http`), and the hardcoded array goes away:

```csharp
public class GenresClient(HttpClient httpClient)
{
    public async Task<Genre[]> GetGenresAsync()
        => await httpClient.GetFromJsonAsync<Genre[]>("genres") ?? [];
}
```

`EditGame.razor` awaits it:

```csharp
protected override async Task OnInitializedAsync()
{
    genres = await GenresClient.GetGenresAsync();
}
```

After restarting the app, creating "Mario Kart 8 Deluxe" (Racing, $49.99, 2014-05-29) uses genres **from the backend**, and the game is **saved in the backend**: sending the GET request in `games.http` shows it with its new id. **Deleting** a game works too.

#### Genre ids as numbers: a JSON converter

**Editing** a game fails. Sending `GET /games/1` in `games.http` shows why: the backend returns **`genreId`** as a **number**, but `GenreId` in `GameDetails` is a **string**. The simplest fix is a **JSON converter**.

In the Solution Explorer, a new **`Converters`** folder at the root of the project gets a class **`StringConverter`** (namespace fixed to `GameStore.Frontend.Converters`):

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

namespace GameStore.Frontend.Converters;

public class StringConverter : JsonConverter<string?>
{
    public override string? Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
    {
        if (reader.TokenType == JsonTokenType.Number)
        {
            return reader.GetInt32().ToString();
        }

        return reader.GetString();
    }

    public override void Write(Utf8JsonWriter writer, string? value, JsonSerializerOptions options)
    {
        writer.WriteStringValue(value);
    }
}
```

- It extends **`JsonConverter<string?>`**: it converts values into a **nullable string**. **`Ctrl+.`** → **Implement abstract class** adds the two methods to implement.
- **`Read`**: if the JSON token is a **number**, it's read as an **`int`** and turned into a **string**. Otherwise it's read as a string; no other case is handled.
- **`Write`** handles writing values back to JSON, which isn't causing trouble, so it just writes the value as a string.

`GameDetails` uses it on `GenreId`:

```csharp
[Required(ErrorMessage = "The Genre field is required.")]
[JsonConverter(typeof(StringConverter))]
public string? GenreId { get; set; }
```

From then on, whenever JSON is **deserialized** into a `GameDetails` and `GenreId` is a number, the converter turns it into a string. Editing FIFA 23 now loads its genre (Sports), and changing its price to $59.99 and saving **updates it in the backend**.

With this, the frontend is **fully integrated** with the backend, and the app is technically complete.

### Responsiveness

#### A slow backend and stream rendering

What happens when the **backend is slow**? To simulate it, the **GET all games** endpoint in the API gets a temporary **3-second delay** before returning the data:

```csharp
await Task.Delay(3000);
```

Loading the home page in a **new** window now shows **nothing** for three seconds: no data can be seen until the server is ready to return it. That's three seconds locally; once deployed to the cloud, depending on the server's load, the experience could be much worse. The page should show something while the server finishes the work.

That takes **one line** in `Home.razor`, at the top:

```razor
@attribute [StreamRendering]
```

- **Stream rendering** sends some **HTML right away** to the browser, and **streams** the rest from the server as the data becomes available.
- `Home` already has a **loading** message for when `games` is `null`, but until now it wasn't used this way. With stream rendering, the **Loading...** message shows **immediately**, and the table replaces it once the data arrives.

Everything is fast locally, but deployed environments are slower, so the UI has to stay **responsive** whatever the network conditions. Use stream rendering on pages where the data may take some time to load.

#### Enhanced forms: `Enhance`

The last improvement mainly applies to forms **without interactivity** (static SSR), which are still common. With the backend's delay removed (and the API restarted), **`@rendermode InteractiveServer`** is temporarily removed from `EditGame.razor` so the form becomes **static**.

With the developer tools open (**Network**), saving an edited game **reloads the whole page**: a **POST** with the changes, a **GET** for the home page, and then all the **CSS**, **JavaScript** and other files. Not too bad locally, but in a deployed app the user may end up waiting for all those files.

One more attribute on the `EditForm` fixes it:

```razor
<EditForm
    Model="@game"
    FormName="editGame"
    OnValidSubmit="HandleSubmitAsync"
    Enhance>
```

- **`Enhance`** enables **enhanced forms**, which behave like a **single-page application**: only the HTML that **changes** is rendered, instead of reloading the entire page.

Saving again now shows just two requests: the **POST**, executed through a **`fetch`** call that doesn't reload the page, and the **GET** for the home page, **intercepted** by Blazor on the client and turned into a `fetch` too. Only the pieces of HTML that changed are rebuilt when going back to `Home`. That's the same behavior as with an interactive form, so static forms should enable it.

Finally, **`@rendermode InteractiveServer`** goes back into `EditGame.razor`, and `Enhance` stays: keeping it doesn't hurt. Navigation between components is now smooth whether a component is interactive or not.

With that, the app is a fully working, modern and interactive frontend.

## How it works

### Blazor with server-side rendering

**Blazor** builds web UIs with **C#** and **Razor components** (`.razor` files: HTML markup plus C# code) instead of JavaScript. This app is a **Blazor Web App** that renders on the **server**: the server runs the components and sends HTML to the browser.

`Program.cs` registers the Razor components and enables **interactive server** components:

```csharp
builder.Services.AddRazorComponents()
                .AddInteractiveServerComponents();

// ...

app.MapRazorComponents<App>()
   .AddInteractiveServerRenderMode();
```

- **Static server-side rendering (SSR):** by default, a page is rendered to HTML on the server and sent to the browser, with no live connection. `Home.razor` works this way.
- **Interactive server rendering:** components marked with **`@rendermode InteractiveServer`** (`EditGame.razor`, `DeleteGame.razor`) keep a **real-time connection** (SignalR, over WebSockets) with the server, so events like button clicks run C# code on the server and the UI updates in place. `blazor.web.js`, loaded in `App.razor`, sets up that connection.

Since the components run on the **server**, the calls to the API are **server-to-server**: the browser never calls the API directly, so the API doesn't need **CORS** configured.

### Calling the API: typed HTTP clients

All the communication with the API goes through two **typed HTTP clients** in `Clients/`. They're registered in `Program.cs` with `AddHttpClient`, each with the API URL as its **base address**:

```csharp
builder.Services.AddHttpClient<GamesClient>(
    client => client.BaseAddress = new Uri(gameStoreApiUrl));

builder.Services.AddHttpClient<GenresClient>(
    client => client.BaseAddress = new Uri(gameStoreApiUrl));
```

- **`AddHttpClient<T>`** registers `T` in the **service container** (dependency injection) and gives it an `HttpClient` already configured with the base address. The `HttpClient` instances are managed by **`IHttpClientFactory`**, which reuses the underlying connections efficiently.
- The clients receive the `HttpClient` through a **primary constructor**, and components get the clients with **`@inject`**.

`GamesClient` has one method per API endpoint, all **asynchronous** (they return a `Task` and use the `Async` suffix):

```csharp
public class GamesClient(HttpClient httpClient)
{
    public async Task<GameSummary[]> GetGamesAsync()
        => await httpClient.GetFromJsonAsync<GameSummary[]>("games") ?? [];

    public async Task AddGameAsync(GameDetails game)
        => await httpClient.PostAsJsonAsync("games", game);

    public async Task<GameDetails> GetGameAsync(int id)
        => await httpClient.GetFromJsonAsync<GameDetails>($"games/{id}")
            ?? throw new Exception("Could not find game!");

    public async Task UpdateGameAsync(GameDetails updatedGame)
        => await httpClient.PutAsJsonAsync($"games/{updatedGame.Id}", updatedGame);

    public async Task DeleteGameAsync(int id)
        => await httpClient.DeleteAsync($"games/{id}");
}
```

| Method | API request |
| --- | --- |
| `GetGamesAsync` | `GET /games` |
| `GetGameAsync(id)` | `GET /games/{id}` |
| `AddGameAsync(game)` | `POST /games` |
| `UpdateGameAsync(game)` | `PUT /games/{id}` |
| `DeleteGameAsync(id)` | `DELETE /games/{id}` |

- The paths are **relative** (`"games"`, `$"games/{id}"`), combined with the base address: `http://localhost:5277/games`.
- **`GetFromJsonAsync<T>`** sends a `GET` and **deserializes** the JSON response into `T`. **`PostAsJsonAsync`** and **`PutAsJsonAsync`** **serialize** the object to JSON and send it as the request body.
- `?? []` returns an empty array if the response body is `null`.

`GenresClient` only needs the list of genres, for the genre dropdown:

```csharp
public class GenresClient(HttpClient httpClient)
{
    public async Task<Genre[]> GetGenresAsync()
        => await httpClient.GetFromJsonAsync<Genre[]>("genres") ?? [];
}
```

### Models

The frontend has its own **models** in `Models/`, matching the JSON the API sends and receives (the frontend doesn't reference the API project or its DTOs; they only share the JSON **contract**):

| Frontend model | API DTO | Used for |
| --- | --- | --- |
| `GameSummary` | `GameSummaryDto` | The games table (genre as a **name**) |
| `GameDetails` | `GameDetailsDto`, `CreateGameDto`, `UpdateGameDto` | The create/edit form (genre as an **id**) |
| `Genre` | `GenreDto` | The genre dropdown |

`GameDetails` also has **data annotations**, so the form is validated in the browser before anything is sent, with the same rules the API checks:

```csharp
public class GameDetails
{
    public int Id { get; set; }

    [Required]
    [StringLength(50)]
    public required string Name { get; set; }

    [Required(ErrorMessage = "The Genre field is required.")]
    [JsonConverter(typeof(StringConverter))]
    public string? GenreId { get; set; }

    [Range(1, 100)]
    public decimal Price { get; set; }

    public DateOnly ReleaseDate { get; set; }
}
```

### `GenreId` as a string (`StringConverter`)

In `GameDetails`, `GenreId` is a **`string?`**, not an `int`:

- It's bound to an **`<InputSelect>`** dropdown, and the first option, "Select a genre", has an **empty value** (`""`). A `string?` can hold "nothing selected", which `[Required]` then rejects with "The Genre field is required.".
- The API sends `genreId` as a JSON **number** (`"genreId": 5`), and `System.Text.Json` can't read a number into a `string` by default. **`StringConverter`** (a custom **`JsonConverter<string?>`**) handles it: when the token is a number, it reads it and turns it into a string; when writing, it writes the value as a string.

```csharp
public override string? Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
{
    if (reader.TokenType == JsonTokenType.Number)
    {
        return reader.GetInt32().ToString();
    }

    return reader.GetString();
}
```

- When the frontend sends a game, `genreId` goes as a **string** (`"genreId": "5"`). The API still reads it into its `int GenreId`: ASP.NET Core uses the **web defaults** of `System.Text.Json`, which allow reading numbers from strings.

### Routing and layout

- **`App.razor`** is the root HTML document: `<head>` with the stylesheets (including **Bootstrap** and **Bootstrap Icons** from a CDN), and `<body>` with the `<Routes />` component and the scripts.
- **`Routes.razor`** has the **`Router`**, which finds the component whose **`@page`** directive matches the URL, and renders it inside the default layout, `MainLayout`.
- **`MainLayout.razor`** shows the **`NavMenu`** (a dark Bootstrap navbar with "Game Store") and then the page content (`@Body`) inside a Bootstrap `container`.
- **`_Imports.razor`** has the `@using` directives shared by every component (like `GameStore.Frontend.Clients` and `GameStore.Frontend.Models`).

### Pages

#### `Home.razor` ("/"): the game catalog

```razor
@page "/"
@inject GamesClient Client
@attribute [StreamRendering]
```

- **`@page "/"`** makes it the home page. **`@inject GamesClient Client`** gets the client from DI.
- **`OnInitializedAsync`** loads the games with `Client.GetGamesAsync()`.
- While `games` is `null`, it shows "Loading...". Then it renders a **table** with each game's id, name, genre, price (formatted as currency with `ToString("C2")`) and release date.
- **`[StreamRendering]`**: the page is sent to the browser **right away** with "Loading...", and the table is **streamed** into the same response when the games arrive from the API.
- Each row has an **edit** button (a link to `/editgame/{id}`) and a **delete** button that opens that game's `DeleteGame` modal. The "New Game" button links to `/editgame`.

#### `EditGame.razor` ("/editgame" and "/editgame/{id}"): create and edit

```razor
@page "/editgame"
@page "/editgame/{id:int}"
@rendermode InteractiveServer
```

- **Two routes, one component:** without an id it's the **"New Game"** form; with an id (`{id:int}`, a **route constraint** that only matches integers) it's the **"Edit {name}"** form. The id arrives in the **`[Parameter] int? Id`** property.
- **`OnInitializedAsync`** loads the **genres** for the dropdown. **`OnParametersSetAsync`** loads the game to edit with `GetGameAsync(id)`, or creates an empty `GameDetails` with today's date for a new one.
- The form is an **`EditForm`** bound to the `game` model:
  - **`<DataAnnotationsValidator />`** validates with the model's data annotations, **`<ValidationSummary />`** lists the errors, and **`<ValidationMessage For="..."/>`** shows each field's error.
  - **`<InputText>`**, **`<InputSelect>`**, **`<InputNumber>`** and **`<InputDate>`** are bound with **`@bind-Value`** (two-way binding).
  - The genre dropdown lists the genres from the API, using each genre's **id** as the value and its **name** as the text.
- **`OnValidSubmit="HandleSubmitAsync"`** only runs when the form is valid. It calls `AddGameAsync` (`POST`) for a new game or `UpdateGameAsync` (`PUT`) for an existing one, then goes back to the catalog with **`NavigationManager.NavigateTo("/")`**.

#### `DeleteGame.razor`: the delete confirmation

- Not a page (no `@page`): a **component** used by `Home.razor`, once per game row, with the game passed as a **`[Parameter]`**.
- It's a **Bootstrap modal** ("Delete {name}?"), with an id unique per game (`deleteModal-{id}`), which the row's delete button opens through `data-bs-target`.
- It's **interactive** (`@rendermode InteractiveServer`), so clicking **Delete** runs `ConfirmAsync` on the server: it calls `DeleteGameAsync(id)` (`DELETE /games/{id}`) and refreshes the page with **`NavigationManager.Refresh()`**, so the table reloads without the deleted game.

#### `Error.razor` ("/Error")

The page shown for unhandled errors **outside Development**, configured in `Program.cs` with `app.UseExceptionHandler("/Error", ...)`.

### HTTP pipeline (`Program.cs`)

```csharp
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error", createScopeForErrors: true);
    app.UseHsts();
}

app.UseStaticFiles();
app.UseAntiforgery();
```

- Outside Development: the **error page** and **HSTS** (tells browsers to only use HTTPS for the site).
- **`UseStaticFiles`** serves the files in `wwwroot` (like `app.css`).
- **`UseAntiforgery`** protects forms against **cross-site request forgery** (CSRF); Blazor forms include an antiforgery token automatically.

## Tech stack

- .NET 8
- Blazor (server-side rendering, interactive server components)
- Bootstrap 5.3 and Bootstrap Icons (from a CDN)
