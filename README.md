# 🖼️ AI Visual Memory Assistant

An intelligent **AI Visual Memory Assistant** developed using Python and Object-Oriented Programming (OOP). This project builds a searchable visual memory from local images, stores image descriptions and tags, extracts lightweight visual features, and retrieves relevant memories through text-based and visual-similarity search.

---

## 🚀 Project Overview

People accumulate thousands of photographs, screenshots, and visual documents. Finding a particular image later can become difficult.

The AI Visual Memory Assistant provides a prototype system to:

- Index and organize local images.
- Store image descriptions and contextual tags.
- Extract visual fingerprints from images.
- Search memories using text queries.
- Retrieve visually similar images.
- Maintain a persistent visual memory repository.
- Save and reload memory records using JSON.

## ✨ Key Features

### 🖼️ 1. Image Memory Indexing
- Index images from local folders.
- Store image filenames and paths.
- Capture image dimensions.
- Maintain image descriptions and tags.
- Generate unique memory identifiers.

### 🎨 2. Visual Feature Extraction
- Extract RGB color histograms.
- Generate perceptual average hashes.
- Create lightweight image fingerprints.
- Store extracted features for retrieval.

### 🔍 3. Text-Based Memory Search
- Search using image descriptions.
- Search using contextual tags.
- Match relevant image filenames.
- Rank results using keyword overlap.

### 🧠 4. Visual Similarity Detection
- Compare image color histograms.
- Calculate cosine similarity.
- Compare perceptual image hashes.
- Combine visual similarity scores.
- Retrieve the closest matching memories.

### 💾 5. Persistent Visual Memory
- Save image memory records.
- Export memory indexes into JSON.
- Reload previously stored memories.
- Preserve image metadata and extracted features.

### 🔒 6. Local-First Processing
- Process images locally.
- Avoid automatic cloud image uploads.
- Keep image indexing under local user control.

---

## 🏗️ System Architecture

```text
           LOCAL IMAGE COLLECTION
                     |
                     v
             IMAGE INDEXING
                     |
                     v
          IMAGE FEATURE EXTRACTION
                     |
             +-------+-------+
             |               |
             v               v
        COLOR HISTOGRAM   AVERAGE HASH
             |               |
             +-------+-------+
                     |
                     v
          VISUAL MEMORY REPOSITORY
                     |
             +-------+-------+
             |               |
             v               v
        TEXT SEARCH     IMAGE SEARCH
             |               |
             v               v
       KEYWORD MATCH    VISUAL SIMILARITY
             |               |
             +-------+-------+
                     |
                     v
             RANKED MEMORIES
                     |
                     v
             JSON PERSISTENCE
```

## 🧠 Object-Oriented Programming Architecture

| Class | Responsibility |
|---|---|
| `MemoryConfig` | Stores image processing configuration |
| `VisualMemory` | Represents an individual image memory |
| `ImageFeatureExtractor` | Extracts visual fingerprints |
| `SimilarityEngine` | Calculates text and visual similarity |
| `VisualMemoryRepository` | Stores, indexes, and retrieves image records |
| `VisualMemoryAssistant` | Provides memory search and retrieval |

## 🛠️ Technology Stack

- **Programming Language:** Python
- **Programming Paradigm:** Object-Oriented Programming
- **Image Processing:** Pillow (PIL)
- **Similarity Analysis:** Cosine Similarity
- **Visual Fingerprinting:** RGB Histogram and Average Hash
- **Data Serialization:** JSON
- **Development Environment:** Jupyter Notebook

## 📂 Project Structure

```text
ai-visual-memory-assistant/
│
├── ai_visual_memory_assistant.ipynb
│
├── README.md
│
├── requirements.txt
│
├── demo_visual_memories/
│
└── visual_memory_index.json
```

The demo images and JSON memory index are generated when the notebook is executed.

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ai-visual-memory-assistant.git
```

### 2. Navigate to the project directory

```bash
cd ai-visual-memory-assistant
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the environment

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
ai_visual_memory_assistant.ipynb
```

Execute all notebook cells sequentially.

---

## 💡 Example Use Case

Imagine a user has thousands of photographs stored on their computer.

They want to find a previously saved image related to nature.

The user searches:

```text
green nature
```

The assistant searches its stored descriptions, tags, and filenames and returns matching image memories.

Users can also provide an image as a visual query to retrieve images with similar visual fingerprints.

## 📈 Example Output

```text
AI VISUAL MEMORY SEARCH

Query: green nature

Matching Memories:

Memory ID: mem-0003
Filename: green_scene.png
Description: A green nature-inspired scene

Visual Similarity:
- Histogram Similarity
- Perceptual Hash Similarity

Memory Retrieval: Successful
```

*Illustrative output; actual scores are calculated during notebook execution.*

## 🔮 Future Enhancements

- CLIP-based image embeddings.
- Vision-language model integration.
- Semantic image search.
- Vector database integration using FAISS, Chroma, or LanceDB.
- OCR for extracting text from images.
- Automatic image caption generation.
- Object and scene recognition.
- EXIF metadata extraction with privacy controls.
- Conversational visual memory search.
- Streamlit or FastAPI web interface.
- Image duplicate detection.
- Memory editing and deletion.
- Encryption and access control.

## ⚠️ Limitations

- The current prototype uses RGB histograms and average hashes.
- Text retrieval relies on keyword overlap.
- It does not semantically understand objects, people, or events.
- Similar colors do not guarantee similar image content.
- It does not currently use a trained vision-language model.
- It is not designed for biometric identification.

For production usage, integrate semantic image embeddings, access controls, consent management, and appropriate data retention and deletion policies.

## 🎯 Learning Outcomes

By completing this project, you will understand:

- Visual memory systems.
- Image indexing and retrieval.
- Image feature extraction.
- Similarity search techniques.
- Python OOP architecture.
- JSON-based memory persistence.
- Fundamentals of multimodal AI.
- Foundations for vision-language model integration.

## 👨‍💻 Author

**Advanced Generative AI & AI Engineering Portfolio Project**

## 📜 License

Add an appropriate open-source license before publishing.

---

⭐ If you find this project useful, consider giving the repository a star!
