# Todo App - A Beginner's Guide from PHP to Modern Web Development

Welcome! This guide is written specifically for developers coming from PHP background who want to understand how modern web applications work. I'll explain everything step by step, comparing concepts to what you already know from PHP.

## 🎯 What This App Does
This is a simple todo application where you can:
- Add new tasks (like a digital to-do list)
- Mark tasks as complete/incomplete
- Edit existing tasks
- Delete tasks
- All data is saved in a database (like MySQL, but using SQLite)

## 🏗️ Architecture Overview (PHP vs Modern Stack)

### Traditional PHP Setup
```
Browser → Apache/Nginx → PHP → MySQL → PHP → HTML → Browser
```

### Modern Next.js Setup
```
Browser → Next.js Server → API Routes → Prisma → SQLite → JSON → React → Browser
```

**Key Differences:**
- **PHP**: Server renders HTML and sends it to browser
- **Next.js**: Browser gets JSON data, React builds the interface dynamically
- **PHP**: Each page is a separate file
- **Next.js**: Single-page application that updates without page reloads

## 📁 Project Structure Explained

Think of this like a PHP project, but organized differently:

```
todo-app/
├── app/                    # Like your public_html/ folder
│   ├── api/todos/         # Like PHP API endpoints (but cleaner)
│   ├── globals.css        # Like your CSS files
│   ├── layout.tsx         # Like a template/header file
│   └── page.tsx           # Like index.php
├── components/            # Like PHP includes/templates
│   ├── todo/             # Todo-specific components
│   └── ui/               # Reusable UI components (like Bootstrap)
├── prisma/               # Like your SQL schema files
├── package.json          # Like composer.json but for JavaScript
└── tsconfig.json         # Like php.ini but for TypeScript
```

## 🧰 Technology Stack Explained

### 1. **Next.js** (The Framework)
- **What it is**: Like Laravel but for JavaScript
- **Purpose**: Handles routing, server-side rendering, and builds your app
- **PHP Equivalent**: Think of it as a combination of Laravel + Blade templates

### 2. **TypeScript** (The Language)
- **What it is**: JavaScript with type checking (like PHP's type hints)
- **Purpose**: Catches errors before runtime
- **PHP Equivalent**: PHP 7+ type declarations

### 3. **Tailwind CSS** (Styling)
- **What it is**: Utility-first CSS framework
- **Purpose**: Style components without writing custom CSS
- **PHP Equivalent**: Like using Bootstrap classes, but more flexible

### 4. **Prisma** (Database ORM)
- **What it is**: Database toolkit and ORM
- **Purpose**: Talks to database without writing SQL
- **PHP Equivalent**: Like Eloquent ORM in Laravel

### 5. **SQLite** (Database)
- **What it is**: Lightweight database (no server needed)
- **Purpose**: Stores your todo data
- **PHP Equivalent**: Like MySQL but simpler

## 🚀 Getting Started (Step by Step)

### 1. Install Dependencies
```bash
npm install
```
**PHP Equivalent**: Like running `composer install`

### 2. Set Up Database
```bash
npm run db:push
```
**PHP Equivalent**: Like running your SQL migrations

### 3. Start Development Server
```bash
npm run dev
```
**PHP Equivalent**: Like starting Apache with `php artisan serve`

### 4. Open Your Browser
Visit: http://localhost:3001 (or 3000 if available)

## 📊 Database Schema (Like SQL Tables)

```prisma
model Todo {
  id          Int      @id @default(autoincrement())  // Like AUTO_INCREMENT
  title       String                                // VARCHAR(255)
  description String?                               // TEXT, can be NULL
  completed   Boolean  @default(false)              // BOOLEAN, default false
  createdAt   DateTime @default(now())              // TIMESTAMP
  updatedAt   DateTime @updatedAt                   // Auto-updated timestamp
}
```

**PHP Equivalent**: This creates a `todos` table with these columns.

## 🔌 API Endpoints (Like PHP Routes)

### GET `/api/todos`
- **Purpose**: Get all todos
- **PHP Equivalent**: `GET /api/todos.php`
- **Returns**: JSON array of todos

### POST `/api/todos`
- **Purpose**: Create new todo
- **PHP Equivalent**: `POST /api/create-todo.php`
- **Receives**: JSON with title and description

### PUT `/api/todos/[id]`
- **Purpose**: Update existing todo
- **PHP Equivalent**: `PUT /api/update-todo.php?id=1`
- **Receives**: JSON with updated data

### DELETE `/api/todos/[id]`
- **Purpose**: Delete todo
- **PHP Equivalent**: `DELETE /api/delete-todo.php?id=1`

## 🧩 Components Explained (Like PHP Includes)

### 1. **TodoForm Component** (`components/todo/TodoForm.tsx`)
**PHP Equivalent**: Like a form include file
```php
<!-- PHP way -->
<form action="create-todo.php" method="POST">
    <input type="text" name="title">
    <textarea name="description"></textarea>
    <button type="submit">Add Todo</button>
</form>
```

**React way**: The form submits via JavaScript (AJAX) without page reload

### 2. **TodoList Component** (`components/todo/TodoList.tsx`)
**PHP Equivalent**: Like a foreach loop displaying todos
```php
<!-- PHP way -->
<?php foreach($todos as $todo): ?>
    <div class="todo-item">
        <input type="checkbox" <?= $todo['completed'] ? 'checked' : '' ?>>
        <span><?= $todo['title'] ?></span>
    </div>
<?php endforeach; ?>
```

**React way**: Same concept, but updates happen instantly without page reload

## 🔄 Data Flow (How Everything Connects)

1. **User clicks "Add Todo"**
2. **React component** sends POST request to `/api/todos`
3. **API route** receives data and saves to database via Prisma
4. **Database** stores the new todo
5. **React component** updates the UI instantly
6. **User sees** the new todo without page refresh

## 🎨 Styling with Tailwind CSS

Instead of writing CSS like:
```css
.todo-item {
    background-color: white;
    padding: 1rem;
    border-radius: 0.5rem;
    box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}
```

We use utility classes:
```html
<div class="bg-white p-4 rounded-lg shadow-sm">
```

## 📝 TypeScript Types (Like PHP Classes)

```typescript
interface Todo {
    id: number;
    title: string;
    description?: string;  // ? means optional (like = null in PHP)
    completed: boolean;
    createdAt: Date;
    updatedAt: Date;
}
```

**PHP Equivalent**:
```php
class Todo {
    public int $id;
    public string $title;
    public ?string $description;
    public bool $completed;
    public DateTime $createdAt;
    public DateTime $updatedAt;
}
```

## 🛠️ Development Commands

| Command | Purpose | PHP Equivalent |
|---------|---------|----------------|
| `npm run dev` | Start development server | `php artisan serve` |
| `npm run build` | Build for production | `composer install --optimize` |
| `npm run start` | Start production server | `php -S localhost:8000` |
| `npm run db:push` | Update database schema | `php artisan migrate` |
| `npm run db:studio` | Database GUI | `phpMyAdmin` |

## 🐛 Common Issues and Solutions

### 1. **Port Already in Use**
If you see "Port 3000 is in use", the app will automatically use port 3001.

### 2. **Database Issues**
If todos don't save, check:
- Database file exists: `todo-app/dev.db`
- Run `npm run db:push` again

### 3. **Missing Dependencies**
If you see module errors, run:
```bash
npm install
```

## 📚 Learning Resources

### For PHP Developers:
1. **React vs PHP**: Think of React components like PHP templates, but interactive
2. **API Routes**: Like PHP endpoints, but with automatic JSON handling
3. **State Management**: Like PHP sessions, but client-side
4. **Props**: Like passing variables to PHP includes

### Next Steps:
1. Try modifying the TodoForm to add priority levels
2. Add due dates to todos
3. Implement filtering (completed/incomplete/all)
4. Add user authentication (like PHP login systems)

## 🤔 Quick FAQ

**Q: Where is the database file?**
A: `todo-app/dev.db` (SQLite file, like a portable MySQL database)

**Q: How do I reset the database?**
A: Delete `dev.db` and run `npm run db:push`

**Q: Can I use MySQL instead?**
A: Yes! Change the database URL in `.env` to use MySQL

**Q: Where are the routes defined?**
A: In the `app/` folder, file structure = route structure

---

This app demonstrates modern web development concepts while keeping things simple. Start by playing with the app, then explore the code to understand how everything connects!