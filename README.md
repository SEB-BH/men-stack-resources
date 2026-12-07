## **🍎 Fruits App – Route Chart**

| # | Route name | HTTP method | URL                     | Purpose                         | CRUD   | Mongoose method             | Response                       |
| - | ---------- | ----------- | ----------------------- | ------------------------------- | ------ | --------------------------- | ------------------------------ |
| 1 | Home       | `GET`       | `/`                     | Display the homepage            | —      | —                           | Render `home.ejs`              |
| 2 | New        | `GET`       | `/fruits/new`           | Display a form to add a fruit   | —      | —                           | Render `new.ejs`               |
| 3 | Create     | `POST`      | `/fruits`               | Add a new fruit to the database | Create | `Fruit.create()`            | Redirect to `/fruits`          |
| 4 | Index      | `GET`       | `/fruits`               | Display all fruits              | Read   | `Fruit.find()`              | Render `index.ejs`             |
| 5 | Show       | `GET`       | `/fruits/:fruitId`      | Display a specific fruit        | Read   | `Fruit.findById()`          | Render `show.ejs`              |
| 6 | Delete     | `DELETE`    | `/fruits/:fruitId`      | Delete a specific fruit         | Delete | `Fruit.findByIdAndDelete()` | Redirect to `/fruits`          |
| 7 | Edit       | `GET`       | `/fruits/:fruitId/edit` | Display a form to edit a fruit  | Read   | `Fruit.findById()`          | Render `edit.ejs`              |
| 8 | Update     | `PUT`       | `/fruits/:fruitId`      | Update a specific fruit         | Update | `Fruit.findByIdAndUpdate()` | Redirect to `/fruits/:fruitId` |

> 💡 Notice a pattern: All of our `GET` routes render an EJS page. All of our routes that change the database redirect the user to another route.
