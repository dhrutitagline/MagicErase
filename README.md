# 🪄 MagicErase: Object Removal Tool

MagicErase is a deep learning–based **object removal tool** (similar to Magic Eraser).  
Upload an image and a mask → The masked object is removed and replaced with a realistic background.  

---

## ✨ Features
- Remove unwanted objects from photos
- Realistic inpainting using deep learning
- Gradio web app for easy testing
- Works on **CPU** (slower) or **GPU** (faster)

---

## ⚙️ Installation

Clone the repository:
```bash
git clone https://github.com/your-username/magicerase.git
cd magicerase
```

## Create and activate a virtual environment:
```bash
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows
```

## Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### Run the Gradio app:
```bash
python app.py
```
Open the link in your browser (default: http://127.0.0.1:7860).


## 📂 Project Structure
```bash
├── app.py # Main entrypoint (Gradio app)
├── model.py # Model loading / inference code
├── pipeline_objectclear.py # ObjectClear pipeline logic
├── utils.py # Helper utilities
├── requirements.txt # Python dependencies
├── README.md # Project documentation
├── .gitignore # Ignore cache/venv files
├── .gitattributes # (optional) Line-ending & file handling rules
├── app/ # App-related scripts
├── examples/ # Example input/mask/output images
├── tools/ # Extra tools/utilities
```