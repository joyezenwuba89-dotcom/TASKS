

Daily Habits & Wellness Patterns Explorer


Project Description

Daily Habits & Wellness Patterns Explorer is a React and JavaScript web application that examines how everyday behaviors—sleep duration, physical activity, sedentary time, and stress indicators—interact across multi-day cycles. Most personal wellness tools display each metric in isolation, making it difficult to see lagged relationships such as how a short night of sleep affects next-day movement or energy expenditure.
The application loads anonymized wearable logs and public health indicators, computes summary statistics and rolling correlations directly in the browser, and renders linked interactive charts inside a single dashboard. Running all aggregation client-side with pre-cleaned datasets removes backend overhead and keeps the scope realistic to complete before the end of the semester.

Data Sources and Usage

• Primary source — FitBit Fitness Tracker Data (Kaggle): Anonymized daily and minute-level records of step counts, active minutes, sedentary minutes, calories burned, heart rate, and sleep logs from consenting participants. I will remove duplicate entries and incomplete logs offline, convert the CSV tables into compact JSON files bundled with the app, and group metrics by participant ID and day of the week.
• Secondary source — World Bank Open Data Health Indicators API: Public country-level indicators, including life expectancy and prevalence of insufficient physical activity, fetched directly via REST API without authentication keys. These figures provide macro-level population benchmarks alongside individual daily patterns.

Proposed Visualizations and Interactivity

Built with React and JavaScript, the dashboard pairs D3.js for custom analytical layouts with Chart.js for responsive summary views.
• Sleep vs. activity scatter plot (D3.js): Plots nightly sleep duration against next-day step count or vigorous active minutes, complete with a toggleable trend line and live Pearson correlation readout. Users can brush over any cluster of points to highlight the matching days across all other views.
• Weekly rhythm heatmap (D3.js): Maps average steps, sleep hours, or sedentary minutes across days of the week and hours of the day. Hover tooltips report exact means, medians, and underlying sample counts so sparse buckets are easy to spot.
• Linked filter controls and comparison bars (Chart.js): Dropdowns and range sliders let users filter by weekday versus weekend, activity tier, or minimum sleep threshold. Adjusting any control updates side-by-side distribution bars and summary KPIs in real time.

