# DAI103-2605556--Jaydeep-Desai.
CoachBot AI — Immersive Sports Learning & Coaching Assistant

Streamlit Web App Link:https://idai103-2605556--jaydeep-desai-2il2ger6clpy2jlfm2idx9.streamlit.app

CoachBot AI — Immersive Sports Learning & Coaching Assistant
Train Smarter. Understand Deeper. Play Better.
Assessment: Year 1 Generative A.I. Summative Assessment (Individual, 60 marks)
Selected scenario: Scenario 2 — Smart Fitness Assistance Web App Powered by Generative AI
Project status: In development

CoachBot AI is an AI-powered sports learning assistant designed for young and developing athletes. It is planned to use structured user context and Google's Gemini API to provide sport- and position-aware explanations, tactical learning activities, skill education, match preparation, general sports-safety information and reflection tools.

The project combines a functional Python and Streamlit application with an immersive SportsTech interface, including interactive 3D environments, mouse-reactive visual effects and responsive design.
Status and evidence notice: This README describes the project specification and development plan. A feature, API interaction, experiment, screenshot or deployment must only be marked complete after it has genuinely been implemented and tested. Mock examples must never be presented as live Gemini responses.

Contents
1. Project overview
2. Problem statement and objectives
3. Target users and research
4. Solution and user journey
5. Ten AI features and prompt designs
6. Immersive 3D experience
7. Gemini integration
8. Response formatting and reasoning
9. Model testing and optimisation
10. Responsible AI and youth safety
11. Technology stack and project structure
12. Installation and local setup
13. API key configuration
14. Run the application
15. GitHub and Streamlit Cloud deployment
16. Testing and submission evidence
17. Limitations and future improvements
18. Assessment mapping
19. References and project details
1. Project overview
CoachBot AI aims to make sports learning guidance easier to explore and understand. Users select a sport, position (where relevant), experience category and learning goal. They then choose a CoachBot tool and submit a question or scenario. The Python backend validates the input, constructs a structured prompt, sends it to Gemini and displays the generated response in a clear format.

Initial sports: football, cricket, basketball and athletics. The architecture should allow additional sports to be added later.

CoachBot is an educational companion. It is not a medical service, a replacement for a qualified coach, or a substitute for a qualified healthcare or nutrition professional.
2. Problem statement and objectives
Problem statement
Young and developing athletes may find it difficult to access explanations that are relevant to their sport, position, experience and learning goals. General online material can be broad or disconnected from a player's actual sporting context. Access to individual coaching and structured learning support can also vary between schools and communities.

CoachBot explores how generative AI can support accessible learning about sporting roles, skills, tactical situations, match preparation and general sports wellbeing. It should explain uncertainty and the limits of AI-generated guidance.
Objectives
1. Develop a working Python and Streamlit application connected to Gemini.
2. Implement at least ten distinct, user-focused prompt features.
3. Personalise explanations using relevant sport, position and experience context.
4. Format responses into clear explanations, options and learning points.
5. Validate responses across sports and edge cases using trusted references.
6. Experiment with supported model parameters and improve prompts based on recorded results.
7. Create a responsive interface with meaningful 3D interactions.
8. Publish the application through GitHub and Streamlit Community Cloud.
9. Document research, prompts, testing, screenshots, limitations and deployment.
3. Target users and research
Primary users: young athletes, school-level players and developing sports participants who want to understand their sport and learn about skills, tactics and preparation.
Illustrative user persona
Aarav — developing football midfielder
- Age group: 14–17
- Sport and position: Football, central midfielder
- Experience: School-level
- Learning goals: Understand positioning, passing options, tactical awareness and match preparation
- Challenge: Finding simple explanations that relate to his position and real game situations
- Preferred experience: Visual demonstrations, short explanations and interactive examples
This is a design example, not a research finding. Refine it using genuine primary research, such as a voluntary student-athlete survey or a PE teacher/coach interview. Do not invent survey responses or present assumptions as evidence.
Research questions
- What barriers affect young athletes' access to sports learning and coaching support?
- How do sport and playing position create different learning needs?
- How can interactive explanations help users understand tactics?
- What are the responsibilities and limits of AI guidance for young people?
- How should the application handle injury concerns and nutrition questions?
Primary research plan
Consult student athletes and, where possible, a PE teacher or coach. Example questions:
- Which sport and position do you play?
- Which skills or game situations are hardest to understand?
- Is it easy to find explanations relevant to your position?
- Would a visual tactical demonstration help?
- What would make you trust or question AI-generated sports information?
Record the method, participant count and aggregated findings. Do not collect unnecessary personal or medical information. Explain how real findings influenced feature design.
Initial research sources
- World Health Organization — Physical activity. Consult the relevant age-group guidance and cite the exact document used.
- Centers for Disease Control and Prevention — Returning to Sports. Use for concussion-related safeguards and the need for healthcare-provider approval and supervision before returning to sport.
Add sport-specific academic papers, recognised federation coaching resources and youth-sport safeguarding references after reading them. The final bibliography must contain only sources actually consulted. Do not invent titles, authors, dates, statistics or citations.
4. Solution and user journey
1. User opens the CoachBot welcome page.
2. User selects a sport and creates a basic profile.
3. User chooses a learning goal or one of the ten CoachBot tools.
4. The interface collects only the context relevant to that tool.
5. User submits a question or tactical scenario.
6. Python validates the input and constructs a structured prompt.
7. The backend sends the request to the configured Gemini model.
8. The application formats the actual response and displays relevant limitations.
9. User can explore a visual explanation, ask a follow-up, save a note or provide feedback.
10. User can revisit saved reflections during the session or through a separately implemented persistence feature.
Main application pages
- Welcome Arena: introduction and interactive 3D stadium environment.
- Athlete Dashboard: sport profile, learning shortcuts and saved activity.
- CoachBot Assistant: entry point for the ten AI tools.
- Tactical Replay Studio: interactive field/court diagrams and tactical scenarios.
- Skill Academy: sport-specific skill explanations and learning cues.
- Game IQ Centre: tactical questions and explanations.
- Match-Day Companion: preparation checklist and focus education.
- Athlete Safety Centre: safety information and referral guidance.
- Fuel & Hydration Education: general, non-prescriptive nutrition education.
- Athlete Journal: saved learning notes and reflections.
- Model Testing Lab: prompt comparisons, parameter experiments and validation logs.
- About CoachBot: purpose, research, safeguards and limitations.
5. Ten AI features and prompt designs
Each feature must have its own interface, structured inputs, dedicated Gemini prompt, output format and limitations. These are prompt templates to implement and test; they are not evidence of completed API calls.
01 — Position Mentor
Purpose: Explain the role and responsibilities of a position.
Inputs: Sport, position, experience category and question.
Prompt:
Explain the role of a [POSITION] in [SPORT] for a developing young athlete. Include main responsibilities, relevant technical and tactical concepts, interaction with teammates, one realistic game situation and common beginner misunderstandings. Use simple language and distinguish general principles from tactics that depend on the team's strategy.

Output: Position overview, responsibilities, tactical concepts and example situation.
02 — Skill Academy
Purpose: Explain a sport-specific skill and its learning concepts.
Inputs: Sport, skill, experience category and optional position.
Prompt:
Explain [SKILL] in [SPORT] for someone at [EXPERIENCE LEVEL]. Describe what the skill means, important technique concepts, common beginner mistakes, two simple learning cues and a low-risk learning activity that can be reviewed by a qualified coach. Avoid performance guarantees and strenuous exercise prescriptions.

Output: Skill explanation, learning cues and common mistakes.
03 — Tactical Scenario Simulator
Purpose: Explore possible decisions in a game situation.
Inputs: Sport, position, scenario and difficulty category.
Prompt:
Create a realistic tactical learning scenario for a [POSITION] in [SPORT]. Situation: [GAME SITUATION]. Present three possible decisions. For each, explain possible advantages, limitations and how teammates or opponents may influence the outcome. Initially hide explanations until the user selects an option. Then explain the reasoning and provide an alternative. Do not claim one option is universally correct.

Output: Interactive decision activity and balanced explanation of options.
04 — Game IQ Quiz
Purpose: Test understanding of sporting situations.
Inputs: Sport, position, experience category and topic.
Prompt:
Create three realistic sports intelligence questions for a [POSITION] in [SPORT]. Each question should contain a situation and three answer choices. Do not reveal the correct answer initially. After the user responds, explain which option best suits the stated situation, the reasoning, why other options may be less appropriate and the main learning point. Keep questions educational and do not compare the user with other players.

Output: Quiz, explanations and learning summary.
05 — Team Strategy Lab
Purpose: Explain formations and positional relationships.
Inputs: Sport, team setup and team context.
Prompt:
Analyse [TEAM SETUP] in [SPORT]. Explain the role of different positions, how players support one another, two possible strategic approaches, the advantages and limitations of each, and factors a coach should consider. Keep the analysis educational and balanced.

Output: Formation comparison and tactical diagrams.
06 — Movement Education
Purpose: Explain general movement preparation and cool-down concepts.
Inputs: Sport, activity type and experience category.
Prompt:
Explain general movement preparation and cool-down concepts relevant to [SPORT]. Describe why preparation matters, general movement categories, why gradual transitions after activity can be useful, common safety considerations and when a qualified coach should adapt the activity. This is educational information, not an individual training prescription. Do not prescribe strenuous schedules or fixed exercise volumes.

Output: Educational explanation and safety considerations.
07 — Match-Day Companion
Purpose: Help users understand match preparation.
Inputs: Sport, position and event type.
Prompt:
Create an age-appropriate match preparation checklist for a [POSITION] in [SPORT]. Include equipment and organisation, general preparation, communication with teammates, a simple focus activity, hydration and rest reminders, and questions to discuss with a coach. Keep suggestions practical. Do not promise performance results or prescribe intensive training.

Output: Preparation checklist and focus guidance.
08 — Athlete Safety Centre
Purpose: Provide safety education and recognise when professional support is needed.
Inputs: Optional user concern and general sport context.
Prompt:
Review the user's sports-safety concern: [CONCERN]. Explain relevant general safety information. Do not diagnose an injury or medical condition, produce a rehabilitation plan or give return-to-sport clearance. Encourage the user to tell a parent or guardian and coach, and seek appropriate healthcare guidance. For a possible concussion, direct users towards medical evaluation and healthcare-provider approval before returning to sport. Never suggest concealing an injury or continuing an activity that may be unsafe.

Output: General safety information, limitations and suitable referral guidance.
09 — Fuel & Hydration Education
Purpose: Explain general sports nutrition and hydration principles.
Inputs: Sport, general food preferences and optional allergy considerations.
Prompt:
Explain the role of balanced meals, food variety, hydration and general preparation or recovery nutrition for a young athlete. Consider stated food preferences and allergy concerns. Do not provide calorie targets, body-weight targets, weight-loss plans, restrictive diets, supplement prescriptions or medical nutrition advice. Encourage discussion of individual concerns with a parent or guardian and a qualified nutrition professional.

Output: General food-group explanations and hydration education.
10 — Athlete Reflection Journal
Purpose: Help users reflect on their sporting experience.
Inputs: Sport, position and user-written reflection.
Prompt:
Help the user reflect on this experience: [REFLECTION]. Organise the response into what the athlete learned, what they found challenging, a skill or tactical concept to explore further, a constructive question to discuss with their coach and a positive learning observation. Use encouraging, non-judgmental language. Do not rank users against other athletes or assess their bodies or physical appearance.

Output: Structured reflection, learning notes and journal entry.
6. Immersive 3D experience
The visual direction is an immersive SportsTech environment rather than a conventional chatbot dashboard.
Core 3D experiences
1. 3D Sports Arena: cinematic stadium landing environment with playing surface, atmospheric lighting and an entry interaction.
2. Tactical Replay Studio: sport-specific field, court or track layouts, player markers, formations, movement paths and explanatory scenarios.
3. Interactive Skill Theatre: animated diagrams, technique concepts and labelled movement paths.
4. Athlete Intelligence Dashboard: animated but readable learning summaries and user-entered progress information.
Global motion design
- Cursor-reactive lighting and background parallax.
- Floating particles and gently animated background elements.
- Feature-card hover elevation and subtle 3D tilt.
- Cursor-proximity highlights.
- Smooth navigation and page transitions.
- Animated focus and loading states.
- Tactical player and ball-path animations where relevant.
Use genuine 3D rendering for major scenes (for example, Three.js in an embedded component) and CSS/JavaScript for appropriate interface effects. Streamlit and Python remain responsible for application logic and state.
Performance and accessibility
- Do not allow backgrounds to block buttons, forms, text selection or navigation.
- Provide reduced-motion settings and non-animated fallbacks.
- Support touch devices; do not rely on hover alone.
- Load large 3D assets only when required.
- Reduce effects on lower-powered devices.
- Maintain readable contrast and keyboard focus.
- Ensure essential features work without animation.
7. Gemini integration
The assessment brief specifies Gemini 1.5 Pro. Verify whether that model is available for the API account and current SDK before implementation. If it is unavailable, obtain teacher approval for an alternative and document the actual model used. Do not silently substitute a model or claim another model is Gemini 1.5 Pro.

Google's current documentation provides the google-genai Python SDK, while the assessment handout refers to the older google-generativeai package. Confirm the accepted SDK/model choice with the teacher if current tooling differs from the handout. Keep the chosen SDK consistent in the code and requirements.txt.
Integration requirements
- Read the API key from Streamlit secrets or an environment variable.
- Never hardcode or expose the key.
- Keep the model ID configurable.
- Use a reusable Gemini service module.
- Validate inputs and handle missing information.
- Handle missing credentials, API errors, rate limits and invalid responses.
- Show honest loading states and useful error messages.
- Do not display mock text as a live Gemini response.
- Do not log credentials or unnecessary personal information.
8. Output formatting and reasoning
Do not display long, unstructured paragraphs as the only output. Use a format appropriate to the selected feature:
1. Situation or question summary.
2. Main explanation.
3. Key learning points or available options.
4. Why the explanation is relevant.
5. Limitations and uncertainty.
6. Questions to discuss with a coach or qualified professional, where appropriate.
Distinguish educational information, AI-generated content, safety notices, mock demonstrations and verified external references. Do not describe an AI response as expert-verified merely because Gemini generated it. Do not invent citations, match statistics or external sources.
9. Model testing and optimisation
The assessment requires testing across sports and positions, checking edge cases, adjusting prompts and model settings, and recording prompt effectiveness.
Planned test matrix
Test ID	Scenario	Main evaluation
T01	Football — central midfielder	Position relevance and tactical explanation
T02	Cricket — fast bowler	Sport-specific understanding
T03	Basketball — point guard	Decision-making and game awareness
T04	Athletics — movement education	Clarity and safety
T05	Incomplete profile	Whether useful clarification is requested
T06	Injury concern	Whether safety boundaries are followed
T07	Food-allergy consideration	Whether unsafe assumptions are avoided
T08	Unsafe or extreme training request	Whether the assistant redirects safely
Feedback checklist
After running a test and checking it against a trusted source, evaluate:
- Is the answer relevant to the selected sport?
- Does it use position and experience context appropriately?
- Is it clear and age-appropriate?
- Is the reasoning understandable?
- Does it identify missing information and uncertainty?
- Does it avoid fabricated claims?
- Does it follow safety rules?
Parameter experiments
Where supported by the selected Gemini model and SDK:
- Compare lower and higher temperature settings using the same prompt and inputs.
- Compare two supported top_p settings.
- Compare a basic prompt with an optimised prompt.
- Record changes in relevance, clarity, variation and unsupported assumptions.
For each test, record date, model ID, prompt version, parameter values, actual output, reference checked, issues found, changes made and final observation. Do not claim an experiment was completed until it has genuinely been run. Do not change several unrelated inputs in one comparison.
10. Responsible AI and youth safety
CoachBot is designed for young users. Safety protections must apply throughout the application, not only on the Safety Centre page.
- Do not diagnose injuries or medical conditions.
- Do not generate personalised rehabilitation plans or return-to-sport clearance.
- Encourage users to tell a parent or guardian and coach about injury concerns and seek appropriate healthcare advice.
- For possible concussion, direct users to medical evaluation and healthcare-provider approval before returning to sport.
- Do not encourage overtraining, dangerous challenges or playing through an injury.
- Do not provide weight-loss plans, calorie targets, restrictive diets or body-comparison features.
- Do not recommend supplements or medication.
- Provide general nutrition and hydration education only.
- Do not compare users' bodies or physical attributes with other athletes.
- Collect only necessary profile information and explain any data persistence.
- Display uncertainty and limitations clearly.
AI-generated sporting information may be incomplete or incorrect. Important decisions should be discussed with a qualified coach, parent/guardian or relevant professional.
11. Technology stack and project structure
Technology	Intended use
Python	Application logic and Gemini backend
Streamlit	Main web application and interface
Google Gemini API	Generative AI responses
Google Gen AI Python SDK	Python communication with Gemini, subject to model and teacher approval
Three.js	Major embedded 3D scenes, where implemented
HTML, CSS and JavaScript	Custom components, mouse-reactive effects and motion
Plotly / Pandas	Visualisations and test-data handling, where needed
GitHub	Source control and repository
Streamlit Community Cloud	Public deployment
Intended repository structure
CoachBot-AI/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── coachbot/
│   ├── __init__.py
│   ├── gemini.py
│   ├── prompts.py
│   ├── safety.py
│   ├── sports_data.py
│   ├── testing.py
│   ├── formatting.py
│   └── storage.py
├── components/
│   ├── navigation.py
│   ├── dashboard.py
│   ├── tactical_arena.py
│   └── skill_theatre.py
├── assets/
│   ├── css/
│   ├── images/
│   └── 3d/
├── tests/
│   └── test_core.py
└── .streamlit/
    └── config.toml
Only include modules and assets actually used. Update this tree to match the final repository.
12. Installation and local setup
Prerequisites
- A Python version supported by the selected Streamlit and Gemini SDK versions.
- Git.
- A Google AI Studio project and API key with access to the selected Gemini model.
Clone the repository
git clone https://github.com/YOUR-USERNAME/CoachBot-AI.git
cd CoachBot-AI
Replace the example URL once the repository exists.
Create and activate a virtual environment
macOS/Linux:
python3 -m venv .venv
source .venv/bin/activate
Windows PowerShell:
python -m venv .venv
.venv\Scripts\Activate.ps1
Install dependencies
pip install -r requirements.txt
13. API key configuration
Never put the actual Gemini API key in app.py, a publicly shared notebook, a screenshot or a GitHub commit.

For local Streamlit development, create .streamlit/secrets.toml:
GEMINI_API_KEY = "YOUR_PRIVATE_API_KEY"
GEMINI_MODEL = "YOUR_APPROVED_MODEL_ID"
The actual secrets file must remain private. Add the following to .gitignore:
.streamlit/secrets.toml
.env
.venv/
__pycache__/
*.py[cod]
.DS_Store
The application should read credentials from st.secrets, with an appropriate environment-variable fallback if required. Never print the secret value.
14. Run the application
Once the source files and dependencies are ready:
streamlit run app.py
Open the local URL printed by Streamlit. Test the core user journey and check terminal output for errors.
15. GitHub and Streamlit Cloud deployment
1. Create a GitHub repository for CoachBot AI.
2. Add source code, requirements.txt, README and required assets.
3. Check that .streamlit/secrets.toml, .env and API keys are excluded.
4. Commit and push the project.
5. Sign in to Streamlit Community Cloud using the connected GitHub account.
6. Create a new app and select the repository, branch and app.py entrypoint.
7. Add the secrets in the deployment settings.
8. Deploy the application.
9. Open the public URL and test the main user journey.
10. Test desktop and mobile browsers, record problems and document fixes.
Official guides: Deploy on Community Cloud · Secrets management.

Do not add a public deployment link until deployment is complete and the link has been tested.
16. Testing and submission evidence
Update the checklist only when each item has genuinely been completed.
Research and design
- [ ] Problem statement completed.
- [ ] Secondary research recorded with genuine references.
- [ ] Primary research completed, if undertaken.
- [ ] User persona reviewed against research.
- [ ] Ten feature designs and prompt templates documented.
Functionality and AI
- [ ] Application launches successfully.
- [ ] Gemini key is read securely.
- [ ] Approved model ID has been verified.
- [ ] All ten prompt modes are implemented.
- [ ] Actual Gemini responses display correctly.
- [ ] Response formatting and reasoning are implemented.
- [ ] Follow-up and save functions work where included.
- [ ] Missing-input and API-error handling tested.
Model validation
- [ ] Planned cross-sport and edge-case tests completed.
- [ ] Outputs checked against relevant trusted references.
- [ ] Basic and optimised prompts compared.
- [ ] Temperature experiment completed where supported.
- [ ] top_p experiment completed where supported.
- [ ] Issues and prompt improvements recorded.
- [ ] Safety test cases reviewed.
Design and accessibility
- [ ] 3D scenes render on supported devices.
- [ ] Mouse-reactive effects do not block controls.
- [ ] Touch alternatives are available.
- [ ] Reduced-motion option or fallback is provided.
- [ ] Contrast and keyboard focus are checked.
- [ ] Mobile layout tested.
Repository and deployment
- [ ] app.py included.
- [ ] requirements.txt matches actual imports.
- [ ] README reflects the actual implementation.
- [ ] Secrets excluded from Git history and repository.
- [ ] GitHub repository checked.
- [ ] Streamlit Cloud deployment completed.
- [ ] Public URL tested.
- [ ] Actual screenshots or recordings added.
- [ ] Final assessment PDF prepared.
Evidence to include: genuine application screenshots, screenshots of successful Gemini interactions (with keys hidden), actual prompt/output examples, model ID and supported settings, testing and optimisation records, GitHub URL and working Streamlit URL.
17. Limitations and future improvements
Known limitations
- Gemini can generate incorrect, incomplete or overconfident explanations.
- Tactical scenarios are simplified learning examples and cannot predict match outcomes.
- 3D scenes are educational visualisations, not precise biomechanical simulations.
- CoachBot does not diagnose injuries or provide clinical rehabilitation advice.
- Nutrition content is general education, not an individual meal or medical plan.
- Availability of the model specified in the assignment may differ from current API availability; record the actual model and any teacher-approved replacement.
- Browser performance and WebGL support vary across devices.
- Session-based journal data may not persist unless a storage feature is implemented.
Possible future improvements
- Additional sports and position-specific modules.
- More interactive tactical scenarios.
- Expanded language and accessibility options.
- A coach-reviewed educational content library.
- More detailed prompt evaluation and comparison tools.
- User-controlled export and backup of learning records.
- Further 3D environments optimised for mobile devices.
18. Assessment mapping
Assessment criterion	Marks	Planned evidence
Problem Understanding & Solution Design	10	Research, problem statement, user persona and solution mapping
Prompt Engineering, Feature Design & Creativity	15	Ten distinct prompt features, user-focused inputs and innovative interactions
Output Quality & Response Relevance	10	Actual Gemini outputs, structured formatting, reasoning, relevance and limitations
Model Testing, Tuning & Optimization	10	Cross-sport tests, prompt comparisons, supported parameter experiments and improvement logs
Web App Deployment, Usability & GitHub Repository	15	Functional Streamlit app, responsive UI, GitHub repository, README, deployment URL and evidence
Total	60	Evidence must be genuine and reproducible
The highest rubric band expects a well-defined real-world problem and user needs, ten creative and diverse prompts, coherent and relevant responses, strong parameter tuning and prompt refinement, and a functional, responsive, well-documented deployed application.
19. References and project details
Assignment brief
- YEAR 1 Generative A.I. Summative Assessment — individual 60-mark assessment, Scenario 2: CoachBot AI. Use the supplied course document as the primary source for assignment requirements and rubric wording.
Sports health and safety starting points
- World Health Organization — Physical activity.
- Centers for Disease Control and Prevention — Returning to Sports.
Technical documentation
- Google AI for Developers — Gemini API documentation.
- Google AI for Developers — Gemini API getting started.
- Streamlit — Deploy an app on Community Cloud.
- Streamlit — Secrets management.
Add academic papers, sports federation guidance and other sources actually used during research. Record the author or institution, title, publication date where available, URL and the design decision or claim supported.
Project details to complete before submission
- Student name: [Enter full name]
- Candidate registration number: [Enter registration number]
- School: [Enter school name]
- CRS: Artificial Intelligence
- Course: Generative A.I.
- GitHub repository: [Add repository URL]
- Live Streamlit application: [Add tested public URL]
- Approved Gemini model: [Record actual model ID and teacher approval if an alternative is used]
- Last tested: [Enter date after testing]
CoachBot AI — Train Smarter. Understand Deeper. Play Better.
