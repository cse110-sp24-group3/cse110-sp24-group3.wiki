# Instone User Guide

## Journal Creation
- Clicking the "New Journal" button on the Sidebar on the left side would allow users to create a new journal, and customize the name to the user's liking

## Entries Creation
- In order to create an entry, the user first needs to create a journal by clicking the "New Journal" button
- Once a journal is created, select a journal, then the "Create New Entry" button
- Clicking the "Create New Entry" button would take the user to the Entry page, where the user is able to name the entry, and input any text in the text editor
- The text editor supports all Markdown syntax
- Once the user finishes inputting any text in their entry, clicking the "Save Entry" button would save the entry associated to the journal, and be displayed on the Homepage 

## Deleting an Entry
- Entries associated to the selected journal will be displayed in the homepage under the "Entry Name" and "Date Logged" header
- By clicking on the 3 dots on the right side, the user can select the "Delete Entry" option from the dropdown menu, and that selected entry will be deleted
- Once an entry is deleted, the user CANNOT retrieve the entry back

## Deleting a Journal 
- By navigating to the Sidebar components where the list of journals are listed, clicking the 3 dots on the right side of the selected journal would show a dropdown menu, with the option to "Delete Journal"
- Once a journal is deleted, the user CANNOT retrieve the journal back

## Discard Changes
- Clicking the "Cancel Changes" button would show a second popup window, serving as a second validation to discard any changes that the user has made to the entry
- In the popup window, clicking the "Discard" button on the popup window would discard all of the changes, and bring the user back to the Homepage
- Clicking the "Cancel" button on the popup window, would take the user back to the Entry page

## Editing an Entry
- To edit an entry, the user must select a journal, which should display a list of entries, if there are any, and if there aren't, then they should create one
- Once an entry is created, select one of the entries listed in the Homepage, and there should be a "Edit Entry" button at the top of the homepage
- Clicking the "Edit Entry" button should take the user to the Entry page, with the content of that entry populated as well as the name of the entry
- In this page, the user can write more things in the entry, and save it or cancel any changes

# Dev Docs

## High Level Overview
- Instone is a developer journal app where they can create customized journals, and entries to write notes about their day-to-day activities or work
- The text editor in Instone supports all Markdown syntax, and will save the journals and entries to the user's computer
    - for 'win32' -> it will be stored in the 'App Data', 'Roaming', "Instone"
    - for 'darwin' -> it will be stored in the 'Library', 'Application Support', "Instone"
    - for 'linux' -> it will be stored in the '.config', "Instone"
- Instone allows user to edit existing entries, as well as delete any entries or journals
- Once an entry or journal is deleted, it CANNOT be retrieved back

## Components
### Sidebar
- In charge of journal creation and customization

### Header
- Displays the name of the app, which is Instone alongside its icon

### Homepage
- Displays the list of entries associated to the selected journals
- Displays the "Edit Entry" and "Create New Entry" button
- Any entries that is saved from the Entry page will be displayed in the Homepage

### Entry
- Displays the text editor that supports Markdown, allows the user to input anything
- Saving and discarding any changes of the entry
- Allows user to name the entry that they are creating
- Editing an entry will take the user back to the Entry page with the content from the previous state

## Tech Stacks
### Front-End
- HTML, CSS, JavaScript

### Back-End
- Custom API calls
- CodeMirror for Markdown parsing

### Unit Testing
- Jest

### E2E Testing
- Puppeteer

### Documentation
- JSDoc

### Platform
- Electron JS Application (desktop-application)

