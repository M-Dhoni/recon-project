# recon-project

RECON – Digital Evidence Reconstruction System
RECON is a Python-based digital forensics application designed to help investigators examine and analyse different types of digital evidence, such as documents, images, emails and website URLs. The main objective of this project is to bring multiple basic digital forensic techniques together into a single platform, making the investigation process easier and more organised.

RECON provides several important features, including metadata extraction, file type mismatch detection, SHA-256 hashing, duplicate file identification and Shannon entropy analysis. Metadata extraction helps identify information such as file name, size and timestamps. File type mismatch detection checks whether the actual file format matches its extension. SHA-256 hashing helps verify file integrity and identify identical files, while entropy analysis measures the randomness of file data.

The system also provides URL heuristic analysis and phishing website analysis to identify potentially suspicious links. Its email analysis module examines available email information, links and attachments. One of the important features is Evidence Correlation, which compares different evidence records and identifies common attributes such as hashes, domains, IP addresses, email addresses and timestamps.

RECON is developed using Python, with Streamlit for the user interface, SQLite for database storage, Pandas for data processing and Plotly for visualisation.

Overall, RECON aims to simplify preliminary digital evidence examination by combining multiple forensic techniques in one application and helping investigators identify useful information and possible relationships between evidence records.
