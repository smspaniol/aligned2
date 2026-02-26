import streamlit as st

st.set_page_config(page_title="AlignED: Backward Design Tool", layout="wide")

st.title("🎯 AlignED")
st.subheader("Design your course by starting with the end in mind.")

# Mapping logic for suggestions
alignment_map = {
    "Analyze/Evaluate": {
        "outcomes": "Critically assess the impact of [Topic] on [Field].",
        "assessments": "Case study analysis, peer-reviewed essay, or a formal debate.",
        "activities": "Socratic seminars, 'Devil's Advocate' discussions, or data modeling."
    },
    "Apply/Create": {
        "outcomes": "Develop a functional [Product/Solution] to address [Problem].",
        "assessments": "Project portfolio, prototype build, or a coding challenge.",
        "activities": "Hands-on lab sessions, design sprints, or simulation exercises."
    },
    "Remember/Understand": {
        "outcomes": "Identify and explain the core principles of [Topic].",
        "assessments": "Multiple-choice quiz, concept mapping, or a short oral presentation.",
        "activities": "Interactive lectures, flashcard drills, or 'Think-Pair-Share' moments."
    }
}

# App Layout
col1, col2 = st.columns([1, 2])

with col1:
    st.markdown("### 1. Choose your Starting Point")
    mode = st.radio("What do you already have ready?", 
                    ["I have a Learning Outcome", "I have an Assessment", "I have a Learning Task"])
    
    user_text = st.text_area("Enter your idea here:", placeholder="e.g., Students will learn to code in Python...")
    level = st.select_slider("What is the cognitive level?", 
                             options=["Remember/Understand", "Analyze/Evaluate", "Apply/Create"])
    
    generate = st.button("Generate Alignment Suggestions")

with col2:
    st.markdown("### 2. Your Aligned Course Map")
    if generate:
        suggestions = alignment_map[level]
        
        # Logic to display suggestions based on what the user DIDN'T provide
        if mode == "I have a Learning Outcome":
            st.info(f"**Your Outcome:** {user_text}")
            st.success(f"**Suggested Assessment:** {suggestions['assessments']}")
            st.warning(f"**Suggested Activity:** {suggestions['activities']}")
            
        elif mode == "I have an Assessment":
            st.success(f"**Your Assessment:** {user_text}")
            st.info(f"**Suggested Outcome:** {suggestions['outcomes']}")
            st.warning(f"**Suggested Activity:** {suggestions['activities']}")
            
        else: # I have a Task
            st.warning(f"**Your Activity:** {user_text}")
            st.info(f"**Suggested Outcome:** {suggestions['outcomes']}")
            st.success(f"**Suggested Assessment:** {suggestions['assessments']}")
    else:
        st.write("Input your data on the left to see the suggestions appear here.")

st.divider()
st.caption("AlignED v1.0 - Built for Faculty Excellence")
