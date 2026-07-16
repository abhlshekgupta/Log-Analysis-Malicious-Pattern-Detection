# Log Analysis with Malicious Pattern Detection

## Overview
This project is a browser-based log analysis tool designed to detect malicious activity and security incidents in system logs using unsupervised machine learning (ML) and TF-IDF-based feature extraction. It runs completely client-side with no backend, ensuring data privacy and offline capability.

---
<img width="1905" height="823" alt="Screenshot 2026-07-16 190237" src="https://github.com/user-attachments/assets/4dfe4829-677d-4933-9f99-c0add264771d" />
<img width="1912" height="824" alt="Screenshot 2026-07-16 190440" src="https://github.com/user-attachments/assets/116e25f5-45bc-4590-b81c-ac18e06b8a4c" />
<img width="1890" height="831" alt="Screenshot 2026-07-16 190430" src="https://github.com/user-attachments/assets/7b1fad27-74cc-4c73-8999-e601bbfe61c1" />
<img width="1907" height="826" alt="Screenshot 2026-07-16 190301" src="https://github.com/user-attachments/assets/705629c0-f410-43fe-94c8-73f9044a70da" />



---

## Features
- Upload and parse `.log` or `.txt` files directly in the browser.
- Embedded demo datasets for quick testing and evaluation:
  - Normal system log entries
  - Malicious logs with SQL injection, brute force, XSS, and other attacks
- TF-IDF feature extraction using TensorFlow.js (CDN-hosted).
- Unsupervised anomaly detection via KMeans or DBSCAN clustering in-browser.
- Visual, color-coded log viewer with severity and anomaly confidence highlights.
- Dashboard with attack frequency charts, cluster visualization, and top TF-IDF keywords.
- Export analysis results as CSV, PDF, or text files.
- Completely offline-capable, secure, and privacy-first design.



Explore advanced log analysis with this  powerful client-only tool for cybersecurity practitioners, developers, and analysts.
