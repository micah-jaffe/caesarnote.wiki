```javascript
{
  entities: {
    users: {
      5: {
        id: 5,
        username: "noteman",
        email: "noteman@gmail.com",
        notebookIds: [1, 2],
        noteIds: [5, 8, 9],
        tagIds: [100]
      },
      34: {
        id: 34,
        username: "julius",
        email: "julius@gmail.com",
        notebookIds: [90],
        noteIds: [1],
        tagIds: [20, 21, 22]
      }
    }
    notebooks:
    notes:
    tags:
  },
  ui: {
    loading: true/false
    theme: dark/light (bonus)
    modal: null/deleteNote/encryptNote (bonus)
    fullscreen: true/false
  }
  errors: {
    login: ["Invalid credentials"]
  }
  session: {
    currentUserId: 5
  }
}
```