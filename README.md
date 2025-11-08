import streamlit as st
import random

st.set_page_config(page_title="لعبة القراءة", page_icon="📚")

# CSS لتنسيق عربي أفضل
st.markdown("""
<style>
    .main { direction: rtl; }
    .stButton>button { width: 100%; }
    .question { font-size: 20px; font-weight: bold; margin-bottom: 20px; }
    .option { padding: 10px; margin: 5px; border-radius: 5px; }
</style>
""", unsafe_allow_html=True)

st.title("🎮 لعبة استراتيجيات القراءة الفعّالة")
st.markdown("---")

if 'score' not in st.session_state:
    st.session_state.score = 0
    st.session_state.current_question = 0
    st.session_state.answered = False

questions = [
    {
        "question": "ما هي الخطوة الأولى في القراءة المنظمة؟",
        "options": ["أقرأ للوضوح", "أسأل", "أجب", "راجع"],
        "correct": 0
    },
    {
        "question": "متى يجب أن أسأل الأسئلة حول النص؟",
        "options": ["قبل القراءة فقط", "بعد القراءة فقط", "قبل وأثناء وبعد القراءة", "أثناء القراءة فقط"],
        "correct": 2
    },
    {
        "question": "ما فائدة تحويل الأفكار إلى أسئلة؟",
        "options": ["لإضاعة الوقت", "لزيادة التركيز والبحث عن الإجابات", "لإنهاء القراءة بسرعة", "لا فائدة"],
        "correct": 1
    }
]

def next_question():
    st.session_state.current_question += 1
    st.session_state.answered = False

# عرض السؤال الحالي
if st.session_state.current_question < len(questions):
    q = questions[st.session_state.current_question]
    
    st.markdown(f'<div class="question">{q["question"]}</div>', unsafe_allow_html=True)
    
    col1, col2 = st.columns(2)
    
    with col1:
        if st.button(q["options"][0], key="0"):
            if 0 == q["correct"]:
                st.success("🎉 إجابة صحيحة!")
                st.session_state.score += 1
            else:
                st.error(f"❌ الإجابة الصحيحة: {q['options'][q['correct']]}")
            st.session_state.answered = True
            
        if st.button(q["options"][1], key="1"):
            if 1 == q["correct"]:
                st.success("🎉 إجابة صحيحة!")
                st.session_state.score += 1
            else:
                st.error(f"❌ الإجابة الصحيحة: {q['options'][q['correct']]}")
            st.session_state.answered = True
    
    with col2:
        if st.button(q["options"][2], key="2"):
            if 2 == q["correct"]:
                st.success("🎉 إجابة صحيحة!")
                st.session_state.score += 1
            else:
                st.error(f"❌ الإجابة الصحيحة: {q['options'][q['correct']]}")
            st.session_state.answered = True
            
        if st.button(q["options"][3], key="3"):
            if 3 == q["correct"]:
                st.success("🎉 إجابة صحيحة!")
                st.session_state.score += 1
            else:
                st.error(f"❌ الإجابة الصحيحة: {q['options'][q['correct']]}")
            st.session_state.answered = True
    
    if st.session_state.answered:
        st.button("السؤال التالي →", on_click=next_question)

else:
    st.balloons()
    st.success("🎊 انتهت اللعبة!")
    st.write(f"**النتيجة النهائية: {st.session_state.score} من {len(questions)}**")
    
    if st.button("إعادة اللعبة"):
        st.session_state.score = 0
        st.session_state.current_question = 0
        st.session_state.answered = False
        st.experimental_rerun()

st.sidebar.title("نتيجتك الحالية")
st.sidebar.write(f"**الأسئلة المجابة: {st.session_state.current_question}**")
st.sidebar.write(f"**الإجابات الصحيحة: {st.session_state.score}**")
