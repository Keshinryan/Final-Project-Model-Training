# TaxoClassify Model Training

This repository contains the **model training code and datasets** for the TaxoClassify project — a machine learning application for taxonomy classification.
## 📂 Dataset Sources
| No. | Source Link                                                                                                        | Category              | Images |
| --- | ------------------------------------------------------------------------------------------------------------------ | --------------------- | ------ |
| 1   | [Roboflow - Pigeon](https://universe.roboflow.com/wiings/pigeon-mg46t)                                             | Merpati Batu          | 370    |
| 2   | [Roboflow - Pigeons](https://universe.roboflow.com/spirosmakris/pigeons-visup)                                     | Merpati Batu          | 390    |
| 3   | [Roboflow - YOLO](https://universe.roboflow.com/yo-mlvgz/yolo-pnjth)                                               | Burung Gereja Rumah   | 40     |
| 4   | [Roboflow - Sparrow](https://universe.roboflow.com/csirceeri-vvkjd/sparrow-pcyzx)                                  | Burung Gereja Rumah   | 126    |
| 5   | [Kaggle - Bird Species](https://www.kaggle.com/datasets/elvinrustam/a-dataset-of-bird-species)                     | Burung Gereja Rumah   | 210    |
| 6   | [Images.CV - House Sparrow](https://images.cv/dataset/house-sparrow-image-classification-dataset)                  | Burung Gereja Rumah   | 131    |
| 7   | [Roboflow - Eurasian Sparrow](https://universe.roboflow.com/agriguard-plsxo/eurasian-tree-sparrow-detection-zz1ho) | Burung Gereja Eurasia | 950    |
| 8   | [Roboflow - Leopard Cat](https://universe.roboflow.com/project-ozodb/where-s-the-leopard-cat)                      | Kucing Kuwuk          | 45     |
| 9   | [Roboflow - E-Species](https://universe.roboflow.com/chanwoo/e-species_detect_project)                             | Kucing Kuwuk          | 137    |
| 10  | [Roboflow - Cat](https://universe.roboflow.com/lgps-twnj8/cat-psuy6)                                               | Kucing Kuwuk          | 13     |
| 11  | [Kaggle - Leopard Cat ReID](https://www.kaggle.com/competitions/leopardcat-ReID/data?select=train)                 | Kucing Kuwuk          | 490    |
| 12  | [Kaggle - Animals10](https://www.kaggle.com/datasets/alessiocorrado99/animals10)                                   | Kucing                | 1668   |
| 13  | [Kaggle - Koi Dataset](https://www.kaggle.com/datasets/farizp/dataset-images-koi)                                  | Ikan Koi              | 1700   |
| 14  | [Roboflow - Fish Detection](https://universe.roboflow.com/autofis/fish_detection-6dalm)                            | Ikan Mas              | 113    |
| 15  | [Roboflow - MTP Dataset](https://universe.roboflow.com/college-rhnpn/mtp-dataset-w5da1)                            | Ikan Mas              | 49     |
| 16  | [Roboflow - Fish Finder](https://universe.roboflow.com/fish-finder/fish-finder-p1ljc)                              | Ikan Mas              | 64     |
| 17  | [Roboflow - Fish Lvore](https://universe.roboflow.com/cselabfu/fish-lvore)                                         | Ikan Mas              | 502    |

## 📊 Combined Dataset Summary
| Category                            | Total Images |
| ----------------------------------- | ------------ |
| Merpati Batu                        | 760          |
| Burung Gereja Rumah                 | 507          |
| Burung Gereja Eurasia               | 950          |
| Kucing Kuwuk                        | 685          |
| Kucing                              | 1668         |
| Ikan Koi                            | 1700         |
| Ikan Mas                            | 728          |
| **Total Combined Images:** **7998** |              |

## 📂 Dataset
[Roboflow - Animal Classification](https://universe.roboflow.com/keshinryan-workspaces/animal-classification-qqtm0/dataset/1)


## 📂 Project Structure

```
IPYNB/
│
├── Raw Dataset - V2/
│   ├── Images/
│   ├── image_dataset.csv
│   ├── label_aug2.csv
│   ├── label_aug2_1.csv
│   ├── labels.csv
│   ├── train.csv
│   ├── val.csv
│
├── Train with TF Dataset v2/
│   ├── D3(4HL+0.2D).h5
│   ├── D3(4HL+0.2D).tflite
│   ├── label_encodings2.json
│
├── PA(Avg Dataset ...).ipynb
├── PA(High Dataset ...).ipynb
├── PA(Low Dataset ...).ipynb
```

- **Raw Dataset - V2/** → Contains images and CSV metadata for training, validation, and labels.  
- **Train with TF Dataset v2/** → Contains trained TensorFlow/Keras models (`.h5`), TensorFlow Lite model (`.tflite`), and label encodings.  
- **Jupyter Notebooks (`.ipynb`)** → Scripts for different training scenarios and dataset configurations.  

## 🛠 Model Training Workflow

1. **Prepare the dataset**  
   - Place raw images inside `Raw Dataset - V2/Images/`  
   - Update CSV files (`train.csv`, `val.csv`, etc.) with image paths and labels.  

2. **Run the training notebooks**  
   - `PA(Avg Dataset ...).ipynb`, `PA(High Dataset ...).ipynb`, etc. for training on different dataset sizes and resolutions.  

3. **Export the model**  
   - Trained models are saved as `.h5` (Keras) and `.tflite` (TensorFlow Lite for mobile deployment).  


## 📦 Output

- **D3(4HL+0.2D).h5** → Main trained model  
- **D3(4HL+0.2D).tflite** → Optimized TensorFlow Lite model for mobile  
- **label_encodings2.json** → Mapping between labels and class indices  

## 🔗 Related GitHub Repositories

- **Cloud Deployment (Gradio + Vercel + Express.js)**  
  [Final-Project-Cloud-AI-Gradio-VercelJs-ExpressJs](https://github.com/Keshinryan/Final-Project-Cloud-AI-Gradio-VercelJs-ExpressJs)

- **Cloud Deployment (FastAPI)**  
  [Final-Project-Cloud-AI-FastAPI](https://github.com/Keshinryan/Final-Project-Cloud-AI-FastAPI)

- **Mobile Application**  
  [Final-Project-Mobile-TaxoClassify](https://github.com/Keshinryan/Final-Project-Mobile-TaxoClassify)

## 🖋 License

This project is licensed under the MIT License.
