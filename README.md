# 🌟 MindMate.AI
AI-powered Stress Detection & Emotional Support System
MindMate.AI analyzes text and voice to detect emotional stress and provides real-time personalized guidance using NLP, Speech-to-Text, and LLM-based counseling.
Built by NextGen Coders for CosmoHack, within 24 hours.

🚀 Features
🔊 Speech Input → Whisper ASR converts voice to text
✍️ Text Input Emotion Detection using DistilBERT
🧠 Stress & Emotion Classification (Stress, Anxiety, Neutral, Positive)
🤖 LLM Guidance (Motivation, calming techniques, study balance)
📊 Mood Tracking Dashboard with daily insights
⚡ Real-time inference (<2 sec)
🔐 Privacy-first, lightweight architecture

🧠 System Architecture
User Input (Text/Voice)
          ↓
Whisper ASR → (Voice → Text)
          ↓
DistilBERT Classifier → (Emotion & Stress Detection)
          ↓
LLM Guidance Engine → (Personalized Support)
          ↓
React Dashboard → (Results • Insights • Trends)


Architecture diagram included in /docs/architecture_diagram.png.

⚙️ Tech Stack

Backend

Python 3.10
FastAPI
HuggingFace Transformers
DistilBERT
Whisper (OpenAI)
Llama / GPT models

Frontend

React.js
Chart.js
Tailwind (optional)
Infra
API-first modular design
Docker-ready

🔗 API Endpoints
Method	Endpoint	Description
POST	/analyze-text	Emotion & stress detection from text
POST	/analyze-audio	Transcribe audio + analyze emotion
POST	/get-guidance	Generate LLM support response
GET	/dashboard-data	Fetch user mood insights

📊 Model Performance

Whisper Accuracy: 95%+
Emotion Classification Accuracy: ~87%
End-to-End Latency: < 2 seconds
LLM Response Time: 1–1.5 seconds

🧪 How to Run the Project
Backend
cd backend
pip install -r requirements.txt
uvicorn main:app --reload

Frontend
cd frontend
npm install
npm start

🎯 Use Cases

Student mental wellness
Stress monitoring in educational institutions
Anonymous self-check tools
Early intervention for emotional imbalance

🌍 Impact

Early detection of hidden emotional distress
Reduces burden on counseling centers
Immediate, stigma-free mental support
Scalable to campuses, workplaces, and more

⚠️ Challenges

Background noise → lower Whisper accuracy
Ambiguous text → emotion misclassification
LLM hallucinations (mitigated with guardrails)
Privacy concerns → anonymization enabled

🛡 Future Improvements

Multi-language support
Tone-based voice emotion detection
Integration with smartwatch HRV sensors
Open-source mobile app
Fine-tuned LLM for mental wellness

📚 References

GoEmotions Dataset (Google Research)
BERT/DistilBERT Transformer Paper
Whisper: OpenAI Speech Recognition
LLaMA / GPT Model Documentation
IEEE & Springer papers on stress detection
FastAPI & React documentation
Full list in /docs/references.md.

🧑‍💻 Team – NextGen Coders

Arghya Deep Maji

Rahul Chatterjee

Ranit Chatterjee

✔️ License

MIT License (recommended)
