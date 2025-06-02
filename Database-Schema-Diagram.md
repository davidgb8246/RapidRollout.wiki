## 📋 **Database Schema Diagram (Relational Design)**

### **Table: `user_profile`**

| Column Name | Data Type             | Constraints                         |
| ----------- | --------------------- | ----------------------------------- |
| id          | UUID                  | Primary Key                         |
| user\_id    | FK to `auth_user(id)` | Unique, Not Null, CASCADE on delete |

---

### **Table: `project`**

| Column Name         | Data Type                | Constraints                 |
| ------------------- | ------------------------ | --------------------------- |
| id                  | UUID                     | Primary Key                 |
| profile\_id         | FK to `user_profile(id)` | Not Null, CASCADE on delete |
| name                | VARCHAR(255)             | Nullable                    |
| repository\_url     | VARCHAR(255)             | Not Null                    |
| encrypted\_secret   | BYTEA                    | Nullable                    |
| encrypted\_ssh\_key | BYTEA                    | Nullable                    |
| initialized         | BOOLEAN                  | Default `false`             |

---

### **Table: `deployment`**

| Column Name | Data Type           | Constraints                                                                          |
| ----------- | ------------------- | ------------------------------------------------------------------------------------ |
| id          | UUID                | Primary Key                                                                          |
| project\_id | FK to `project(id)` | Not Null, CASCADE on delete                                                          |
| commit\_id  | VARCHAR(40)         | Nullable                                                                             |
| commit\_url | VARCHAR(255)        | Not Null                                                                             |
| status      | VARCHAR(20)         | Not Null, Default `'in_progress'`, Check in `['in_progress', 'completed', 'failed']` |
| created\_at | TIMESTAMP           | Auto now add                                                                         |
| updated\_at | TIMESTAMP           | Auto now                                                                             |

---

### **Table: `deployment_status_message`**

| Column Name    | Data Type              | Constraints                 |
| -------------- | ---------------------- | --------------------------- |
| id             | UUID                   | Primary Key                 |
| deployment\_id | FK to `deployment(id)` | Not Null, CASCADE on delete |
| message        | TEXT                   | Not Null                    |
| timestamp      | TIMESTAMP              | Auto now add                |

---

### **Table: `private_file`**

| Column Name | Data Type           | Constraints                                                                        |
| ----------- | ------------------- | ---------------------------------------------------------------------------------- |
| id          | UUID                | Primary Key                                                                        |
| project\_id | FK to `project(id)` | Not Null, CASCADE on delete                                                        |
| content     | BYTEA               | Nullable                                                                           |
| filename    | VARCHAR(255)        | Not Null                                                                           |
| filepath    | VARCHAR(1024)       | Nullable                                                                           |
| fileperms   | VARCHAR(3)          | Default `'600'`                                                                    |
| file\_type  | VARCHAR(20)         | Not Null, Default `'DEFAULT'`, Check in `['DEFAULT', 'ENV', 'AFTER_START_SCRIPT']` |
| created\_at | TIMESTAMP           | Auto now add                                                                       |
| updated\_at | TIMESTAMP           | Auto now                                                                           |

---

### 🔗 **Relationships Summary**

* `UserProfile.user` → One-to-One → `User`
* `Project.profile` → Many-to-One → `UserProfile`
* `Deployment.project` → Many-to-One → `Project`
* `DeploymentStatusMessage.deployment` → Many-to-One → `Deployment`
* `PrivateFile.project` → Many-to-One → `Project`