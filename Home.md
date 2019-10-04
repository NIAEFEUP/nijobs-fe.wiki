# NiJobs Frontend Wiki

<!-- TOC -->

- [NiJobs Frontend Wiki](#nijobs-frontend-wiki)
    - [Goal](#goal)
    - [Feature incorporation workflow](#feature-incorporation-workflow)
    - [General Structure](#general-structure)
    - [React.js](#reactjs)
    - [Testing](#testing)
    - [Pages/Routing](#pagesrouting)
    - [Redux](#redux)
    - [Styling Solution](#styling-solution)
        - [Theme](#theme)
    - [Notification System](#notification-system)
    - [Logging Metrics](#logging-metrics)

<!-- /TOC -->

## Goal
This wiki will dive into how the application is built and how you should incorporate your changes, bearing in mind our way of doing things to ensure a decent level of consistency.

## Feature incorporation workflow
An important aspect of keeping a project clean and newcomers friendly is to have a standard way of making changes and contribute. Thus, like other projects at NIAEFEUP, we like to follow the [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow). For all you know, there's only the `develop` branch, and whichever branch you create for what you are working on. To start developing, you should create a branch from the tip of `develop`. Normally, we name them according to the following rule: 

`<feature|fix>/<small-title>-<related-issue-number>`

An example is `feature/homepage-10` that was created to solve issue [#10](https://github.com/NIAEFEUP/nijobs-fe/issues/10)

Once you are done, you should create a Pull Request from your branch to `develop` and explain what problems you solved and the overall ideas of how you did it in the description. Ask for a reviewer (or more, if possible), normally some with more experience are recommended so that a better and more in-depth review is provided.

> Tip: We like to keep our git history as clean as possible. To do that, you should squash your commits in a way that only the most relevant are there
> - don't: 
>    - `Created enum field`
>    - `Added switch statement`
>    - `Updated errors thrown to use new enum`
> - do: 
>    - `Implemented Error Handler`
> A very useful tool to help you do this after you committed more than you should is `git rebase -i` [See here](https://thoughtbot.com/blog/git-interactive-rebase-squash-amend-rewriting-history#squash-commits-together)

Your PR is only ready when it has the needed code AND the related test code, as well as some metrics logging, if applicable. More information about those specific tasks is available further. If you are not done (i.e. you developed the code, but not the tests), but want to show someone your progress, you can open a PR in Draft Mode to have access to Netlify Previews in the checks area that can be viewed by other devs or UI/UX people.

## General Structure
The project is built in React.js, so you can expect a lot of Components. However, there are other parts needed and they need to be structured in a way that makes sense so that we can easily find what we are looking for at any time.

The main structure looks like this:

```
.
├── ...
└── src
    ├── actions
    ├── components
    │   └── ...
    ├── hooks
    ├── pages
    ├── reducers
    └── utils
```

As you can see, there are 6 main directories:
- `actions` - Contains the functions that generate Redux actions, as well as some service call helpers (that may dispatch Redux actions)
- `components` - Contains the React components. Here you should create as many sub-directories as you need, in order to clearly separate the components. Inside we have, for example, the `HomePage` directory which has further sub-directories regarding the Home Page's components
- `hooks` - Here we define our own custom React Hooks to be reused across the application 
- `pages` - These are also React Components, but only the entrypoints for the application's pages
- `reducers` - Contains the Redux reducers
- `utils` - Generic utils that may be used across the application

## React.js
React.js is the base of this project and, as such, we need to have good and well performant [React](https://reactjs.org/) code.

We use React Functional Components, as they are smaller, and we can now manage the state and interactions with [React Hooks](https://reactjs.org/docs/hooks-intro.html).
Remember to create small components, to apply the Separation of Concerns design pattern. There is a common React Design Pattern which is to have a Controller Component and multiple Rendering Components - [React Patterns](https://reactpatterns.com/). 

For example, when developing a form, it makes sense to have a Form Controller that stores the state for all the variables in the form, and contains a set of children components that only render their value depending on the controller's state and, when changing state, they notify the controller in order to update their value. This way, when submitting the form, the controller component has all the information it needs to do it.

## Testing
In order to have a maintainable application, having a reliable test suite is fundamental. In our case, each component is tested in a sibling file which has the following name structure: `<ComponentName>.spec.js` which is located at the same level as the Component it is testing. Apart from these, we also test other functions such as Redux actions or reducers and utility functions following the same pattern. The main test framework we use is [Jest](https://jestjs.io/), but we also use [Enzyme](https://airbnb.io/enzyme/) on top of it to test React specific code.

Regarding Components testing, we normally try to test each component individually (e.g. test how the component behaves for a given set of props), not caring for the behavior of its children. Some example tests are:
- Is this child component present (we don't care if it is showing properly, we just test it is there)
- When I pass an empty array as prop, does it not render the list?
- When I pass a filled array as prop, does it render `n` list items?

For Redux connected components, you should test the `mapDispatchToProps` and `mapStateToProps` functions. Again, do not test redux internal behavior, just test that the functions are doing what you expect.

Sometimes you might need to mock the Redux Store to test some specific scenarios. We tend to avoid this, as it brings a lot of complexity, but if you have to, use the included `redux-mock-store` package to create a store mock with the state you need.

## Pages/Routing
asdsa

## Redux
asd

## Styling Solution
asd
### Theme

## Notification System
asd

## Logging Metrics
asd
