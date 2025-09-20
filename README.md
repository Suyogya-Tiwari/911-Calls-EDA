\# 🚨 911 Emergency Calls EDA – Montgomery County, PA



\## 📌 Overview

This project analyzes 911 emergency calls data from Montgomery County, Pennsylvania, to uncover how human daily patterns influence emergencies. The goal is to derive insights that can guide better preparedness and smarter resource allocation for first responders.





\## 🎯 Objective

"Analyzing how human daily patterns influence emergencies, and how these insights can guide better preparedness and resource allocation for first responders." 



\## 🔑 Key Insights

\- 📈 EMS dominates – Over 48,000+ EMS calls, compared to ~35,000 traffic and ~14,000 fire-related calls.  

\- ⏰ Daily patterns – Calls spike between 8 AM – 7 PM, reflecting active human hours, with noticeable drops on weekends.  

\- 📅 Monthly patterns – EMS and Fire calls dip in December, while traffic calls rise in winter (Dec–Jan).  

\- 🕒 Hourly breakdown:  

&nbsp; - EMS → peak during 10 AM – 3 PM  

&nbsp; - Traffic → peak in morning rush (7–9 AM) \& evening (4–7 PM)  

&nbsp; - Fire → spread 8 AM – 6 PM 

\- 🌍 Geographic distribution:  

&nbsp; - Traffic shows multiple dense clusters across highways.  

&nbsp; - EMS \& Fire are more spread out with no strong clustering.  

\- 📍 Top zip codes: 19401, 19464, 19403, 19446, 19406.  

\- 🏙 Top townships: Lower Merion, Abington, Norristown, Upper Merion, Cheltenham.  



---



\## 📊 Visualizations

Here are some of the most impactful plots:



1\. Total Calls over time

   !\[Total Calls](images/total\_calls.png)



2\. Monthly trends by emergency type 

&nbsp;  !\[Monthly Trends](images/monthly\_calls.png)



3\. Hourly call distribution by emergency type  

&nbsp;  !\[Hourly Distribution](images/hourly\_calls.png)



4\. Heatmap of calls by hour \& day of week  

&nbsp;  !\[Heatmap](images/heatmap\_hour\_day.png)



5\. Geographic mapping of clusters by emergency type  

&nbsp;  !\[Geo Map](images/geo\_map.png)



6\. Top 5 Zipcodes by call volume  

&nbsp;  !\[Top Zipcodes](images/top\_zipcodes.png)



7\. Top 5 Townships by call volume

   !\[Top Townships](images/top\_townships.png)





\## 🛠 Tech Stack

\- Python (Pandas, NumPy, Matplotlib, Seaborn, Plotly Express)  

\- Jupyter Notebook for interactive analysis  

\- Geospatial Visualization with Plotly  





\## 📂 Project Structure



911-Calls-EDA/

├── data/             # Raw dataset (911.csv)

├── notebooks/        # Jupyter notebooks for analysis

├── images/           # Saved plots and visualizations

├── README.md         # Project documentation

├── requirements.txt  # Project dependencies

└── LICENSE           # Project license (MIT)





\## 🚀 How to Run

1\. Clone this repo:

&nbsp;  git clone https://github.com/Suyogya-Tiwari/911-Calls-EDA.git

&nbsp;  cd 911-Calls-EDA

2.Install dependencies:

&nbsp;  pip install -r requirements.txt

3.Open the notebook:

&nbsp;  jupyter notebook 

&nbsp;  notebooks/911 eda.ipynb





📌 Conclusion

Human activity patterns strongly shape emergencies. Most calls occur during active working hours, dip on weekends, and vary by season.

📊 These insights can help first responders optimize shift schedules, resource allocation, and emergency preparedness to match real-world demand.





📜 License

This project is licensed under the MIT License – free to use and modify with attribution.





&nbsp;

