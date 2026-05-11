# Decision Tree Interpretability on Acute Inflammations Dataset

## 📌 Overview
This project builds an interpretable decision tree model on the Acute Inflammations dataset. The focus is on understanding model behavior through visualization, rule extraction, and pruning techniques.

---

## 🎯 Objectives
- Train a decision tree classifier
- Interpret decision-making via IF-THEN rules
- Reduce model complexity using cost-complexity pruning
- Compare full and pruned trees

---

## 📂 Dataset
- **Acute Inflammations Dataset**
- Source: UCI Machine Learning Repository
- Task: Multi-label classification

---

## ⚙️ Methods
- Decision Tree (Scikit-learn)
- Rule Extraction
- Cost-Complexity Pruning (`ccp_alpha`)
- Tree Visualization

---

## 🌳 Model Visualization

### 🔹 Full Decision Tree
The fully grown tree captures all patterns in the data but may be overly complex.

![Full Tree](Images/full_tree.png)

#### 📌 Insight
- Root node splits on **lumbar pain** → strongest predictor  
- Early splits involve **temperature** → highly informative feature  
- Several leaf nodes achieve **Gini = 0** → perfect classification  
- Tree depth and complexity may lead to **overfitting**
- The full tree captures detailed patterns but is relatively complex and harder to interpret globally.

---

### 🔹 Pruned Decision Tree
After applying cost-complexity pruning, the tree becomes simpler and more interpretable while maintaining performance.

![Pruned Tree](Images/pruned.png)

#### 📌 Insight
- Reduced number of nodes and tree depth  
- Preserves key features (**lumbar pain**, **temperature**)  
- Removes less informative splits  
- Maintains low impurity in most leaves  
- Pruning improves interpretability while keeping strong performance.
---

### 🔹 Cost-Complexity Pruning Path
This plot shows how model impurity changes with different values of `ccp_alpha`.

![Pruning Path](Images/Cost-Complexity.png)

#### 📌 Insight
- As `ccp_alpha` increases, the model becomes simpler due to more aggressive pruning  
- Total impurity increases monotonically, indicating a trade-off between model complexity and performance  
- Small values of `ccp_alpha` result in minimal pruning with low impurity  
- Larger values significantly reduce tree size but at the cost of higher classification error  
- An optimal `ccp_alpha` can be selected at the "elbow point", where model simplicity improves with minimal increase in impurity
- This demonstrates the fundamental trade-off between **overfitting (complex model)** and **underfitting (over-pruned model)**.

---

## 💡 Key Insights
- **Feature Importance**
  - Lumbar pain is the most influential feature  
  - Temperature plays a key role in classification  

- **Model Behavior**
  - Decision trees can perfectly classify certain subsets  
  - Naturally interpretable via rules  

- **Trade-off**
  - Full tree → complex, risk of overfitting  
  - Pruned tree → simpler, more generalizable  

---

## 📊 Results
- Built an interpretable classification model
- Reduced complexity using pruning
- Extracted human-readable decision rules

---

## 🛠️ Tools & Libraries
- Python
- Scikit-learn
- Matplotlib
- Pandas / NumPy

---
## 📎 Project Structure

├── data/
│   ├── diagnosis.data
│   └── diagnosis.names
├── images/
│   ├── full_tree.png
│   ├── pruned.png
│   └── cost_complexity.png
├── notebooks/
│   └── decision-tree.ipynb
├── README.md
└── requirements.txt
---

## 🚀 How to Run
```bash
git clone https://github.com/your-username/decision-tree-interpretability-acute-inflammations.git
cd decision-tree-interpretability-acute-inflammations
pip install -r requirements.txt
jupyter notebook