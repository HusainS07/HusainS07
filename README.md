<div align="center">

# Hi, I'm Husain Sakarwala 👋

**Computer Engineering Student @ VJTI, Mumbai**  
**Full-Stack Developer · AI/ML Engineer · Robotics Enthusiast**

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-111827?style=for-the-badge)](https://portfolio-one-lovat-15.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohamed-husain-sakarwala-b9b0b2226)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mhs.sakarwala@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-HusainS07-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HusainS07)

</div>

## 🚀 About Me

I build practical systems across web development, artificial intelligence, and embedded robotics—from AI-powered public infrastructure tools and retrieval-augmented generation (RAG) to reliable booking systems and firmware for connected devices.

- 🏆 **Grand Finalist — Smart India Hackathon 2025**
- 🌊 Building ML-driven groundwater management solutions
- 🧠 Exploring RAG systems, LLM evaluation, and applied AI
- ⚙️ Designing concurrent systems and robotics firmware

## 🌟 Featured Projects

<table>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/HusainS07/Jal_shakti_SIH">Jal Shakti SIH</a></h3>
      <p>AI-powered groundwater management platform with ML-based water-level predictions, role-specific recommendations, and real-time analytics.</p>
      <p><b>JavaScript · React/Next.js · Machine Learning · Vercel</b></p>
      <p><a href="https://jalshaktisih.vercel.app">Live Demo</a></p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/HusainS07/BURNet-Polyp-Segmentation">BURNet Polyp Segmentation</a></h3>
      <p>Deep-learning research and segmentation experiments for identifying polyps from medical imaging data.</p>
      <p><b>Python · Jupyter Notebook · Deep Learning · Computer Vision</b></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/HusainS07/RAG_S_PARK">RAG S PARK</a></h3>
      <p>RAG support system that retrieves relevant parking-app information before generating answers, with a 150-question evaluation suite to measure answer quality.</p>
      <p><b>Python · FastAPI · Pinecone · OpenRouter · Llama</b></p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/HusainS07/smart_parking_book_system">Smart Parking System</a></h3>
      <p>Parking reservations designed for concurrent traffic, using short-lived checkout holds and database constraints to protect slot availability and prevent conflicting bookings.</p>
      <p><b>JavaScript · Next.js · PostgreSQL · Redis</b></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3><a href="https://github.com/HusainS07/ROBOTICS_OTA">Robotics OTA</a></h3>
      <p>Wireless firmware update system for ESP32-based robotic platforms, removing the need for physical access during updates.</p>
      <p><b>C++ · ESP32 · Embedded Systems · OTA</b></p>
    </td>
    <td width="50%">
      <h3><a href="https://github.com/HusainS07/PHISHING_URL">Phishing URL Detection</a></h3>
      <p>Machine-learning approach for identifying potentially malicious or phishing URLs.</p>
      <p><b>Python · Scikit-learn · Machine Learning</b></p>
    </td>
  </tr>
</table>

## 🔎 Project Deep Dives

### 🤖 RAG S PARK — Retrieval with measurable answer quality

A RAG system first searches a knowledge base for passages relevant to a question, then provides those passages to a language model as grounding for its answer. This helps the model answer from application-specific information instead of relying only on its general training—and makes retrieval quality an important part of the system.

In [RAG S PARK](https://github.com/HusainS07/RAG_S_PARK), a FastAPI service uses Pinecone for semantic retrieval and sends retrieved context to a configured language model. The project evaluates more than just whether an answer sounds plausible: its benchmark covers **150 questions** across simple, medium, and complex phases, with LLM-judge measures such as faithfulness and relevancy alongside deterministic metrics such as ROUGE-L and BERTScore.

**Reported evaluation:** overall score **0.838**, faithfulness **0.818**, answer relevancy **0.888**, context precision **0.915**, and context recall **0.736**. These measurements help identify whether answers are grounded in the retrieved material and whether retrieval is finding useful context.

### 🅿️ Smart Parking — Handling concurrent reservations safely

When many people try to reserve the same slot and hour at once, checking availability in application code alone is not enough: two requests can both see an open slot before either writes its booking. The system uses multiple safeguards for different stages of the flow:

- **Checkout hold:** a short-lived Redis lock (up to five minutes) reserves a slot/hour while payment is in progress. A PostgreSQL fallback lock is used if Redis is unavailable, with a uniqueness constraint on the slot, date, and hour.
- **Booking integrity:** PostgreSQL is the source of truth. A unique composite constraint on `(slot_id, booking_date, booking_hour)` rejects conflicting confirmed bookings, even if requests reach the database concurrently.
- **Wallet consistency:** balance-changing operations need transactional validation and updates so concurrent requests cannot spend the same balance twice.

This keeps a slow payment interaction from holding a database transaction open, while database constraints provide a final guard against duplicate reservations. See the [system architecture](https://github.com/HusainS07/smart_parking_book_system/blob/main/SYSTEM_ARCHITECTURE.md) for the detailed locking design.

## 🛠️ Technical Toolkit

| Area | Technologies |
|---|---|
| **Languages** | Python, JavaScript, C++ |
| **Frontend** | React, Next.js, Tailwind CSS |
| **Backend** | FastAPI, Node.js, Express |
| **Databases** | PostgreSQL, MongoDB, MySQL, Redis |
| **AI / ML** | LangChain, Scikit-learn, RAG, LLM Evaluation |
| **Cloud & Tools** | Git, GitHub, Vercel, VS Code |
| **Hardware** | ESP32, Embedded Systems, IoT, Robotics |

## 📊 GitHub & Languages

The profile stats and top-language cards were relying on an external image service, which may not load consistently. Here are the key details as visible text instead:

- **GitHub:** [@HusainS07](https://github.com/HusainS07) · [Browse repositories](https://github.com/HusainS07?tab=repositories)
- **Languages used across featured projects:** **Python · JavaScript · C++**

## 🤝 Let's Connect

I'm interested in software engineering, applied AI, robotics, and building technology that solves practical problems.

- 💼 [LinkedIn](https://www.linkedin.com/in/mohamed-husain-sakarwala-b9b0b2226)
- 🌐 [Portfolio](https://portfolio-one-lovat-15.vercel.app)
- 📧 [mhs.sakarwala@gmail.com](mailto:mhs.sakarwala@gmail.com)

<div align="center">

⭐ *Building scalable, intelligent, and real-world systems.*

</div>
