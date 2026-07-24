# 🔒 Image Steganography using Python

A desktop application that securely hides secret text messages inside images using the **Least Significant Bit (LSB) Steganography** technique. The application is built using **Python**, **Tkinter**, and **Pillow**, providing an easy-to-use graphical interface for encoding and decoding hidden messages.

---

## 📌 Features

- Hide secret text inside PNG images.
- Decode hidden messages from encoded images.
- User-friendly graphical interface using Tkinter.
- Secure message embedding using the LSB algorithm.
- Save encoded images without affecting image quality noticeably.
- Supports PNG, JPG, and JPEG image selection.
- Simple and lightweight desktop application.

---

## 🛠️ Technologies Used

- Python 3.x
- Tkinter (GUI)
- Pillow (PIL)
- OS Module

---

## 📂 Project Structure

```
Image-Steganography/
│
├── img.py                 # Main application
├── README.md              # Project documentation
├── requirements.txt       # Required Python libraries
└── sample_images/         # Sample images (optional)
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/Harinath1512/Image-Steganography.git
```

### Navigate to the Project Folder

```bash
cd Image-Steganography
```

### Install Required Packages

```bash
pip install pillow
```

Tkinter comes pre-installed with most Python installations.

---

## ▶️ Run the Application

```bash
python img.py
```

---

## 🖥️ How It Works

### Encoding

1. Launch the application.
2. Click **Encode**.
3. Select an image.
4. Enter the secret message.
5. Save the encoded image.

### Decoding

1. Launch the application.
2. Click **Decode**.
3. Select the encoded image.
4. The hidden message is displayed on the screen.

---

## 🔍 Algorithm Used

The application uses **Least Significant Bit (LSB) Steganography**.

### Steps

1. Convert the secret message into binary.
2. Read the pixels of the selected image.
3. Replace the least significant bit of pixel values with the message bits.
4. Mark the final character using a stop flag.
5. Save the new encoded image.
6. During decoding, extract the least significant bits until the stop flag is found.

---

## 📸 Screenshots
## 📸 Screenshots

### 🏠 Home Screen

![Home](screenshots/home.png)

### 🔐 Encode Screen

![Encode](screenshots/encode.png)

### 🖼️ Selected Image

![Selected Image](screenshots/selected_image.png)

### ✍️ Enter Secret Message

![Message](screenshots/message.png)

### 💾 Save Encoded Image

![Save](screenshots/save.png)

### 🔓 Decode Screen

![Decode](screenshots/decode.png)

### 📄 Hidden Message Output

![Output](screenshots/output.png)

Example:

```
screenshots/
│
├── home.png
├── encode.png
└── decode.png
```

---

## 📦 Requirements

- Python 3.8+
- Pillow

Install dependencies:

```bash
pip install pillow
```

---

## 🚀 Future Enhancements

- Hide complete files inside images.
- Password-protected encryption.
- AES encryption before embedding.
- Drag-and-drop image support.
- Dark mode interface.
- Support for hiding images inside images.
- Support for audio and video steganography.

---

## 📚 Applications

- Secure communication
- Digital watermarking
- Confidential data sharing
- Cybersecurity education
- Information hiding

---

## 👨‍💻 Author

**Harinath Eega**

B.Tech (Artificial Intelligence & Machine Learning)

GitHub: https://github.com/Harinath1512

LinkedIn: https://linkedin.com/in/harinatheega

---

## 📄 License

This project is licensed under the MIT License.

Feel free to use, modify, and distribute this project for educational and personal purposes.

---

## ⭐ Support

If you found this project useful,

⭐ Star this repository

🍴 Fork the repository

🛠️ Contribute by submitting pull requests.
