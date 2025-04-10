# ⚠️ Common Issues & Fixes  

### 🔴 "No Device Detected"  
- Install drivers manually from `DATA/drivers/`.  
- Try different USB ports/cables.  

### 🔴 Antivirus False Positive  
1. Add `MTKRoot.exe` to exclusions.  
2. Verify checksum:  
   ```powershell
   Get-FileHash MTKRoot.exe -Algorithm SHA256  