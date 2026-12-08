## Christian Mpabuka — PinkMap AI Applications Portfolio
## Professor: Sitaram Ayyagari
## Course: ITAI 2277 — Artificial Intelligence Applications
## Project: PinkMap — Traffic-Aware Navigation for Houston
## Team: Phu, Jose, Mary, and Christian Mpabuka
## Project repository: https://github.com/phunguyenm/PinkMap
## My GitHub profile: https://github.com/ChristianMp15
## About This Portfolio
This portfolio documents my work and learning throughout the ITAI 2277 PinkMap project. PinkMap is a team-developed, Houston-focused navigation prototype that helps users compare routes using traffic-aware travel-time estimates. The project combines an interactive mapping application with a data collection and machine-learning workflow.

My contributions focused on technical planning, traffic-pattern analysis, baseline modeling, model evaluation, error analysis, and demonstrating and improving the navigation application. The project was completed collaboratively; this README distinguishes my documented responsibilities from shared team deliverables.
Project Objective
The goal of PinkMap is to help Houston-area students and residents understand how traffic affects travel time and compare available routes. The application compares Mapbox's traffic-aware travel-time estimate with a typical-time reference.

The core traffic measure is:
Traffic delay = traffic travel time - typical travel time
- A positive delay means the traffic estimate is slower than typical.
- A negative delay means the traffic estimate is faster than typical.
- A delay close to zero means the traffic estimate is close to the typical duration.
The project explores how route, distance, and time-related data could be used to predict traffic delay. It is an academic prototype, not a production navigation service.
My Work Across the Course Phases
Phase 1 — Project Proposal, Technical Planning, and Architecture
My documented responsibility: Technology, data sources, and tools

For Phase 1, I contributed the technical planning section of the team proposal. I described the proposed technologies and explained how the application could be assembled.
What I worked on
- Outlined the frontend direction using HTML, CSS, and JavaScript with an interactive map library.
- Documented the proposed Python backend direction, including Flask or FastAPI as options.
- Identified PostgreSQL and SQLAlchemy as the proposed database approach.
- Compared mapping and traffic data sources, including OpenStreetMap/Nominatim, Mapbox Directions, Google Maps Platform, and Apple/Bing Maps.
- Explained why Mapbox traffic-aware routing was selected for the minimum viable product.
- Documented the use of GitHub for version control and Figma for collaborative interface planning.
- Considered hosting options and project risks, including API limits and data coverage.
What I learned
I learned how to translate an application idea into a technical plan, compare APIs and data providers, consider cost and access constraints, and select technologies based on the requirements of a project.

Phase 1 source: 04_Source_Materials/Phase1_Project_Journal.docx
Phase 2 — Data Pipeline, Traffic-Pattern Analysis, and Baseline Modeling
My documented responsibility: Pattern analysis, baseline modeling, and synthesis

During Phase 2, I worked with the team's initial route observations to understand the difference between traffic travel time and typical travel time.
What I worked on
- Analyzed the initial traffic-time-versus-typical-time comparison.
- Identified that 7 of the 10 initial route observations were faster than typical and 3 were slower.
- Highlighted three slower observations documented in the journal:
  - Route 8: +34.8 seconds
  - Route 10: +45.3 seconds
  - Route 13: +50.7 seconds
- Built and evaluated a simple baseline that used Mapbox's typical duration as the prediction.
- Built and evaluated a small linear model using distance and typical duration.
- Compared model results using Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE).
- Explained what the early results did and did not establish, given the very small dataset.
Phase 2 results recorded in the journal
Model	Test MAE	Test RMSE
Typical-time baseline	54.9 seconds	55.1 seconds
Small linear model	30.5 seconds	34.0 seconds


The Phase 2 journal explicitly treats these results as proof of concept because the dataset contained only 10 observations and the test set contained only 2 rows.
What I learned
I gained experience interpreting route data, identifying traffic patterns, establishing a simple baseline, comparing a linear model with that baseline, and communicating why a small test sample cannot support broad performance claims.

Phase 2 source: 04_Source_Materials/Phase2_Project_Journal.docx
Phase 3 — Model Evaluation, Error Analysis, and Application Demonstration
My documented responsibility: Performance on the held-out test, error analysis, and application demo

In Phase 3, the team expanded the dataset and compared more advanced prediction approaches. My documented presentation section focused on the final test results, where the model performed less well, and demonstrating the application.
Dataset used for Phase 3
- 1,455 Mapbox route-time observations.
- 15 fixed Houston-area trips.
- Collection period: October 7–26, 2026.
- Chronological split by collection runs:
  - Training: 1,005 rows
  - Validation: 135 rows
  - Test: 315 rows
These are Mapbox estimates, not GPS-measured actual journey durations.
Model evaluation
The team compared a zero-delay baseline, Linear Regression, and Random Forest configurations. The selected Random Forest used 100 trees, a maximum depth of 4, and a minimum leaf size of 8.
Test metric	Zero-delay baseline	Selected Random Forest
MAE	55.08 seconds	48.53 seconds
RMSE	80.79 seconds	74.08 seconds
Test observations	315	315


The selected Random Forest reduced test MAE by approximately 11.9% compared with the zero-delay baseline.
Error analysis I presented
- The model's mean residual was approximately -5.9 seconds, indicating slight overprediction on average under the residual definition used in the project.
- Rush-hour MAE was 108.97 seconds across 45 test observations.
- MAE during other hours was 38.45 seconds across 270 observations.
- The largest individual peak-period error was 480.5 seconds.
This analysis showed that the model still struggled more during rush hour and that additional peak-period observations were needed.
Application demonstration
I presented the current PinkMap application and demonstrated how a user can select a trip, request route options, compare traffic time with typical time, and inspect the least-congested option.

Important distinction: The Phase 3 trained notebook model remains separate from the live application. The application uses Mapbox route results and its route-comparison logic; the trained model has not yet been integrated into the live app.

Phase 3 source: 04_Source_Materials/Phase3_Team_Presentation.pptx
Application Improvements Documented in This Portfolio
In addition to the course-phase work, I updated the PinkMap HTML application to improve the live-navigation demonstration.
Driving and walking markers
- Driving mode displays a moving car marker.
- Walking mode displays a pedestrian marker.
- The JavaScript travel-mode change handler refreshes the marker when the user switches between driving and walking.
- The marker mode is refreshed when GPS navigation or simulated movement starts.
Navigation demonstration features
The updated application source also contains the live-navigation controls and logic developed during the project work, including GPS position watching, simulated movement, route-following marker movement, and off-route rerouting behavior.

GPS navigation requires browser location permission. Simulation is available for demonstrating movement without relying on the device's live GPS position.

Application file: 03_Application/PinkMap_App.html
Tools and Concepts I Practiced
Area	Tools and concepts
Web application	HTML, CSS, JavaScript
Interactive maps	Mapbox GL JS
Routing	Mapbox Directions API, driving-traffic and pedestrian routing
Geographic/place data	OpenStreetMap, Nominatim
Data collection	Python, scheduled GitHub Actions workflow
Data analysis	pandas, structured CSV data, exploratory analysis
Feature engineering	Traffic delay, cyclic time features, weekday/weekend and rush-hour indicators
Machine learning	Linear Regression, Random Forest
Model evaluation	Chronological train/validation/test splits, MAE, RMSE, error analysis
Development workflow	Git, GitHub, documentation, team presentations


What I Learned
Through this project, I developed a better understanding of the full AI application workflow:
1. Define a real-world problem and translate it into application requirements.
2. Select suitable APIs and tools based on project needs and constraints.
3. Collect and organize structured data.
4. Clean data and engineer meaningful features.
5. Avoid target leakage by excluding fields that contain the prediction answer.
6. Use chronological validation to evaluate future observations separately from earlier training data.
7. Compare simple baselines with machine-learning models.
8. Interpret MAE and RMSE and communicate model limitations.
9. Demonstrate an interactive application and explain how the user-facing experience relates to the data workflow.
10. Collaborate through shared source code, project journals, presentations, and GitHub.
Limitations and Future Improvements
The project results should be interpreted carefully:
- Travel times in the dataset are Mapbox estimates, not actual GPS-measured commute times.
- The model was tested on 15 fixed trips; performance on unseen routes has not been established.
- Rush-hour prediction errors were substantially higher than errors at other times.
- The trained notebook model is not yet connected to the live navigation application.
- The 11.9% improvement refers to lower prediction MAE, not a measured reduction in journey time, fuel use, or cost.
Future work
- Collect more observations across multiple days and peak periods.
- Test generalization to routes not used in model training.
- Use rolling time-based evaluation and a new future holdout.
- Investigate ways to improve rush-hour predictions.
- Integrate the trained model into the application through a prediction service.
- Add automated tests and further application documentation.
Portfolio Files
This portfolio folder is organized as follows:
PinkMap_Portfolio_Christian_Mpabuka/
│
├── README.md
│
├── 01_Personal_Report/
│   ├── PinkMap_Personal_Project_Report_Christian_Mpabuka.docx
│   ├── PinkMap_Personal_Project_Report_Christian_Mpabuka.pdf
│   └── INDIVIDUAL_CONTRIBUTION.md
│
├── 02_Presentation/
│   ├── PinkMap_Portfolio_Christian_Mpabuka.pptx
│   └── Pf_Christian_Mpabuka_ITAI_2277.pdf
│
├── 03_Application/
│   ├── PinkMap_App.html
│   └── PinkMap_App_Demo_Screenshot.jpg
│
├── 04_Source_Materials/
│   ├── Phase1_Project_Journal.docx
│   ├── Phase2_Project_Journal.docx
│   ├── Phase2_Team_Presentation.pptx
│   └── Phase3_Team_Presentation.pptx
│
└── 05_Demo_Media/
    └── PinkMap_Demo_ITAI_2277.mp4
The main PinkMap repository may also contain the original notebooks, collector, workflow configuration, and dataset. Keep those original project files alongside this portfolio material.
Links
- PinkMap project repository: https://github.com/phunguyenm/PinkMap
- My GitHub profile: https://github.com/ChristianMp15
Closing
PinkMap gave me the opportunity to work across application planning, API and mapping technologies, data analysis, machine-learning evaluation, and technical presentation. It strengthened my interest in building practical AI applications and gave me experience explaining both the value and limitations of an AI-driven solution.

This is an academic team project portfolio. Individual contributions are described according to the course journals and presentations; shared team outcomes are not represented as individual work.
