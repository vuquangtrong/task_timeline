# Task Timeline

A single, minimal HTML page to quickly view and manage personal tasks.

## Feature

- Autoload aand autosave tasks, using Local Storage, in json format:

    ```json
    [
        {
            "name": "My Task",
            "category": "Uncategorized",
            "status": "To Do",
            "start": "2026-05-01",
            "end": "2026-05-08",
            "details": "Create a task timeline"
        }
    ]
    ```
- Export to Json file with timestamp
- Show a timeline with task bar in category, click on task bar to show a tooltip with details
- Highlight today using vertical line
- Show a Task Data Table for quick edit of tasks, click on Task Name or Details to show a Edit Task Information popup
- Actions for each task: create a following task, or delete the current task


## Styles

Create Tailwind CSS for offline usage:

- Install TailwindCSS CLI:

    ```sh
    npm install -D @tailwindcss/cli
    ```

- Create template, or just import tailwind:

    ```css input.css
    @import "tailwindcss";
    ```

- Create config:

    ```js tailwind.config.js
    export const content = ["./*.html"];
    ```

- Compile CSS:

    ```sh
    npx tailwindcss -i input.css -o tailwind.css --minify
    ```

- Apply in the page:

    ```html
    <!-- <script src="https://cdn.tailwindcss.com"></script> -->
    <link rel="stylesheet" href="./tailwind.css">
    ```
