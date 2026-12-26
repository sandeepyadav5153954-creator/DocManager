# 📂 Smart PDF Document Manager

A web-based PDF document management application built with **Python and Streamlit** to simplify uploading, organizing, searching, and accessing PDF documents.

The application allows users to store PDF documents along with tags, descriptions, and lecture dates, making document management easier and more efficient. It also includes a search interface and an analytics dashboard for exploring stored document data.

🔗 **Live Demo:** [Smart PDF Document Manager](https://docmanager-kwqcvchvgs25fadbgbrgua.streamlit.app/)
Note: The application may take 15–20 seconds to wake up if it has been idle on Streamlit Community Cloud.

💻 **GitHub Repository:** [DocManager](https://github.com/sandeepyadav5153954-creator/DocManager)

---

## ✨ Features

- **📤 PDF Upload:** Upload PDF documents through an interactive web interface.
- **🏷️ Tag Management:** Add comma-separated tags to categorize and organize documents.
- **📝 Document Description:** Store descriptions and additional information for uploaded documents.
- **📅 Lecture Date:** Associate documents with an optional lecture date.
- **🔍 Search by Tag:** Find documents using their associated tags.
- **🗓️ Search by Date:** Retrieve documents based on a specific date.
- **📄 Document Preview:** View document thumbnails and associated metadata in search results.
- **📖 Open Documents:** Access documents directly from the search results.
- **📊 Analytics Dashboard:** Explore document-related statistics and visualizations.
- **🗄️ Database Management:** Store document information using SQLite and manage stored records through the admin interface.
- **🖥️ Interactive Interface:** A clean and user-friendly application built with Streamlit.

---

## 📸 Application Screenshots

### 1. PDF Upload Interface

Upload PDF documents and provide tags, descriptions, and lecture dates.

![PDF Upload Interface](screenshots/upload.png)

### 2. Search & View Documents

Search documents by tags or dates and view matching results with document information and previews.

![Search and View Interface](screenshots/search.png)

### 3. Analytics Dashboard

Explore document statistics and visual insights through the analytics interface.

![Analytics Dashboard](screenshots/analytics.png)

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application framework and UI |
| SQLite | Database management and storage |
| Pandas | Data manipulation and analysis |
| Data Visualization | Displaying analytical insights |
| OOP | Structuring application components and logic |
| Git & GitHub | Version control and source code management |

---

## 📁 Project Structure

```text
DocManager/
│
├── app/
│   └── main.py
│
├── core/
│   ├── analytics.py
│   ├── file_manager.py
│   ├── models.py
│   ├── reader.py
│   ├── services.py
│   └── thumbnail.py
│
├── db/
│   └── database.py
│
├── storage/
│
├── .gitignore
├── pyproject.toml
├── requirements.txt
│
└── README.md
```

---

## ⚙️ Installation and Setup

Follow these steps to run the application locally.

### 1. Clone the Repository

```bash
git clone https://github.com/sandeepyadav5153954-creator/DocManager.git
```

### 2. Navigate to the Project Directory

```bash
cd DocManager
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
streamlit run app/main.py
```

The application will start locally. Open the URL displayed in your terminal, usually:

```text
http://localhost:8501
```

---

## 📖 How to Use

1. Open the application using the live demo or run it locally.
2. Navigate to the **Upload** tab.
3. Select a PDF document to upload.
4. Add relevant tags, a description, and an optional lecture date.
5. Submit the document using the Upload button.
6. Navigate to **Search & View**.
7. Search for documents using tags or dates.
8. View the matching document details and thumbnails.
9. Click the Open button to access a document.
10. Explore the **Analytics** tab to view document-related insights.

---

## 🗄️ Database

The application uses **SQLite** to manage document records.

The database is responsible for storing and retrieving document-related information, supporting the application's upload, search, and management functionality.

---

## 🌐 Deployment

The application is deployed using **Streamlit Community Cloud**.

- Live Application: [Smart PDF Document Manager](https://docmanager-kwqcvchvgs25fadbgbrgua.streamlit.app/)
- GitHub Source Code: [DocManager Repository](https://github.com/sandeepyadav5153954-creator/DocManager)

---

## 🔮 Future Improvements

- Implement user authentication and role-based access control.
- Add full-text search within PDF documents.
- Introduce advanced filtering and sorting options.
- Improve cloud-based file storage and database persistence.
- Add document download and sharing functionality.
- Enhance analytics with more interactive visualizations.
- Add AI-powered document summarization and question answering.

---

## 👨‍💻 Author

**Sandeep Yadav**

MSc Mathematics and Scientific Computing | Aspiring Data Scientist 

- GitHub: [sandeepyadav5153954-creator](https://github.com/sandeepyadav5153954-creator)
- LinkedIn: [Add your LinkedIn profile](https://www.linkedin.com/)

---

## ⭐ Support

If you find this project interesting, consider giving the repository a ⭐ on GitHub!

