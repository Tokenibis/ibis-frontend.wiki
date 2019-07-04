## Source Code Breakdown

Ibis-frontend conforms to the standard React file structure where possible, with `./App.js` as the main entry point. The custom portion of the source code is as follows:

- `./Authenticator`: Handles authentication with the backend server and updates `./App.js` with the corresponding user ID.

- `./Navigation`: Contains all components responsible for the structure and navigation of the app. Components in this folder will interact to render specialized `./Pages`. Note that while `./Navigation/Home` seems superficially like it should be in `./Pages`, there are important structural reasons that it should be considered a `./Navigation` component.

- `./Pages`: Contains individual pages that are rendered by the `./Navigation` components. These components may invoke the backend and can link to other pages through the `./Navigation` infrastructure. This README provides more details about how to write a new `./Page` component in a later section.

- `./Static`: Contains static files referenced by the source code. Currently, it only holds stock images for demo purposes.
  
For components that are used by more than one other component (at any level), we store them in a folder named `__Common__` at the lowest common parent folder.

## Current Pages

For clarity, all components in both `./Navigation` and `./Pages` are stored in a flat directory. However, there is some implicit structure. Namely, the following components correspond directly to queryable backend model objects:

- Comment
- Deposit
- Donation
- Event
- Nonprofit
- Person
- Transaction

Each of these have corresponding views for:

1. A single object
2. A list of objects
3. (optionally) A way to create/edit a new object

## Creating a Page

Pages in ibis-frontend can either take up the entire screen or only the "window" allocatted for it by whichever component is creating the page, for instance, the area under a tab. This behavior is handled by the `./Navigation` components. All you need to know to develop a new Page is that you can expect access to the following two props:

- handlePage(page): function that renders the given component in the same window
- context: object that holds info relevant to the whole app; currently, it holds a value for userID

  
When rendering new pages in this way, the next page will again implicitly gain access *handlePage* so that it can itself render the next page, etc, for example:

```javascript
function Page1({ handlePage, context }) {
    return <Button onClick={() => handlePage(<Page2 />)> ibis </Button> 
} 

function Page2({ handlePage, context }) {
    return <Button onClick={() => handlePage(<Page3 />)> squawk </Button> 
}
```

Notice that `Page2` can call `handlePage` even though it wasn't given a prop explicitly.

Outside of these two props, page components do not and should not need to know about the navigation infrastructure.

### GOTCHA: Child Components

More complex pages might render child components to display subsections of the view. If the child component needs to link to other pages, then you *do* need to explicitly pass in `handlePage`, for example:

```javascript
function Subpage({ handlePage, context }) { 
    return <Button onClick={() => handlePage(<Page2 />)> squawk </Button> 
}

function Page({ handlePage, context }) {
    return ( <div> ibis </div> <SubPage handlePage={handlePage} context={context}/> </div> ) 
} 
```

In the above example, `Subpage` was not itself rendered using `handlePage`, so the `./Navigation` infrastructure has no way of knowing it needs to handle other pages.
