# FreightDocs

FreightDocs is a multi-service freight documentation platform built to manage shipment workflows, convert source documents into structured freight data, and generate finalized logistics documents.

## Architecture Overview

The platform is split into four services:

- `fs-frontend` provides the main user-facing web application.
- `fs-backend` acts as the core API and orchestration layer.
- `fs-generator` generates final PDF documents from structured payloads and templates.
- `freightship_document_extraction_server` extracts structured data from uploaded freight documents using OCR and LLMs.

Click any repository link below to open the respective service repository. Replace the placeholder links with your actual GitHub repository URLs.

## Services

### 1. fs-frontend

**Description:**  
This is the main FreightDocs frontend application used by end users. It includes the landing page, authentication flows, booking screens, dashboard, profile management, and document generation workflows.

**Tech Stack Used:**  
Angular 21, TypeScript, RxJS, PrimeNG, PrimeIcons, Lucide Angular, Tailwind CSS, Nginx, Docker

**Repository:**  
[fs-frontend](https://github.com/Jainras-Peter/fs-frontend/)

---

### 2. fs-backend

**Description:**  
This service is the central backend API for FreightDocs. It handles authentication, bookings, shipment management, dashboard data, document preview/update flows, and coordinates with the PDF generator and document extraction services.

**Tech Stack Used:**  
Go 1.24, Gin, MongoDB, MongoDB Go Driver, JWT, Viper, CORS middleware, Docker

**Repository:**  
[fs-backend](https://github.com/Jainras-Peter/fs-backend)

---

### 3. fs-generator

**Description:**  
This service is responsible for generating freight documents as PDFs. It renders document templates, creates print-ready outputs, and supports server-side PDF generation workflows for templates such as Bill of Lading, Commercial Invoice, Quotation, and related freight documents.

**Tech Stack Used:**  
Angular 21, Angular SSR, TypeScript, Express, Playwright, Tailwind CSS, jsPDF, html2canvas, Cloudinary, Node.js

**Repository:**  
[fs-generator](https://github.com/Jainras-Peter/fs-backend)

---

### 4. freightship_document_extraction_server

**Description:**  
This service extracts structured information from uploaded freight documents such as PDFs and images. It combines OCR and LLM-based extraction to convert raw shipping documents into usable JSON data for downstream workflows.

**Tech Stack Used:**  
Python, FastAPI, Uvicorn, Tesseract OCR, pdf2image, pdfminer.six, Pillow, Groq, OpenAI-compatible integrations, Hugging Face, Ollama, MongoDB (Motor), Docker

**Repository:**  
[freightship_document_extraction_server](https://github.com/Jainras-Peter/freightship_document_extraction_server)

## How These Services Work Together

1. Users interact with the platform through `fs-frontend`.
2. `fs-frontend` sends requests to `fs-backend`.
3. `fs-backend` uses `freightship_document_extraction_server` to extract structured data from uploaded documents.
4. `fs-backend` uses `fs-generator` to generate final PDF outputs from templates and processed shipment data.

## Summary

Together, these four services form the complete FreightDocs ecosystem for freight document intake, data extraction, shipment workflow management, and final document generation.
