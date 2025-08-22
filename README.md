# 🪄 Object Removal

Object-Removal is a deep learning–based **object removal tool**.  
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
git clone https://github.com/dhrutitagline/Object-Removal.git
cd Object-Removal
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

## 🖼️ Usage
### Run on CPU
```bash
python object_removal_cpu.py
```

### Run on GPU
```bash
python object_removal_gpu.py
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
├── object_removal_cpu.py #for CPU
├── object_removal_gpu.py #for GPU
├── examples/ # Example input/mask/output images
├── tools/ # Extra tools/utilities
```