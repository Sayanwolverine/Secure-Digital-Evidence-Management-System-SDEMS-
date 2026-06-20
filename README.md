# Secure-Digital-Evidence-Management-System-SDEMS-
An AI-powered Digital Evidence Management System that streamlines cybercrime complaint handling, secure evidence storage, SHA-256 integrity verification, IOC extraction, threat classification, and investigation support through an intuitive web-based platform.
User submits a cybercrime complaint through the web interface.
Digital evidence (images, PDFs, documents, etc.) is uploaded with the complaint.
The system generates a SHA-256 hash to ensure the integrity and authenticity of the uploaded evidence.
The complaint text is analyzed using a Machine Learning model.
The model predicts the cybercrime category and severity level.
The system extracts Indicators of Compromise (IOCs) such as:
📧 Email Addresses
📞 Phone Numbers
🌐 URLs
💳 UPI IDs
Based on the analysis, the platform generates recommended investigation steps.
A structured analysis report is displayed, including:
Case ID
Crime Category
Severity Level
SHA-256 Evidence Hash
Extracted IOCs
Investigation Recommendations
🔄 Workflow
Complaint Submission
        │
        ▼
Evidence Upload
        │
        ▼
SHA-256 Hash Generation
        │
        ▼
ML-Based Crime Classification
        │
        ▼
IOC Extraction
        │
        ▼
Severity Assessment
        │
        ▼
Investigation Recommendations
        │
        ▼
Final Analysis Report
