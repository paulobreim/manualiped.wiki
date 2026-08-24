# IPED Tasks
During digital evidence processing, IPED executes a series of tasks responsible for the identification, analysis, classification, indexing, and export of digital artifacts. Each task performs a specific function within the processing pipeline, contributing to the production of digital evidence and the efficiency of the investigation.

## **DIETask**
**Function:** Identifies executable files and potential threats, based on "Detect It Easy."  
**How ​​it works:** Analyzes executable types, packers, compilers, and signs of malware.  
**Interpretation:** Relevant for malware analysis and advanced technical investigation.  
**High time consumption:** Large number of executables.  

---

## **SignatureTask**
**Function:** Identifies the actual file type.  
**How ​​it works:** Analyzes the binary signature (*magic numbers*) and ignores the file extension.  
**Interpretation:** Essential for detecting hidden files and files with maliciously renamed extensions.  
**High processing time:** Many unknown files or files of varied types.


