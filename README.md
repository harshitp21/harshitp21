<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=150&text=Harshit%20Pandey&fontSize=44&fontAlignY=38&desc=Software%20Engineer%20%7C%20Backend%20Developer%20%7C%20AI/ML%20Enthusiast&descSize=16&descAlignY=62&fontColor=ffffff&color=0:0F172A,50:1E293B,100:312E81" alt="Harshit Pandey Header" />
</p>

<p align="center">
  <a href="mailto:iharshit_p21@gmail.com"><img src="https://img.shields.io/badge/Email-iharshit__p21%40gmail.com-1E293B?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Harshit Pandey" /></a>
  <a href="https://www.linkedin.com/in/harshit-pandey-1b95a0320"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/harshit_p21/"><img src="https://img.shields.io/badge/LeetCode-harshit__p21-FFA116?style=for-the-badge&logo=leetcode&logoColor=151515" alt="LeetCode" /></a>
  <a href="https://github.com/harshitp21?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-312E81?style=for-the-badge&logo=github&logoColor=white" alt="Explore Repositories" /></a>
</p>

---

### About Me

I'm a third-year **Computer Science & Engineering student at VIT Vellore**, interested in building practical software solutions and exploring technologies across full-stack development, backend engineering, and Artificial Intelligence & Machine Learning. I enjoy turning ideas into functional applications while strengthening my programming fundamentals and problem-solving abilities. My current technical experience includes **C++, Python, Java, JavaScript, React.js, Node.js, Express.js, MySQL, and MongoDB**.

- **Currently exploring:** AI/ML, LLM application development with LangChain, and System Design Fundamentals (LLD).
- **Technical interests:** Software Engineering · Full-Stack Development · Backend Engineering · AI/ML · Data Structures & Algorithms.

---

### Featured Projects

| Project | What It Does | Core Stack | Links |
| :--- | :--- | :--- | :--- |
| **[SecureLedger](https://github.com/harshitp21/secure-ledger)** | Personal banking ledger with a synchronous 5-rule fraud screening engine, atomic balance updates, and an auditor quarantine console. | Next.js 14, TypeScript, MongoDB, NextAuth, Zod | [Live App](https://secure-ledger-six.vercel.app) · [Code](https://github.com/harshitp21/secure-ledger) |
| **[SeatSurge](https://github.com/harshitp21/SeatSurge)** | Flash-sale ticket booking backend handling **5,000** concurrent booking attempts (**200** VUs) for **100** seats with **0** double-bookings, **~38%** lower seat-map p50 latency (`41ms → 25ms`), and **0/8,125** failed requests under replica failover. | Node.js, Express, PostgreSQL, Redis, BullMQ, Nginx, Docker | [Code](https://github.com/harshitp21/SeatSurge) |
| **[Online-Attendance-Pro](https://github.com/harshitp21/Online-Attendance-Pro)** | Real-time face recognition attendance system using CLAHE illumination normalization, MediaPipe detection, LBPH + HOG matching, and SQLite logging. | Python, OpenCV, MediaPipe, SQLite, Streamlit | [Code](https://github.com/harshitp21/Online-Attendance-Pro) |
| **[ZoomClone](https://github.com/harshitp21/ZoomClone)** | Peer-to-peer WebRTC video conferencing app featuring Socket.io signaling, screen sharing, collaborative whiteboard, chat, and host controls. | React, Node.js, Express, Socket.io, WebRTC | [Code](https://github.com/harshitp21/ZoomClone) |
| **[Airbnb Full-Stack](https://github.com/harshitp21/airbnb)** | Property booking platform with JWT auth, host dashboard, listing/reservation APIs, and a companion Streamlit API client. | React, Node.js, Express, MongoDB, Streamlit | [Live App](https://airbnb-tau-vert.vercel.app) · [Code](https://github.com/harshitp21/airbnb) |
| **[Framewise AI](https://github.com/harshitp21/Movie-Recommendation-System-using-Graph-Based-NoSQL-Database)** | Hybrid movie recommendation engine combining SVD collaborative filtering, TF-IDF content similarity, and Neo4j graph traversal with benchmark evaluation. *(Team project — AI & API modules)* | Python, Scikit-learn, NumPy, Neo4j Cypher | [Code](https://github.com/harshitp21/Movie-Recommendation-System-using-Graph-Based-NoSQL-Database) |

#### Engineering Highlights — [SeatSurge](https://github.com/harshitp21/SeatSurge)
- Built a flash-sale ticket booking backend with Redis Lua-script seat locks (all-or-nothing, **5-minute TTL**) backed by a Postgres unique constraint; k6 tests with **5,000 booking attempts** from **200 concurrent users** competing for **100 seats** produced **100 confirmed bookings** and **0 double-bookings**.
- Found and fixed a lock-release race condition (check-then-lock window) revealed under load testing; the DB constraint caught it, and a post-lock re-check closed it.
- Implemented idempotent checkout and an async **BullMQ** payment pipeline with exponential-backoff retries and a dead-letter queue; cut seat-map p50 latency **~38%** (**41ms → 25ms**) with Redis cache-aside.
- Ran **3 stateless API replicas** behind **Nginx** (Docker Compose); stopping a replica mid-test caused **0 failed requests out of 8,125**.

---

### Technical Stack

**Languages & Web**

<p>
  <img src="https://skillicons.dev/icons?i=cpp,py,java,js,html,css,react,nodejs,express" alt="Languages and Web Frameworks" />
</p>

**Databases & Tools**

<p>
  <img src="https://skillicons.dev/icons?i=mysql,mongodb,git,github,vscode,postman" alt="Databases and Developer Tools" />
</p>

**AI/ML Ecosystem**

<p>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
</p>

---

### GitHub Activity

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=harshitp21&theme=tokyonight" alt="Harshit Pandey GitHub Profile Summary and Contribution Graph" width="95%" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=harshitp21&theme=tokyonight" alt="GitHub Stats" height="170" />
  <img src="https://streak-stats.demolab.com?user=harshitp21&theme=tokyonight&hide_border=true" alt="GitHub Contribution Streak" height="170" />
</p>
