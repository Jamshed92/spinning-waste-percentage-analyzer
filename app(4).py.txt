import streamlit as st
import pandas as pd
import plotly.express as px

st.set_page_config(
    page_title="Spinning Waste Percentage Analyzer",
    page_icon="🧵",
    layout="centered"
)

st.title("🧵 Spinning Waste Percentage Analyzer")
st.write(
    "Calculate waste produced during the blow room, carding, and combing "
    "stages of textile spinning."
)

st.info(
    "Enter all weights in the same unit (kg is recommended). "
    "Each stage's waste percentage is calculated against the initial input fiber weight."
)

st.header("1. Enter batch details")
input_weight = st.number_input(
    "Initial input fiber weight (kg)",
    min_value=0.0,
    value=100.0,
    step=1.0,
    format="%.2f"
)

st.header("2. Enter waste from each process")
col1, col2 = st.columns(2)
with col1:
    blowroom_waste = st.number_input(
        "Blow room waste (kg)", min_value=0.0, value=2.0,
        step=0.1, format="%.2f"
    )
    carding_waste = st.number_input(
        "Carding waste (kg)", min_value=0.0, value=3.0,
        step=0.1, format="%.2f"
    )
with col2:
    combing_waste = st.number_input(
        "Combing waste (kg)", min_value=0.0, value=5.0,
        step=0.1, format="%.2f"
    )

total_waste = blowroom_waste + carding_waste + combing_waste

if input_weight <= 0:
    st.error("Please enter an initial fiber weight greater than zero.")
elif total_waste > input_weight:
    st.error(
        "Total waste cannot be greater than the initial input fiber weight. "
        "Please check your values."
    )
else:
    usable_fiber = input_weight - total_waste
    total_waste_percent = (total_waste / input_weight) * 100

    process_data = pd.DataFrame({
        "Process": ["Blow Room", "Carding", "Combing"],
        "Waste Weight (kg)": [blowroom_waste, carding_waste, combing_waste],
    })
    process_data["Waste (% of input)"] = (
        process_data["Waste Weight (kg)"] / input_weight * 100
    )

    st.header("3. Analysis results")
    m1, m2, m3 = st.columns(3)
    m1.metric("Total waste", f"{total_waste:.2f} kg")
    m2.metric("Total waste", f"{total_waste_percent:.2f}%")
    m3.metric("Usable fiber", f"{usable_fiber:.2f} kg")

    st.subheader("Process-wise waste")
    display_data = process_data.copy()
    display_data["Waste (% of input)"] = display_data[
        "Waste (% of input)"
    ].map(lambda value: f"{value:.2f}%")
    st.dataframe(display_data, use_container_width=True, hide_index=True)

    st.subheader("Waste distribution")
    positive_waste = process_data[process_data["Waste Weight (kg)"] > 0]
    if not positive_waste.empty:
        fig = px.pie(
            positive_waste,
            names="Process",
            values="Waste Weight (kg)",
            title="Share of total waste by process",
            hole=0.35
        )
        fig.update_traces(textposition="inside", textinfo="percent+label")
        st.plotly_chart(fig, use_container_width=True)
    else:
        st.write("No waste has been entered, so there is no waste distribution to display.")

    st.subheader("Waste percentage by process")
    bar_fig = px.bar(
        process_data,
        x="Process",
        y="Waste (% of input)",
        labels={"Waste (% of input)": "Waste (% of initial input)"},
        text_auto=".2f"
    )
    st.plotly_chart(bar_fig, use_container_width=True)

    st.subheader("4. Download results")
    result = pd.DataFrame({
        "Item": [
            "Initial input fiber",
            "Blow room waste",
            "Carding waste",
            "Combing waste",
            "Total waste",
            "Usable fiber",
            "Total waste percentage"
        ],
        "Value": [
            input_weight,
            blowroom_waste,
            carding_waste,
            combing_waste,
            total_waste,
            usable_fiber,
            total_waste_percent
        ],
        "Unit": ["kg", "kg", "kg", "kg", "kg", "kg", "%"]
    })
    st.download_button(
        "Download analysis as CSV",
        data=result.to_csv(index=False).encode("utf-8"),
        file_name="spinning_waste_analysis.csv",
        mime="text/csv"
    )

st.divider()
st.subheader("Limitations & Responsible Use")
st.caption(
    "This application uses a simple mass-balance calculation. It assumes that "
    "all waste weights belong to the same batch and that the three waste values "
    "are separate (not counted more than once). Process-wise percentages are "
    "calculated using the initial input fiber weight as the denominator. "
    "The results depend on the accuracy of the values entered and are not a "
    "replacement for verified mill production records or laboratory testing."
)
st.caption("AI234 Capstone Project | Textile Engineering | MUET Jamshoro")
