# 🔐 Managing Sensitive Files

RapidRollout allows you to manage **private files** that are essential for deployment—like environment files, configuration files, and custom post-deployment scripts. These files are securely stored and automatically placed in your server’s filesystem during deployments.

---

## 📁 File Attributes

When adding a sensitive file, you'll define the following fields:

| Field         | Description                                                                 |
|---------------|-----------------------------------------------------------------------------|
| **Filename**  | Name of the file to be created (e.g., `.env`, `nginx.conf`)                |
| **Filepath**  | Where the file will be saved (see [Path Behavior](#-path-behavior) below)   |
| **Content**   | The actual content of the file                                              |
| **Permissions** | File permissions in **Linux numeric format** (e.g., `644`, `600`, `755`) |
| **File Type** | Select one of: `default`, `env`, `after-start-script`                      |

---

## 📂 File Types Explained

| Type                  | Purpose                                                                 |
|-----------------------|-------------------------------------------------------------------------|
| `default`             | Regular file, copied before startup                                     |
| `env`                 | Environment file, e.g., `.env` files for apps                          |
| `after-start-script`  | A shell script that runs after the container has started (optional)     |

---

## 📌 Path Behavior

RapidRollout supports **two ways** of defining where your file will be placed:

### 🔧 Relative Path (Project-Scoped)

If you use a regular relative path like `frontend/`, RapidRollout will place the file inside your project’s directory:

```
/home/<SystemName>/<RepositoryName>/<your_relative_path>/<filename>
```

📦 **Example:**

- **System Name:** `test-e113df61`
- **Repository Name:** `CoolRepo`
- **Filepath:** `frontend/`
- **Filename:** `test`

✅ The file will be saved as:

```
/home/test-e113df61/CoolRepo/frontend/test
```

With the content and permissions you specify.

---

### 🛠️ Absolute Path with `:root:`

To place the file anywhere on the system (outside the project folder), prefix the filepath with `:root:`.

📦 **Example:**

- **Filepath:** `:root:/etc/nginx/sites-available/`
- **Filename:** `test`

✅ The file will be saved at:

```
/etc/nginx/sites-available/test
```

⚠️ **Note:** Use this only if you know the system paths and have appropriate permissions.

---

## 💾 When Are Private Files Saved?

Private files are saved (written to disk) in the following cases:

- During **deployments** (automatic after each push event).
- When a **project rebuild** is triggered.
- On **manual resave** of the private files from the project management interface.

---

## 🧪 Best Practices

- Keep `.env` files and private keys secure.
- Only use `:root:` for files that truly need to live outside the project folder.
- Use `600` or `644` for private files to prevent unauthorized access.
- After-start scripts must be valid shell scripts (`bash`, `sh`).
