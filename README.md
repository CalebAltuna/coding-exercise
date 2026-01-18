# TODOs Coding Exercise

This is the TODOs coding exercise base solution. It contains a .NET server along with an Angular client, using the latest versions. All the exercises can be completed with **VS Code** or any text editor along with the `dotnet` and `ng` command-line tools (if you own a license for Visual Studio, feel free to use it).

## Prerequisites

- IDE: [Visual Studio Code](https://code.visualstudio.com/) (recommended), and [Visual Studio Community Edition](https://visualstudio.microsoft.com/vs/community/)
- .NET SDK [Download](https://dotnet.microsoft.com/download)
- Node LTS [Download](https://nodejs.org/en/)

## Setup

### Install dependencies

- In the project folder, run: `dotnet restore`
- In the **/client** folder, run: `npm ci`

### Run the server solution

- In the root folder, run: `dotnet run --project src/Todos`
- Open a browser and navigate to http://localhost:4100/api/todos

### Run the server solution in `watch` mode

- In the root folder, run: `dotnet watch run --project src/Todos`

### Run the server tests

- In the root folder, run: `dotnet test test/Todos.Tests`

### Run the client

- In the `client` folder, run `npm start`
- Open a browser and navigate to http://localhost:4200

### Run the client tests

- In the `client` folder, run `npm test`

## Coding Exercise

Now check the [coding exercise document](./coding-exercise.md) and follow its steps.
