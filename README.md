# VITYARTHI-project
Project report for my flipped course in VIT
# ✍️ Vityarthi – Vision-Based Handwritten Text Detection

## 📌 Overview
Vityarthi is a deep learning-based system designed to detect and recognize handwritten text from images. It combines Computer Vision (CV) and Natural Language Processing (NLP) techniques to convert handwritten content into clean, machine-readable text.

The system leverages Transformer-based OCR models (TrOCR) to achieve better accuracy compared to traditional approaches.

---

## 🚀 Features
- Handwritten text detection from images  
- Image preprocessing (noise removal, binarization, etc.)  
- OCR-based text extraction  
- NLP-based text refinement  
- Performance evaluation with graphs and metrics  

---

## 🧠 Technologies Used
- Python  
- PyTorch  
- Hugging Face Transformers  
- TrOCR (Transformer-based OCR)  
- Tesseract OCR  
- Pillow  
- Matplotlib  

---

## 📂 Dataset
IAM Handwriting Dataset  
- Contains diverse handwriting samples  
- Includes ground truth labels  
- ~1000 samples used  

---

## ⚙️ How It Works

1. Input Image  
2. Image Preprocessing  
   - Grayscale conversion  
   - Noise removal  
   - Binarization  
3. OCR Text Extraction  
4. NLP Refinement  
5. Final Clean Text Output  

---

## 📊 Results
- ~64% character-level accuracy  
- Transformer-based model performs better than CRNN  

**Common errors:**
- m ↔ n  
- r ↔ p  
- l ↔ i  

---

## ⚠️ Limitations
- Sensitive to handwriting variations  
- Affected by image quality  
- Errors in similar-looking characters  
- Limited NLP correction capability  
- Error propagation in pipeline  

---

## 🔮 Future Scope
- Improve accuracy using advanced transformers  
- Real-time deployment (web/mobile)  
- Multilingual support  
- Better preprocessing techniques  
- Integration with advanced language models  

---

## 📌 Applications
- Document digitization  
- Bank cheque processing  
- Medical prescription reading  
- Automated grading systems  

---

## 👨‍💻 Authors
- Anas Shamshad  
- Sarah Shamshad  

---

## 📜 License
For academic and research purposes only


