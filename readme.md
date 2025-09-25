# 🏥 Medical Document Classifier

Automatically classify medical texts into 13+ medical specialties using Bio_ClinicalBERT. Achieves **82.7% accuracy** on real medical case data.

## ✨ Key Features
- **82.7% Test Accuracy** on medical specialty classification
- **13 Medical Specialties** supported
- **Bio_ClinicalBERT** fine-tuned model
- **Live Demo** deployed on Hugging Face

## 🌐 Live Demo

**🚀 [Try it now](https://huggingface.co/spaces/adilsiraju/Medical-Case-Classifier)** - Paste any medical text and get instant classification!

## 📊 Results

- **Test Accuracy:** 82.7%
- **F1-Score:** 82.5%
- **Processing Time:** ~2-3 seconds

### Supported Medical Specialties
- Cardiovascular / Pulmonary
- Orthopedic  
- Neurology
- Gastroenterology
- Obstetrics / Gynecology
- Hematology - Oncology
- Neurosurgery
- ENT - Otolaryngology
- Pediatrics - Neonatal
- Psychiatry / Psychology
- Nephrology
- Ophthalmology
- Radiology

## 🚀 Quick Start

**Easiest:** Use the [online demo](https://huggingface.co/spaces/adilsiraju/Medical-Case-Classifier) - no setup required!

**Local Training:**
**Local Training:**
```bash
# Install dependencies
pip install transformers datasets torch scikit-learn matplotlib seaborn

# Run the training notebook
jupyter notebook "medicaldocclassifier v2.ipynb"
```

## 🔬 Technical Details

- **Model:** Bio_ClinicalBERT fine-tuned for medical text classification
- **Dataset:** 2,464 medical cases from HPE AI dataset
- **Performance:** 82.7% accuracy across 13 medical specialties
- **Optimization:** Configured for RTX 3050 GPU (4GB VRAM)

## 📈 Example Predictions
```python
# Cardiology
"Patient presents with chest pain, ECG shows ST elevation"
→ Cardiovascular / Pulmonary (93.4% confidence)

# Orthopedic
"Patient underwent knee surgery for torn ACL"
→ Orthopedic (87.6% confidence)

# Neurology
"Patient reports double vision and morning headaches"
→ Neurology (82.3% confidence)
```

## 📁 Project Structure

```
medicaldocclassifier/
├── medicaldocclassifier v2.ipynb    # Training notebook
├── readme.md                        # Documentation
├── .gitignore                       # Excludes large model files
└── medical_classifier_model/        # Generated after training (not in repo)
```

**Note:** Model files are excluded from Git due to size. Use the [live demo](https://huggingface.co/spaces/adilsiraju/Medical-Case-Classifier) or train locally.

## 📚 References

- [Bio_ClinicalBERT](https://huggingface.co/emilyalsentzer/Bio_ClinicalBERT) - Medical domain pre-trained model
- [HPE AI Dataset](https://huggingface.co/datasets/hpe-ai/medical-cases-classification-tutorial) - Medical cases dataset
- [Live Demo](https://huggingface.co/spaces/adilsiraju/Medical-Case-Classifier) - Try the model online