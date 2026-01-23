# Developer Survey and Coding Exercise

Thank you for volunteering to participate in this coding exercise. Please provide some information about yourself before proceeding with the technical tasks.

## Technical Expertise

**Indicate your level of experience with the following technologies and frameworks.** Please answer each question with:

- **`1`**: No experience
- **`2`**: Some experience
- **`3`**: Considerable experience

### Programming Languages

- **C#**: [1/2/3]- 1
- **JavaScript**: [1/2/3]-2
- **TypeScript**: [1/2/3]-1
- **HTML/SCSS**: [1/2/3]-2

### Frameworks and Technologies

- **.NET**: [1/2/3] -1
- **.NET Core**: [1/2/3] -1
- **Angular**: [1/2/3]-1
- **NgRx**: [1/2/3]-1
- **GraphQL**: [1/2/3]-1

### Experience and Training

List any computer-related training, qualifications, and work experience in no more than two paragraphs.

[Answer]
I have experience working in a computer store, where I repaired and maintained computers and assisted customers with technical issues. I have also studied Web Application Development, gaining practical knowledge in programming languages such as Java, JavaScript,Laravel fr., React fr., and SQL, as well as in web technologies and software development practices.

Note: If you wish, you may attach your resume or CV with this document.

## Language Proficiency

**Indicate the spoken languages in which you are fluent, and specify your proficiency level.** In Europe, use the A1/A2/B1/B2/C1/C2 standard.

- **English**: [B2] 
- **Catalan**: [C2] (my mother tongue)
- **Euskera/Vasque** :[B2] (im native)
- **Spanish** : [C2]

## Availability

- **Days per week you can dedicate to collaborate with Bethel (Monday-Friday)**: [5]
- **Available schedule**: [3pm-8pm, except the meeting day, that could variate.] 
(Ideally it would overlap with Bethel working hours, 8am-5pm)
- **Total hours per week**: [ 20 hours] (At least 15 hours per week is recommended)

## Coding Exercise

The objective is to create a simple server-client "To-Do" application using .NET Core as the server and Angular as the client, in their latest versions. Data exchanged between the server and client should be in JSON format.

A basic server controller is provided, which returns a list of to-do items, along with a simple client application that displays the list to the user. To-do items must be formatted in title case (the first letter of every word should be capitalized).

Feel free to add any comments that may be useful for the reviewer. Unless otherwise indicated, any library may be added to either the client or server projects to enhance your exercise.

Please respond to the questions in this exercise directly in this document before submitting it for review.

**Important**: You may search Google for any information you may need, but the use of any AI model (i.e., Copilot, ChatGPT, Claude, or others) when completing this exercise **is forbidden**. At the same time, you are encouraged to make extensive use of existing documentation for Angular and .NET Core:

- https://angular.dev/overview (in particular: routing, forms, HTTP client)
- https://learn.microsoft.com/en-us/aspnet/core/overview?view=aspnetcore-9.0 (in particular: controller-based APIs)

### Step 1. Pre-requisites

To initialize a local Git repository in the root of the project, ensure Git is installed and run the following commands:

```sh
git init
git add .
git commit -m "Initial commit"
```

After completing each section of this exercise, create a new commit using the following commands:

```sh
git add .
git commit -m "EXERCISE_SECTION"
```

For example:

```sh
git commit -m "Refactor"
```

### Step 2. Code Review

Perform a code review of the following files, line by line if needed. **Please keep the following points in mind:**

- Standards, good practices you know of, modern features of the frameworks
- Code reusability (for example, you may need to use `ToTitleCase` in other places too)
- The input data could be very large (your program could be run on a machine with limited memory)

Example:

**File `app.component.ts`**:

- `L9`: **issue**: using body here is wrong, since it is already defined in `index.html`

#### Server

**File `src/Todos/Controllers/TodosController.cs`**
**GetList function**
- `L18`: **issue**:There is no exception handling if the file is missing or locked.
- `L24`: **issue**: Data may not be completed always for 3 elements.

**ToTitleCase function**
- `General`: It seem a bit long. It would be a good practice to use some c# tools, like CurrentCulture.
- `L51`: **issue**:There are three followed "if" its hard to read.
- `L53`: **issue**:Substring generates a string. And is not a good practice.

**File `tests/Todos.Tests/Controllers/TodosControllerTests.cs`**

- `General`: Tests are clear, small and focused on a single behavior and the namings follows a consistent and understandable pattern.

#### Client

**File `client/src/app/todo-list/todo-list.component.ts`**
-`L15`: The checkbox has no action.
-`L23`: HttpClient could be injected as private in the constructor.
-`L30:` Errors are only logged to the console, it would  be interestingo to be showed in the real application.

---

**Please list any additional things you would change or improve in the code, specifying the line number whenever necessary, and explain the reasons.**

[Answer]

### Step 3. Refactor

Refactor the code in `Controllers/TodosController.cs` and `todo-list/todo-list.component.ts` by applying the changes and improvements you suggested in the code review. If you notice legacy patterns, you can migrate them to use modern framework features.

### Step 4. Add Create and Delete To-Do Items

Add the ability to create and delete to-do items. User input and stored data should always be valid and safe. Add persistence with an in-memory database or SQLite using .NET Entity Framework Core.

**What kind of storage would you use in a real application to store the to-do items? Explain why.**

[Answer]

### Step 5. Add New Fields

Add a couple of new optional fields to the to-do items: due date and notes.

Create a new detail page to edit a single to-do item. From the current list, the user should be able to click one and navigate to the new page containing:

- Title
- Indication of completion
- Due date
- Notes

The user should be able to edit the fields and save or cancel the changes, and go back to the list that should be updated. You can use either template-driven or reactive forms.

Feel free to enhance the user interface by using any common UI library for Angular.

### Step 6. Add a NgRx Signal Store

Using [NgRx Signal Store](https://ngrx.io/guide/signals/signal-store), implement a store in the client app.

**What are the benefits of using a state management library? Explain.**

[Answer]

**What factors would you consider when designing the data structure? Explain.**

[Answer]

### Step 7. Additional Questions

Answers don't need to be too long; one or two paragraphs are enough.

- **How would you implement translations?**

[Answer]

- **What problems would providing internationalization and localization for many languages have?**

[Answer]

- **How would you ensure the accessibility of the app?**

[Answer]

- **What types of tests would you implement to ensure QA?**

[Answer]

- **How would you implement security in your application? Explain.**

[Answer]

- **How would you improve the application to support a high number of concurrent users? Explain.**

[Answer]

- **What would you change or enhance if you had more time?**

[Answer]

### Final Steps

1. Run in the root folder a git command to remove all build assets:

```sh
git clean -dfxi
```

2. Create a zip file with the source files, excluding `node_modules`, `bin/`, `obj/`, but including `.git/`
3. Email it to the inbox specified in the letter you received, along with this completed document

As feedback for this coding exercise, please provide an estimate of the amount of time you spent in each section:

| Section                                   | Time Spent (h) |
| ----------------------------------------- | -------------- |
| Step 1. Pre-requisites                    |                |
| Step 2. Code Review                       |                |
| Step 3. Refactor                          |                |
| Step 4. Add Create and Delete To-Do Items |                |
| Step 5. Add New Fields                    |                |
| Step 6. Add a NgRx Signal Store           |                |
| Step 7. Additional Questions              |                |
| **Total Time**                            |                |
