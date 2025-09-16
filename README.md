# Research-Study-Unveiling-Privacy-Risks-in-Social-Media-Sharing-
# Unveiling Privacy Risks: Assessing Data Exposure in Social Media Sharing

This repository contains the research paper and supporting materials for the study **“Unveiling Privacy Risks: Assessing Data Exposure in Social Media Sharing.”** The project investigates how privacy settings, metadata, and platform design influence user data exposure on popular social media platforms such as **Facebook, Instagram, TikTok, and Twitter (X).**

---

## 📄 Abstract
Social media platforms encourage widespread sharing of personal information, often without users realizing the extent of their exposure. Through policy analysis, account simulation, and observational testing, this research evaluates how much sensitive information can be inferred from public content and metadata. A **risk assessment scoring model** was developed, highlighting vulnerabilities and informing recommendations for improving user awareness and platform privacy controls.

---

## 🔍 Research Questions
1. To what extent can sensitive personal information (e.g., location, habits, associations) be inferred from publicly available social media content?  
2. How do existing privacy settings mitigate—or fail to mitigate—the inference of sensitive information?  
3. How do user behaviors and perceptions of privacy influence the effectiveness of privacy controls?  

---

## 🛠️ Methodology
- **Literature Review**: Focused on recent studies (2020–2025) and regulatory reports.  
- **Policy Analysis**: Comparative review of Facebook, Instagram, TikTok, and Twitter privacy policies.  
- **Experimental Observation**: Created test accounts to evaluate onboarding flows, default privacy settings, and manipulative UI designs (*dark patterns*).  
- **Risk Assessment Model**: Applied a **Frequency × Consequence** framework based on the **NIST Privacy Framework** to score each platform’s privacy risk.

---

## 📊 Key Findings
- **Metadata** (geotags, timestamps, behavioral patterns) often reveals more than direct content.  
- **Dark patterns** nudge users toward oversharing, with defaults favoring public exposure.  
- **Facebook & TikTok** ranked highest in privacy risks due to aggressive data collection and hidden tracking.  
- **Twitter** ranked lowest, offering more transparency and manageable privacy settings.  
- Users frequently **express privacy concerns** but fail to adjust settings due to **optimism bias, privacy fatigue, and confusing interfaces.**

---

## 🧮 Risk Scoring (Summary)
| Platform   | Total Risk Score | Key Risk Factors |
|------------|-----------------|------------------|
| **Facebook** | 107 | Extensive data collection, hidden settings, third-party sharing |
| **TikTok**   |  86 | Aggressive behavioral tracking, algorithmic profiling |
| **Instagram**|  73 | Public defaults, split privacy controls under Meta |
| **Twitter (X)** |  45 | Public by default, but offers better transparency |

---

## ✅ Recommendations
- **For Users**:  
  - Regularly review and adjust privacy settings.  
  - Limit location sharing and contact syncing.  
  - Use private profiles where possible.  

- **For Platforms**:  
  - Simplify privacy controls and remove dark patterns.  
  - Implement **privacy presets** (e.g., Public vs. Private modes).  
  - Provide **visual “privacy nutrition labels”** for transparency.  
  - Strengthen **end-to-end encryption** and minimize metadata retention.  

- **For Policy Makers**:  
  - Enforce GDPR/CCPA-style regulations with clear consent flows.  
  - Penalize deceptive UI patterns and excessive third-party sharing.  

---

## 📌 Limitations
- Restricted testing due to account verification systems.  
- Limited quantitative studies on certain platforms.  
- Risk model adapted from broader NIST methodologies rather than platform-specific frameworks.  

---

## 🚀 Future Work
- Develop **AI-driven privacy monitoring tools** to detect risky metadata and dark patterns in real-time.  
- Conduct longitudinal studies on the **impact of regulations** like GDPR and CCPA.  
- Explore **adaptive privacy assistants** that adjust settings automatically based on user context.  

---

## 👩‍💻 Authors
- Celeste Gutierrez Ramirez — UTSA, Privacy Security  
- Spandana Gurivireddy — UTSA, Privacy Security  

---

## 📚 References
A full list of academic references, policy documents, and reports is included in the paper.  
Key sources include: **Meta Privacy Policy, TikTok Privacy Policy, Twitter/X Privacy Policy, FTC & EFF reports, Pew Research Center studies, and prior academic works on metadata and dark patterns.**

---

## 📂 Repository Structure
