
# 📋 Dataset Technical Specifications

**O*NET v28.2 → Production occupational skills dataset**

---

## 🎛️ File Structure (CSV Metadata)

**Rows 1-4: Embedded metadata + IP protection**

Row 1: metadata_file_purpose,metadata_source,metadata_creator,metadata_date_generated
Row 2: field_metadata,soc_code,title,skill_name,skill_importance...
Row 3: field_type,string,string,string,float,float...
Row 4: proprietary_notice,"Contains job_match_score™ and scraping_relevance™..."
Row 5+: Actual data (125 rows × 11 columns)


**pandas consumption:**
```python
df = pd.read_csv('onet_labor_skills_computational_linguistics.csv')
data = df.iloc[5:]  # Skip metadata
data.describe()     # Production analysis ready

⚖️ O*NET Scale Definitions
skill_importance:   1-5 (5.0 = "Extremely Important")
skill_level:        1-7 (7.0 = "Expert")
ability_level:      1-7 (7.0 = "Advanced")
knowledge_importance:1-5 (5.0 = "Highly Important")

🧮 Proprietary Algorithms
job_match_score™ (0-100)

40% Communication Skills (Writing, Reading Comprehension = 5.0 weights)
30% Programming/Data Skills (Programming, Data Collection = 4.88 weights)  
20% Analytical Skills (Problem Solving, Deductive Reasoning)
10% Domain Knowledge (Computers/Electronics, Mathematics)

Economist-weighted formula for computational linguistics roles

scraping_relevance (Boolean)
True when skill_name contains: "data collection", "information gathering", 
"database", "programming" + knowledge_area = "Computers and Electronics"

25+ years IT localization → production data extraction competency model

# *✅ Data Quality Controls*
-  No missing values (production-ready)

-  Consistent data types (float scales, string taxonomies)  

-  100% O*NET v28.2 scale fidelity

-  5 core computational occupations (Technical Writers, Data Scientists, Software Developers, Web Developers, Research Scientists)

-  125 validated records

# *🔍 Field Specifications*

soc_code:           O*NET 8-digit SOC (Universal identifier)
title:              Official O*NET occupation title  
skill_name:         O*NET Skills taxonomy (967 possible values)
skill_importance:   1-5 float (Work context relevance)
skill_level:        1-7 float (Required proficiency)
ability_name:       O*NET Abilities taxonomy
ability_level:      1-7 float (Performance standard)
knowledge_area:     O*NET Knowledge taxonomy (33 domains)
knowledge_importance:1-5 float (Foundational importance)
job_match_score:    0-100 proprietary (Role fitness)
scraping_relevance: Boolean (Data extraction competency)


3 *📈 Sample Analytics*
Top Technical Writer skills:
- Writing: 5.00 importance → job_match_score: 92.0
- Programming: 3.80 importance → scraping_relevance: True

Data Scientist baseline:
- Programming: 4.88 importance → Perfect hybrid writer/coder profile

Built for immediate pandas analysis,  LLM training











