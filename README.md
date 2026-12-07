## **🍎 Fruits App – Route Chart**

 | Route name | HTTP method | URL                     | Purpose                         | CRUD   | Mongoose method             | Response                       |
 | ---------- | ----------- | ----------------------- | ------------------------------- | ------ | --------------------------- | ------------------------------ |
 | Home       | `GET`       | `/`                     | Display the homepage            | —      | —                           | Render `home.ejs`              |
 | New        | `GET`       | `/fruits/new`           | Display a form to add a fruit   | —      | —                           | Render `new.ejs`               |
 | Create     | `POST`      | `/fruits`               | Add a new fruit to the database | Create | `Fruit.create()`            | Redirect to `/fruits`          |
 | Index      | `GET`       | `/fruits`               | Display all fruits              | Read   | `Fruit.find()`              | Render `index.ejs`             |
 | Show       | `GET`       | `/fruits/:fruitId`      | Display a specific fruit        | Read   | `Fruit.findById()`          | Render `show.ejs`              |
 | Delete     | `DELETE`    | `/fruits/:fruitId`      | Delete a specific fruit         | Delete | `Fruit.findByIdAndDelete()` | Redirect to `/fruits`          |
 | Edit       | `GET`       | `/fruits/:fruitId/edit` | Display a form to edit a fruit  | Read   | `Fruit.findById()`          | Render `edit.ejs`              |
 | Update     | `PUT`       | `/fruits/:fruitId`      | Update a specific fruit         | Update | `Fruit.findByIdAndUpdate()` | Redirect to `/fruits/:fruitId` |

> 💡 Notice a pattern: All of our `GET` routes render an EJS page. All of our routes that change the database redirect the user to another route.
