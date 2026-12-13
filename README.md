# ExamGen AI: RAG-Based Question Paper Generator

ExamGen AI is a full-stack Generative AI application that generates customized question papers from uploaded syllabus documents using Retrieval-Augmented Generation (RAG), Large Language Models (LLMs), OCR, and document processing techniques.

## 🚀 Features

### Core Features

- Generate question papers from syllabus documents.
- Support for MCQ, Short Answer, Long Answer, and Mixed question formats.
- Difficulty selection: Easy, Medium, Hard.
- PDF export functionality.
- Editable generated question papers.
- Answer key generation.

### AI Features

- Retrieval-Augmented Generation (RAG)
- LLM-powered question generation
- OCR-based text extraction from images
- AI-powered question solving assistant

### File Support

- PDF files
- DOCX files
- TXT files
- Image files (OCR)

### Authentication

- JWT Authentication
- Email OTP Verification
- Secure Password Hashing using BCrypt

### Additional Features

- User paper generation history
- Responsive UI
- Modern React-based frontend
- SQLite database integration

---

## 🛠️ Tech Stack

### Frontend

- React.js
- Vite
- Framer Motion
- Lucide React

### Backend

- Node.js
- Express.js

### Database

- SQLite

### AI & Processing

- Groq SDK
- Retrieval-Augmented Generation (RAG)
- Tesseract OCR
- PDF-Parse
- Mammoth

### Authentication

- JWT
- BCrypt
- Brevo Email OTP

---

## 📂 Project Structure

```text
ExamGen-AI-RAG-Based-Question-Paper-Generator/
│
├── client/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── server/
│   ├── server.js
│   ├── package.json
│   └── settings.example.json
│
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/karthik020903/ExamGen-AI-RAG-Based-Question-Paper-Generator.git
```

### Backend

```bash
cd server
npm install
npm start
```

### Frontend

```bash
cd client
npm install
npm run dev
```

---

## 🔑 Configuration

Create a `settings.json` file inside the `server` folder:

```json
{
  "GROQ_API_KEY": "YOUR_GROQ_API_KEY",
  "BREVO_API_KEY": "YOUR_BREVO_API_KEY",
  "JWT_SECRET": "YOUR_SECRET_KEY",
  "PORT": 3000
}
```

---

## 📖 Usage

1. Register/Login using Email OTP.
2. Upload a syllabus file.
3. Select difficulty level and question type.
4. Generate a question paper.
5. Export the generated paper as PDF.
6. View previously generated papers from history.
7. Use the AI Solver for question explanations.

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|----------|----------|-------------|
| POST | `/api/signup` | User Registration |
| POST | `/api/login` | User Login |
| POST | `/api/verify-otp` | OTP Verification |
| POST | `/api/generate-paper` | Generate Question Paper |
| POST | `/api/solve` | AI Question Solver |
| GET | `/api/history` | Fetch Generated Papers |

---

## 👨‍💻 Author

**Karthik Thammanaveni**

GitHub:
https://github.com/karthik020903

---

## 📜 License

MIT License
