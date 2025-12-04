**Vault 🔐**
============

_A portable, per-file, multi-key encrypted storage system._

Vault is a **CLI-first secure file vault** that encrypts each file individually using a combination of:

*   **PIN** – protects vault state (list of files, metadata)
    
*   **GPK (General Purpose Key)** – main key for file encryption
    
*   **FK (File Key)** – optional per-file extra key for sensitive files
    

Designed to store sensitive files safely on **external drives**, **SD cards**, **USB sticks**, or any folder, while remaining lightweight, cross-platform, and framework-free.

🚀 Features (High-Level)
------------------------

*   **Portable vault directory**Just point Vault to a folder (vault-root) on any disk.
    
*   **Per-file encryption**Each file becomes its own .vbin encrypted blob.
    
*   **Strong, layered security model**
    
    *   PIN → unlocks vault state
        
    *   GPK → decrypts file contents
        
    *   FK → optional extra per-file secret
        
*   **Session-based shell**Enter once using vault shell, then run commands without repeatedly typing secrets.
    
*   **File listing without revealing data**See filenames, IDs, flags, corruption status — but not file contents.
    
*   **Optional history tracking**Enable a dedicated FK-protected history file for key changes and audit events.
    
*   **Folder-clean design**
    
    *   state/ → state file
        
    *   bins/ → encrypted files
        
    *   out/ → temporary decrypted outputs (auto-clean enabled)
        
*   **Cross-platform CLI**Works on macOS, Linux, and Windows (no kernel drivers, no mount points).
