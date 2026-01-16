# ✅ Weekend Prep Checklist (Jan 17-18, 2026)

## 🎯 TONIGHT (Friday Jan 16) - 30 minutes

### Course Setup ✅
- [x] Enrolled in Machine Learning A-Z ✅ DONE
- [x] Enrolled in Deep Learning A-Z ✅ DONE  
- [x] Enrolled in Python for Data Science Bootcamp ✅ DONE
- [ ] Download Udemy mobile app
- [ ] Download course resources (PDFs, datasets, code)
- [ ] Bookmark all 3 course URLs
- [ ] Set up Udemy learning schedule notifications

### LeetCode Setup ⏳
- [ ] Go to https://leetcode.com/studyplan/
- [ ] Choose study plan: **LeetCode 75** (recommended)
- [ ] Read problem: "Two Sum" (don't solve yet - save for Sunday!)
- [ ] Familiarize yourself with LeetCode interface

### Quick Win 🎉
- [ ] Make your first "real" commit to a learning repo:
```bash
cd ~/Code/Personal/ai-learning-journey
echo "# Courses Enrolled" >> README.md
echo "- Machine Learning A-Z (Kirill & Hadelin)" >> README.md
echo "- Deep Learning A-Z (Kirill & Hadelin)" >> README.md  
echo "- Python for Data Science Bootcamp (Jose Portilla)" >> README.md
git add README.md
git commit -m "docs: Add enrolled courses list"
git push origin main
```

---

## 🔧 SATURDAY (Jan 17) - 5 hours total

### Morning Session (9-11 AM) - Development Setup

#### Install Python Stack
```bash
# Install Python 3 (if not already installed)
brew install python3

# Verify installation
python3 --version  # Should be 3.9+

# Install Jupyter
pip3 install jupyter

# Install core data science libraries
pip3 install numpy pandas matplotlib seaborn scikit-learn

# Install additional tools
pip3 install plotly ipywidgets

# Test installation
python3 -c "import numpy; import pandas; import matplotlib; print('All packages installed successfully!')"
```

#### Setup VS Code for Python
```bash
# Install VS Code Python extension (if not already)
code --install-extension ms-python.python
code --install-extension ms-toolsai.jupyter

# Launch VS Code in your learning directory
cd ~/Code/Personal/
code .
```

#### Create First Jupyter Notebook
```bash
cd ~/Code/Personal/ml-course-projects/python-fundamentals
mkdir notebooks
cd notebooks
jupyter notebook
# Browser will open - create new notebook called "Week_01_Python_Basics.ipynb"
```

**Test Notebook Content:**
```python
# Cell 1: Test imports
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

print("✅ All libraries loaded successfully!")
print(f"NumPy version: {np.__version__}")
print(f"Pandas version: {pd.__version__}")

# Cell 2: Test NumPy
arr = np.array([1, 2, 3, 4, 5])
print(f"NumPy array: {arr}")
print(f"Mean: {arr.mean()}")

# Cell 3: Test Pandas
df = pd.DataFrame({'A': [1, 2, 3], 'B': [4, 5, 6]})
print(df)

# Cell 4: Test Matplotlib
plt.plot([1, 2, 3], [1, 4, 9])
plt.title("Test Plot")
plt.show()
```

### Break (11 AM - 2 PM) - Lunch, workout, relax

### Afternoon Session (2-5 PM) - LeetCode & Git Setup

#### LeetCode Account & Study Plan
- [ ] Create account at https://leetcode.com with username `gsg1998`
- [ ] Go to https://leetcode.com/studyplan/
- [ ] Select **"LeetCode 75"** study plan
- [ ] Read these 5 problems (don't solve yet):
  1. Two Sum
  2. Valid Parentheses  
  3. Best Time to Buy and Sell Stock
  4. Reverse Linked List
  5. Merge Two Sorted Lists
- [ ] Understand the problem format and test cases

#### Create LeetCode Tracking Sheet
```bash
cd ~/Code/Personal/leetcode-solutions
cat > PROGRESS.md << 'EOF'
# LeetCode Progress Tracker

## Goal: 520 Problems in 52 Weeks (10/week average)

### Week 1 (Jan 19-25): Target 10 Easy
- [ ] 1. Two Sum
- [ ] 2. Valid Parentheses
- [ ] 3. Best Time to Buy and Sell Stock
- [ ] 4. Reverse Linked List
- [ ] 5. Merge Two Sorted Lists
- [ ] 6. Linked List Cycle
- [ ] 7. Valid Anagram
- [ ] 8. Binary Search
- [ ] 9. Flood Fill
- [ ] 10. Lowest Common Ancestor

### Statistics
- **Total Solved**: 0/520
- **Easy**: 0/200
- **Medium**: 0/250  
- **Hard**: 0/70
- **Current Streak**: 0 days
- **Best Streak**: 0 days
EOF

git add PROGRESS.md
git commit -m "docs: Add progress tracker for LeetCode journey"
git push origin main
```

#### Setup Problem Template
```bash
cd ~/Code/Personal/leetcode-solutions
mkdir templates
cat > templates/solution_template.py << 'EOF'
"""
Problem: [Problem Name]
Difficulty: Easy/Medium/Hard
Link: https://leetcode.com/problems/[problem-slug]/

Problem Description:
[Copy problem description here]

Approach:
[Explain your approach]

Time Complexity: O(?)
Space Complexity: O(?)

Date Solved: [Date]
"""

class Solution:
    def problemName(self, param):
        """
        Your solution here
        """
        pass

# Test cases
if __name__ == "__main__":
    sol = Solution()
    
    # Test 1
    result = sol.problemName(test_input)
    expected = expected_output
    print(f"Test 1: {'✅ PASS' if result == expected else '❌ FAIL'}")
    print(f"  Input: {test_input}")
    print(f"  Output: {result}")
    print(f"  Expected: {expected}")
EOF

git add templates/
git commit -m "feat: Add LeetCode solution template"
git push origin main
```

### Evening Session (8-10 PM) - First GitHub Updates

#### Update Main README
```bash
cd ~/Code/Personal/ai-learning-journey
nano README.md  # or use VS Code
```

**Update the README with actual course links:**
```markdown
## 🎓 Enrolled Courses

### Primary Learning Path
1. **Python for Data Science and Machine Learning Bootcamp** (Jose Portilla)
   - Status: 📚 Starting Week 1
   - Focus: NumPy, Pandas, Scikit-learn
   - Duration: 25 hours

2. **Machine Learning A-Z** (Kirill Eremenko & Hadelin de Ponteves)
   - Status: 📅 Scheduled for Month 2
   - Focus: ML algorithms, Python & R
   - Duration: 42.5 hours

3. **Deep Learning A-Z 2026** (Kirill Eremenko & Hadelin de Ponteves)
   - Status: 📅 Scheduled for Month 4
   - Focus: Neural Networks, CNNs, RNNs
   - Duration: 22.5 hours

## 📅 This Week (Week 1: Jan 19-25)
- **Course**: Python for Data Science Bootcamp - Sections 1-4
- **LeetCode**: 10 Easy problems
- **Project**: COVID-19 data analysis with Pandas
- **Goal**: Build strong Python foundation
```

```bash
git add README.md
git commit -m "docs: Update README with enrolled courses and Week 1 plan"
git push origin main
```

#### Pin Repositories on GitHub
- [ ] Go to https://github.com/1998gsg
- [ ] Click "Customize your pins"
- [ ] Pin these 6 repos:
  1. ai-learning-journey
  2. leetcode-solutions  
  3. ml-course-projects
  4. ai-portfolio-projects
  5. daily-coding-challenge
  6. (Keep one personal project)

---

## 📚 SUNDAY (Jan 18) - 6 hours total

### Morning Session (9 AM-1 PM) - Python Course Start

#### Python for Data Science Bootcamp - Section 1-3
- [ ] **Section 1**: Course introduction (15 min)
- [ ] **Section 2**: NumPy arrays (1.5 hours)
  - Creating arrays
  - Array indexing
  - Array operations
  - Broadcasting
- [ ] **Section 3**: Pandas basics (2 hours)
  - Series and DataFrames
  - Reading CSV/Excel files
  - Basic operations
  - Indexing and selection

#### Take Notes in Jupyter
```bash
cd ~/Code/Personal/ml-course-projects/python-fundamentals/notebooks
jupyter notebook
# Open Week_01_Python_Basics.ipynb
# Follow along with course, type all code examples
```

**Important**: Don't just watch - CODE ALONG!

### Break (1-2 PM) - Lunch

### Afternoon Session (2-4 PM) - First LeetCode Problems! 🎯

#### Problem 1: Two Sum
```bash
cd ~/Code/Personal/leetcode-solutions/easy
cp ../templates/solution_template.py two_sum.py
# Solve the problem
nano two_sum.py  # or use VS Code
```

**After solving:**
```bash
git add two_sum.py
git commit -m "feat: Solve Two Sum (Easy) - Hash map approach"
git push origin main
```

#### Problem 2: Valid Parentheses
```bash
cp ../templates/solution_template.py valid_parentheses.py
# Solve the problem
```

**After solving:**
```bash
git add valid_parentheses.py
git commit -m "feat: Solve Valid Parentheses (Easy) - Stack approach"
git push origin main
```

#### Update Progress Tracker
```bash
cd ~/Code/Personal/leetcode-solutions
# Update PROGRESS.md - mark 2 problems as done
git add PROGRESS.md
git commit -m "docs: Update progress - 2/520 problems solved"
git push origin main
```

### Break (4-6 PM) - Dinner, relax

### Evening Session (8-10 PM) - Week 1 Planning

#### Create Week 1 Study Log
```bash
cd ~/Code/Personal/ai-learning-journey/weekly-logs
cat > week-01.md << 'EOF'
# Week 1: Python Fundamentals (Jan 19-25, 2026)

## 🎯 Goals
- [ ] Complete Python for Data Science Sections 1-5
- [ ] Solve 10 LeetCode easy problems
- [ ] Master NumPy and Pandas basics
- [ ] Build first data analysis project

## 📚 Course Progress
### Python for Data Science Bootcamp
- [x] Section 1: Introduction ✅ (Jan 18)
- [x] Section 2: NumPy ✅ (Jan 18)
- [x] Section 3: Pandas Basics ✅ (Jan 18)
- [ ] Section 4: Pandas Advanced
- [ ] Section 5: Data Visualization

## 💻 LeetCode Progress (2/10)
- [x] Two Sum ✅ (Jan 18)
- [x] Valid Parentheses ✅ (Jan 18)
- [ ] Best Time to Buy and Sell Stock
- [ ] Reverse Linked List
- [ ] Merge Two Sorted Lists
- [ ] Linked List Cycle
- [ ] Valid Anagram
- [ ] Binary Search
- [ ] Flood Fill
- [ ] Lowest Common Ancestor

## 📊 Daily Log

### Sunday, January 18 (Pre-Week Prep)
**Time**: 6 hours
- ✅ Completed course Sections 1-3
- ✅ Solved 2 LeetCode problems
- ✅ Set up development environment
- **Learnings**: NumPy broadcasting is powerful!
- **Challenges**: Need to practice Pandas indexing more
- **Tomorrow**: Continue with Pandas advanced features

### Monday, January 19 (Day 1) 🚀
**Plan**: 
- 8:00-9:30 PM: Section 4 (Pandas Advanced)
- 9:30-10:30 PM: Practice Pandas exercises
- 10:30-11:30 PM: Solve "Best Time to Buy and Sell Stock"

**Actual**:
[Fill in after completing]

---

## 📝 Notes & Learnings

### NumPy Key Concepts
- Arrays are faster than lists
- Broadcasting allows operations without loops
- Vectorization is the key to performance

### Pandas Key Concepts
- DataFrames = Excel on steroids
- iloc vs loc for indexing
- GroupBy for aggregations

---

## 🎯 Week End Review (Jan 25)
[Complete on Sunday]
- LeetCode: X/10 completed
- Course: X% complete
- Project: Status
- What worked well:
- What to improve:
- Next week goals:
EOF

git add week-01.md
git commit -m "docs: Create Week 1 study log with initial progress"
git push origin main
```

#### Set Daily Reminders
- [ ] Set iPhone reminders for:
  - 8:00 PM (Mon-Fri): "🔥 STUDY TIME! Open Udemy"
  - 10:30 PM (Mon-Fri): "💻 LeetCode Time!"
  - 9:00 AM (Sat-Sun): "📚 Weekend Study Marathon!"
  - 10:00 PM (Sunday): "📊 Weekly Review Time"

#### Create Accountability Post
- [ ] Post on LinkedIn: "Starting my AI learning journey! Goals: 520 LeetCode problems, 3 Udemy courses, FAANG interview in 12 months. Day 1 starts tomorrow! 🚀"
- [ ] Join r/learnmachinelearning on Reddit
- [ ] Find 1-2 study buddies (Discord, Reddit, or Twitter)

---

## ✅ Sunday Night Checklist (Before Bed)

- [ ] All software installed and tested ✅
- [ ] Jupyter notebook works ✅
- [ ] First 2 LeetCode problems solved ✅
- [ ] Week 1 plan created ✅
- [ ] Reminders set ✅
- [ ] GitHub repos updated (5+ commits today) ✅
- [ ] Udemy courses downloaded for offline ✅
- [ ] Workspace clean and ready for tomorrow ✅
- [ ] **Excited for tomorrow?** ✅

---

## 🚀 YOU'RE READY!

**Tomorrow (Monday Jan 19, 2026) at 8:00 PM** - Your official Week 1 Day 1 begins!

**What to do at 8:00 PM sharp:**
1. Close all distractions (social media, gaming, etc.)
2. Open Udemy - Python for Data Science course
3. Open Jupyter notebook
4. Open GitHub Desktop (to commit frequently)
5. Put phone in Do Not Disturb mode
6. Start Section 4!

**Remember**: 
- 3.5 hours might feel long at first - that's normal
- Take 5-min breaks every hour
- Code along, don't just watch
- Commit to GitHub every 30 minutes
- **Consistency > Perfection**

**You've got this!** 💪

The journey of 520 LeetCode problems starts with problem #1.
The journey to FAANG starts with Day 1.

**Your Day 1 is TOMORROW!** 🎯🔥

---

**Prep Completed**: Sunday, Jan 18, 2026 ✅  
**Ready to Start**: Monday, Jan 19, 2026 🚀  
**Destination**: FAANG Interview, Jan 2027 🎯
