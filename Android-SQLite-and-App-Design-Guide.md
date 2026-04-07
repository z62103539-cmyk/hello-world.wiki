1. Wireframes 
What: Low-fidelity sketches created before coding.
Role: UI defines data. Every input field in your wireframe represents a specific column needed in your database.
Best Practice: Finalize wireframes first to avoid database restructuring later.
2. Local Storage
SQLite: An embedded database for offline functionality.
Room: The official Jetpack library used to manage SQLite safely.
3. Cloud Integration
GCP Credits: Use them to sync local SQLite data with Cloud Firestore.
Hybrid Strategy: Use SQLite for speed/offline access and Google Cloud for real-time backups and multi-device syncing.
4. Database Forensics
The Link: SQLite .db files are primary targets for forensic investigators to recover deleted logs and user history.
Security: Developers must use Encryption (e.g., SQLCipher) to protect local data from unauthorized forensic access.