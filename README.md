# Selecting Optimal Job Candidates Using Pre-trained Transformer & LLMs

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![Spark](https://img.shields.io/badge/Apache%20Spark-3.0-orange)](https://spark.apache.org/)
[![Faiss](https://img.shields.io/badge/Faiss-1.7-lightgrey)](https://github.com/facebookresearch/faiss)
[![DuckDB](https://img.shields.io/badge/DuckDB-0.9-yellow)](https://duckdb.org/)

> **Scalable Spark/Faiss engine (721M profiles). Cut latency 85%, boosted Precision@10 to 0.78.**

## 📄 Abstract

This project engineers a scalable candidate ranking engine to address the inefficiencies of traditional keyword-based matching. Leveraging a dataset of **721M user profiles** and a validated subset of **1M active profiles**, we architected a high-performance retrieval pipeline.

**Key Technical Achievements:**
* **Infrastructure:** Utilized **Apache Spark** for large-scale ingestion and **DuckDB** for efficient OLAP operations on subset data.
* **Vector Search:** Implemented **Faiss** indexing, reducing retrieval latency by **85%** compared to brute-force methods.
* **Algorithm Comparison:** Benchmarked TF-IDF against dense retrieval models (`all-MiniLM`, `mpnet-base`, `e5-large`) and LLM-based reranking (Llama3, GPT-4o).
* **Results:** The `intfloat/e5-large` embedding model achieved a **Precision@10 of 0.78**, outperforming TF-IDF and offering a superior balance of speed and accuracy compared to high-latency RAG/CoT pipelines.

---

## 📽️ Project Presentation

<div align="center">
  <p><i>👀 Reading Order: Left ➡️ Right, then Down ⬇️</i></p>
</div>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide1.PNG" alt="Slide 1" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide2.PNG" alt="Slide 2" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide3.PNG" alt="Slide 3" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide4.PNG" alt="Slide 4" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide5.PNG" alt="Slide 5" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide6.PNG" alt="Slide 6" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide7.PNG" alt="Slide 7" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide8.PNG" alt="Slide 8" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide9.PNG" alt="Slide 9" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide10.PNG" alt="Slide 10" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide11.PNG" alt="Slide 11" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide12.PNG" alt="Slide 12" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide13.PNG" alt="Slide 13" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide14.PNG" alt="Slide 14" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide15.PNG" alt="Slide 15" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide16.PNG" alt="Slide 16" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide17.PNG" alt="Slide 17" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide18.PNG" alt="Slide 18" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="Slides/Slide19.PNG" alt="Slide 19" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="Slides/Slide20.PNG" alt="Slide 20" width="100%">
    </td>
  </tr>
</table>
