# 🔒 SecureStego – Secure Image Steganography with Encryption
## 📖 Overview

**SecureStego** is a secure image steganography application that combines **AES encryption** with **Least Significant Bit (LSB) steganography** to securely hide confidential messages inside images.

The application encrypts the message before embedding it into an image, ensuring that even if hidden data is extracted, it remains unreadable without the correct password.

This project demonstrates the practical implementation of cryptography and steganography for secure communication.

---

## ✨ Features

- 🔐 AES Encryption for secure message protection
- 🖼️ LSB Image Steganography
- 🔑 Password-Protected Message Extraction
- 📤 Encode Secret Messages into Images
- 📥 Decode Hidden Messages from Images
- 🖥️ User-Friendly Web Interface
- ⚡ Fast Image Processing
- 📱 Responsive Design
- 🛡️ Secure Data Handling

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Backend Development |
| Flask | Web Framework |
| OpenCV | Image Processing |
| NumPy | Pixel Manipulation |
| Cryptography | AES Encryption |
| HTML5 | Frontend |
| CSS3 | Styling |
| JavaScript | Client-side Validation |

---

## 📂 Project Structure

```text
SecureStego/
│
├── app.py
├── requirements.txt
├── README.md
│
├── static/
│   ├── css/
│   ├── js/
│   ├── uploads/
│   └── output/
│
├── templates/
│   ├── index.html
│   ├── encode.html
│   ├── decode.html
│   └── result.html
│
├── steganography/
│   ├── encode.py
│   ├── decode.py
│   ├── crypto.py
│   └── utils.py
│
└── screenshots/
```

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/SecureStego.git
cd SecureStego
```

### Create Virtual Environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
python app.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

---

## 📌 Usage

### Encode a Message

1. Upload an image.
2. Enter the secret message.
3. Enter a password.
4. Click **Encode**.
5. Download the generated stego image.

### Decode a Message

1. Upload the stego image.
2. Enter the correct password.
3. Click **Decode**.
4. View the decrypted message.

---

## 🔐 Security Workflow

```text
Plain Message
      │
      ▼
 AES Encryption
      │
      ▼
Encrypted Message
      │
      ▼
LSB Steganography
      │
      ▼
 Stego Image
```

Decoding Process

```text
Stego Image
      │
      ▼
LSB Extraction
      │
      ▼
Encrypted Data
      │
      ▼
AES Decryption
      │
      ▼
Original Message
```

---

## 📸 Screenshots

Add your screenshots inside the `screenshots` folder.

```markdown
![Home](screenshots/home.png)

![Encode](screenshots/encode.png)

![Decode](screenshots/decode.png)

![Result](screenshots/result.png)
```

---

## 📦 Requirements

```text
Flask
opencv-python
numpy
cryptography
Pillow
```

Install all dependencies using:

```bash
pip install -r requirements.txt
```

---

## 🧪 Testing

- ✅ Encode Secret Messages
- ✅ Decode Hidden Messages
- ✅ Password Verification
- ✅ Invalid Image Detection
- ✅ Empty Input Validation
- ✅ Large Message Handling

---

## 🚀 Future Enhancements

- User Authentication
- Drag & Drop Image Upload
- Video Steganography
- Audio Steganography
- QR Code Integration
- Cloud Deployment
- AI-Based Steganalysis Detection
- End-to-End Secure File Sharing
- Message Integrity Verification

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.

2. Create a new branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push to GitHub.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👩‍💻 Author

🎓 BCA Student  
🛡️ Cybersecurity Enthusiast  
💻 Python & Web Developer

---

## ⭐ Support

If you found this project helpful:

- ⭐ Star this repository
- 🍴 Fork the repository
- 🐞 Report bugs
- 💡 Suggest new features

---

# 💙 SecureStego

> **"Protecting confidential information through the power of encryption and steganography."**
