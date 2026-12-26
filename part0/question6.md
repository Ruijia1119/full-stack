```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: The user writes a new note and clicks Save

    Note right of browser: JavaScript prevents the default form submission using e.preventDefault()

    Note right of browser: The browser creates a new note containing the content and date

    Note right of browser: The browser adds the note to the notes array

    Note right of browser: The browser redraws the notes without reloading the page

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    Note right of server: The server receives the new note as JSON and adds it to the notes array
    server-->>browser: 201 created. 
    deactivate server

```
