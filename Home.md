# 🧠 Code Crammer  

<img width="1047" height="710" alt="screenshot" src="https://github.com/user-attachments/assets/cf97aa7d-07fa-448c-bd56-770d2f853819" />


*Stop hitting the token limit.*

**Code Crammer** is a developer utility that takes your entire Visual Studio solution (`.sln`) and compresses it into a single, optimized text file — ready for any LLM.

It doesn’t just copy-paste files. It *crams* them — removing comments, whitespace, and binary junk, while intelligently squishing massive Designer files so the AI understands your UI without wasting 5,000 tokens on auto-generated code.

---

# 🛠 Features That Actually Matter

* **Designer Squishing**  
  Turns 2,000 lines of `Form1.Designer.cs` into a 10-line summary. The AI knows you have a button named `btnSave`, but doesn’t need to see the 50 lines of code setting its padding.

* **Bible Mode (Distill Project)**  
  Creates a “map” of your project containing only class names, method signatures, and properties. Perfect for architectural questions without sharing implementation details.

* **Token Estimator**  
  See exactly how much “cost” your project has before you paste it.

* **Sanitization**  
  Automatically strips sensitive data from `.resx` files and removes useless comments.

---

# 🚀 How to Use

* Select your solution folder. Code Crammer automatically scans for `.csproj` and `.vbproj` files.  
* Check the files you want. Use the tree view to include/exclude specific folders.  
* Choose your cramming level:  
  * **Standard**: Full code, no comments  
  * **Squish Designer**: Compress UI code *(Recommended)*  
  * **Distill**: Signatures only *(Max compression)*  
* Click **Generate**  
* Paste — the output is automatically copied to your clipboard or saved to your Downloads

---

# 📦 Download

👉 [Download the latest version here](https://github.com/Gragsy/Code-Crammer/releases/latest)  
*No installation required. Just unzip and run.*

---

# ⚙️ Requirements

* Windows 10 or 11  
* .NET 10 Runtime *(The app will prompt you to download it if missing)*

---

# ⚖️ License

*MIT License. Do whatever you want with it.*