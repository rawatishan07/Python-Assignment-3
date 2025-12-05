# 📚 Library Inventory Manager (CRISP-DM Analysis)

This project is a Command-Line Interface (CLI) application designed to manage a library's book inventory. While not a traditional data mining project, it follows the **CRISP-DM methodology** by clearly defining the business need, data structure, processing logic, and deployment method.

---

## 1. Business Understanding (The Goal)

The primary objective is to create a robust system for **tracking and managing library assets (books)**. This includes:
* Adding new books to the inventory.
* Searching for books by title or ISBN.
* Updating the **status** of a book (**"available"** or **"issued"**) when it is checked out or returned.
* Ensuring **data persistence** so the inventory state is saved between sessions.

---

## 2. Data Understanding and Preparation

### 📂 Data Model (`book.py`)
The fundamental unit of data is the **Book** object, which contains the following attributes:

| Attribute | Data Type | Role |
| :--- | :--- | :--- |
| `title` | String | Book name |
| `author` | String | Book author |
| `isbn` | String | **Unique Identifier (Primary Key)** |
| `status` | String | **Categorical Data** (`"available"` or `"issued"`) |

### ✨ Data Preparation and Storage (`inventory.py`)
* **Storage Mechanism:** The inventory is stored persistently as a JSON file (`library.json`).
* **Serialization:** `Book` objects are converted to dictionaries (`to_dict()`) before saving to JSON (`save_books`).
* **Deserialization:** Dictionaries are converted back into `Book` objects when the data is loaded (`load_books`).
* **Data Validation:** The system checks for and prevents the addition of books with **duplicate ISBNs**, ensuring data integrity.

---

## 3. Modeling and Evaluation (The Logic)

The **LibraryInventory** class acts as the central data model and processing layer, defining the core operations of the system.

### 🔍 Key Functions:
* **Search/Retrieval:** Efficiently finds books by `title` (partial, case-insensitive match) or exact `isbn`.
* **Transaction Logic:**
    * **Issue:** Changes the book's status to **"issued"** only if it is currently **"available"**.
    * **Return:** Changes the book's status back to **"available"**.
* **Evaluation:** The `display_all()` function and search results provide a direct way to **evaluate** the current state of the inventory.

### 🛡️ Auditing and Exception Handling (`inventory.py` & `cli.py`)
* **Logging:** Basic logging to a file (`library.log`) is implemented. This is crucial for auditing and debugging, capturing:
    * `INFO` for successful actions (e.g., Book added, Database loaded).
    * `WARNING` for failed attempts (e.g., Duplicate ISBN entry).
    * `ERROR` for critical failures (e.g., Save/Load errors, Corrupted JSON).
* **Input Handling:** The CLI includes `try...except` blocks to handle unexpected user inputs and runtime errors.

---

## 4. Deployment (Usage)

### ⚙️ Prerequisites
1.  Ensure you have Python installed (version 3.x is assumed).
2.  The files must be structured correctly (e.g., `inventory.py` and `book.py` should be importable by `cli.py`).

### 🚀 Execution
Run the main interface script from your terminal:

```bash
python cli.py
