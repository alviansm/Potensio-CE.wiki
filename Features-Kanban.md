# Features — Kanban Board

The Kanban board is one of the core features of this application.  
It helps organize tasks visually and manage workflows with ease.  

---

## 🎯 Key Features

- **Column-based Workflow**  
  Organize your tasks into customizable columns (e.g., *To Do*, *In Progress*, *Review*, *Done*). For now, the column name and sequence is as stated by default and can't be altered yet.

- **Cards**  
  Each task is represented as a card with a title, description, and optional metadata.
  Add a new card in corresponding column by clicking the `Add Card` button.
  Edit a card metadata by right clicking the card, then `Edit`.
  Delete card by right clicking the card, then `Delete`.

- **Drag & Drop**  
  Move cards seamlessly between columns to update their status. As for now, the completed column are 

- **Card Editing**  
  - Edit titles and descriptions via right click or double click.  
  - Delete cards when if they are no longer needed.  

- **Navigating**
  - We could navigate between projects and boards by clicking the `Setting` button.
  - In the kanban setting window, there are 3 tabs: Projects, Boards, and Statistics.
  - Navigate between projects by clicking the project item/row in the table in the Projects tab.
  - Navigate between boards by clicking the board item/row in the table in the Boards tab.

- **Persistence with SQLite**  
  Your board data is stored locally using SQLite, so tasks are saved across sessions.  

![Setting window appear](assets/snapshot-kanban-settingWindow.png)

---

## Class Hierarchy
- 🌳 At the top most, we have a `Project`. A `Project` could consist of multiple `Board`. A `Board` consist of 4 columns by default, whereas each `Column` consist of `Card`.

- Create new project by clicking the `+ Project` and enter the project name. The project name should be unique.
- Create a new board by clicking the `+ Board` and enter board name should be unique in the same `Project`.

## 🛠️ Under the Hood

- Built with **Dear ImGui** for smooth, immediate-mode UI.  
- Stores all board data in **SQLite** locally relative to the .exe path, ensuring both speed and reliability.  

---

## 🚧 Upcoming Enhancements

- Search and filter cards.  
- Color labels and priorities.  
- Statistics.
- Keyboard shortcuts for faster navigation.  
- Export/Import

---

💡 *The Kanban feature is still evolving. Feedback and suggestions are welcome to make it more powerful and intuitive.*

## Related Links
- [Features Overview](Features.md)  
- [Report an Issue](https://github.com/alviansm/Potensio-CE/issues) 
