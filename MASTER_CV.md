# Omer Moussaffi

**Senior Computer Vision & Algorithms Engineer**

West Cork, Ireland · EU citizen · Open to relocation<br>
[Email](mailto:mousomer@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mousomer/) · [GitHub](https://github.com/mousomer)

I’ve spent 18+ years developing algorithms for computer vision, machine learning and video compression. At Ravin AI, I owned the development and operation of a 3D reconstruction system that processed hundreds of vehicles a day from phone and CCTV imagery. I’m the sole inventor on 11 US patents granted to Shutterfly for photo selection and pattern recognition.

## Harness engineering for coding agents · Independent work

I build tools that help Codex and Claude Code find relevant code, follow project instructions and verify changes against the latest task requirements.

- **Canonical Harness** — Built reusable workflows that select project instructions and run checks in continuous integration. Designed reports that distinguish a failed check from one that never ran or covered only part of the task.
- **Delegated tasks** — Built a tool that records which files an agent may change and which checks it must run. When the scope changes, the tool requires a fresh acknowledgement and new test results before review.
- **Code search** — Built a local index of source files and compared exact lookup with BM25 ranking on fixed Git snapshots. Measured where relevant results appeared in the list shown to the agent.
- **Harness Observatory** — Built a local analysis pipeline that connects Codex and Claude Code session records to Git revisions, project instructions and CI results. Used DuckDB and Parquet to study when agents consulted relevant guidance and when people intervened. Compared ways of delivering instructions in separate controlled trials.

## Technical skills

| Area | Skills |
|---|---|
| Programming | Python, C, C++, MATLAB, R, Scala, SQL |
| Scientific and ML software | NumPy, OpenCV, PyTorch, TensorFlow |
| Computer vision | Camera calibration, homographies, pose estimation, feature correspondence, triangulation, bundle adjustment, 3D reconstruction |
| Video and signal processing | Wavelets, 3D multiwavelets, lifting schemes, zerotree coding, motion estimation, block matching, video segmentation |
| Mathematics | Linear algebra, projective geometry, numerical optimisation, statistical estimation, filtering, interpolation, functional analysis |
| Statistical learning | Bayesian modelling, support vector machines, decision trees, clustering, affinity propagation, outlier analysis, TF-IDF |
| Applied imaging | Face detection and recognition, image retrieval, focus estimation, segmentation, alpha matting, image-quality assessment |
| Evaluation | Automated scoring, matched comparisons, failure analysis, regression testing, inference profiling, GPU pipeline optimisation |
| Software and infrastructure | Linux, Ubuntu, Make, Git, Docker, AWS, automated testing, continuous integration |
| Data processing | SQL, Scala, Apache Spark, PySpark SQL, R |
| AI-assisted development | Codex, Claude, task routing, executable checks, deterministic replay, cross-language tests |
| Additional experience | Multithreading, multiprocessing, Prolog, SPSS, game theory, social choice theory, mathematical finance |

## Professional experience

**INGINIVIEW Limited** was my contracting company for Raizor and the final three years at Ravin AI.

### Raizor | Senior Director of Engineering | Feb 2026 – Nov 2026

Hands-on individual contributor responsible for ML evaluation, quality criteria and performance optimisation in a small engineering team.

- Built automated tools to compare image quality across model versions and flag regressions.
- Set acceptance criteria for model changes and ruled out faster alternatives that degraded image quality.
- Improved end-to-end processing speed while preserving image quality in comparative tests.
- Designed repeatable tests to compare image outputs under consistent conditions.
- Investigated image defects that aggregate scores missed and used the findings to refine evaluation criteria.
- Evaluated alternative approaches to foreground segmentation across challenging scenes.
- Profiled a production vision pipeline to identify bottlenecks and prioritise performance improvements.

### Ravin AI | Senior Research Engineer | Nov 2019 – Oct 2025

Vehicle reconstruction and insurance claims modelling in Python on AWS. Worked directly with external partners on vehicle damage assessment. Worked remotely from Ireland from 2022.

**Production reconstruction and geometry**

- Owned the research, design, implementation and deployment of a 3D vehicle reconstruction system that processed hundreds of vehicles daily from phone and CCTV imagery. Managed monitoring, incident response and ongoing maintenance.
- Traced oversized projections of vehicle parts to hidden geometry. Replaced 2D maps with a view-dependent visibility model that precomputed which 3D points on each part were visible from each camera angle, then projected the visible points into the image.
- Prototyped mesh-based self-occlusion tests to identify points hidden behind other vehicle surfaces.
- Used component identity and location to match detected parts to a 3D vehicle model where standard OpenCV matching struggled with reflective surfaces. Minimum-cost assignment distinguished repeated parts, and nonlinear optimisation estimated pose and scale.
- Implemented and refined camera calibration, homographies, feature correspondence, triangulation and bundle adjustment. Used interpolation and extrapolation in vehicle image analysis.
- Adapted Savitzky–Golay smoothing to estimate vehicle motion across gaps in video. Fitted local polynomials to irregularly spaced observations and refined the estimates using residual-based weights.
- Evaluated geometric fit using projection error, bounding-box overlap and the number of matched parts. Added fallback handling for sparse detections and invalid camera distances.

**Damage attribution and insurance modelling**

- Initiated the redesign of the vehicle damage taxonomy and resumed technical ownership several times as staffing changed. Ravin assigned an additional engineer to the work for roughly two years.
- Contributed to damage attribution by assigning detected damage to individual vehicle components.
- Developed statistical estimators for repair costs and duration. Reworked repair appraisal rules and extended verification from individual damage records to pairs of interacting records.
- Designed a system to route claims to repair, salvage or manual review. Evaluated decision accuracy, the cost of each type of error and the proportion of cases requiring human review.
- Prototyped gradient-boosted models for insurance triage, accounting for the different costs of incorrect repair and salvage decisions.

### PomVom | Algorithms Team Lead | 2018 – 2019

- Led a two-person algorithms team matching event photographs to guests from small sets of reference images.
- Replaced an in-house pairwise neural network with pretrained FaceNet and improved recognition by correcting how input images were handled.
- Used 128-dimensional face embeddings, naive Bayes and affinity propagation clustering to associate photographs of the same guest.
- Used image-quality estimates and outlier analysis to investigate poor matches in an automated photo distribution system.

### Shutterfly Israel | Senior Research Engineer | 2013 – 2018

Computer vision, machine learning and business intelligence for photo albums and automated product creation.

- Translated research algorithms into C++ implementations and maintained coding standards for the algorithms team.
- Reduced face-detection errors using machine learning and developed focus estimation methods for severely degraded photographs.
- Implemented face-detection and object-classification workers on AWS.
- Developed photo similarity and multi-image search algorithms for automated photo products.
- Developed support vector machine prediction methods that evaluated how adding or removing training examples affected precision, recall and model complexity.
- Developed methods to group similar photos and select representative images for photo product layouts.
- Built business intelligence models using TF-IDF and Bayesian methods with SQL, Scala and Apache Spark.
- Worked in C++, Python and MATLAB across classical machine learning, neural networks and image processing.
- Developed algorithms used across Shutterfly’s automated photo products to process millions of customer images.
- Shutterfly deployed several of my inventions commercially. As of December 2026, its automated photo product service still used some of them.
- Presented image-quality problems to US management and persuaded leadership to hire specialists in colour and image quality.
- Participated in architecture decisions, code reviews and production releases as the algorithms team grew from three to around ten engineers.
- Used TF-IDF and Bayesian modelling with SQL, Scala and Apache Spark to investigate how to convert more users into paying customers.

### Rosetta-IP | Algorithm Developer | 2013

- Developed algorithms for a video compression engine designed to operate at very low bit rates.

### Bullseye Central | Algorithmic Trader | 2012 – 2013

- Analysed market data in R and MATLAB and implemented high-frequency trading algorithms in C++.

### Xyntific | Lead Developer | 2010 – 2012

- Led development of a scalable video compression engine based on wavelet transforms and functional analysis.
- Developed non-dyadic zerotree structures for coding wavelet coefficients.
- Continued the wavelet research begun at Numeri by implementing lifting schemes in C for images of arbitrary dimensions, avoiding padding to powers of two.

### Numeri | Lead Algorithms Researcher | 2007 – 2009

- Prototyped video compression algorithms in MATLAB and implemented real-time wavelet and 3D multiwavelet transforms in C.
- Developed motion estimation and video segmentation methods for codec preprocessing using block matching and Markov random fields.
- Investigated coding theory and optimised transform implementations under real-time computational constraints.
- Developed wavelet-based video compression algorithms that helped Numeri secure a research grant.

## Concurrent research, consulting and teaching

### Independent statistical modelling and research consulting | From 2006

- Developed statistical models, decision trees and game-theoretic models for doctoral researchers studying ecology and peer behaviour.
- Used reinforcement-learning simulations to explore how gifted pupils might adapt their behaviour in response to social feedback.
- Provided scientific modelling services to Dr Guy Sion through INGINIVIEW Limited.

### Science education and outreach | 2001–2005 and 2009–2012

- Designed and delivered science workshops, demonstrations and teaching aids for audiences with varied technical backgrounds.
- Worked as a teaching assistant, science guide and educational workshop developer. Institutions included Tel-Hai Academic College, Braude Academic College, the Hebrew University Youth Center and Bloomfield Science Museum.

### Selected research presentations and manuscripts

- Moussaffi, O. and Sion, G. (2011). “The curious incidence of the gecko at winter-time: A rational explanation for a seemingly irrational behavior of the sub-adults of Ptyodactylus guttatus.” Oral presentation by O. Moussaffi, 48th Meeting of the Zoological Society of Israel, Tel Aviv, 25 December 2011. Hebrew abstract, p. 45.
- *Running Second* — manuscript in preparation for publication. Used reinforcement learning to model how gifted pupils adapt to social feedback.

## Independent engineering projects

### Tet4D | C++, Python, Godot and software testing

- Built a playable 2D, 3D and 4D game with a native C++ core, a Python reference implementation and a Godot interface.
- Used deterministic replay and cross-language tests to detect differences between C++ and Python implementations of the same game rules.
- Used Codex and Claude to assist implementation and refactoring, checking generated changes against automated regression tests.
- Investigated how boundary identifications affect movement and rotation on discrete surfaces, including the sphere and real projective plane.

### Wavelet coding research | Independent extension of earlier work

- Evaluated non-dyadic zerotree coding using paired comparisons of alternative wavelet coding configurations.

### Investment research assistant | Prototype

- Built a local research prototype with three typed, read-only actions, an information cutoff date and explicit handling of missing values.
- Wrote tests for the distinction between unknown and zero values and for excluding information outside the permitted time window.

### PyTorch learning application | Technical education

- Developed an interactive introduction to neural networks in PyTorch using worked examples, progressive exercises and immediate feedback.

## Education and professional development

- BSc in Mathematics, Physics and Philosophy, Hebrew University of Jerusalem, 2000.
- Graduate coursework in Mathematics, Hebrew University of Jerusalem.
- Coursework in Computer Science, Open University of Israel.
- MITx 6.86x, Machine Learning with Python: From Linear Models to Deep Learning, edX, 2025.

## Intellectual property

Sole inventor on 11 granted US patents assigned to Shutterfly, LLC. Four cover photo selection and seven cover support vector machine methods for pattern recognition.

Developed patented approaches to photo selection that group similar images, identify duplicates and let users substitute a different shot in a proposed layout.

Developed patented SVM training methods that evaluate individual examples by their effect on false positives, false negatives and the number of support vectors.

### Grant register

Inventor of record · [Omer Moshe Moussaffi](https://patents.justia.com/inventor/omer-moshe-moussaffi). Dates are grant dates.

| US grant | Granted | Title |
|---|---|---|
| 10,558,847 B2 | 11 Feb 2020 | High recall additive pattern recognition for image and other applications |
| 10,621,475 B2 | 14 Apr 2020 | Support vector machine prediction method |
| 10,664,724 B2 | 26 May 2020 | Support vector machine prediction method |
| 10,762,126 B2 | 1 Sep 2020 | System and method for reducing similar photos for display and product design |
| 10,803,298 B2 | 13 Oct 2020 | High precision additive pattern recognition for image and other applications |
| 10,891,522 B2 | 12 Jan 2021 | System for support vector machine prediction |
| 10,956,713 B2 | 23 Mar 2021 | High recall additive pattern recognition for image and other applications |
| 11,308,360 B2 | 19 Apr 2022 | Support vector machine prediction system |
| 11,443,469 B2 | 13 Sep 2022 | System and method for reducing similar photos for display and product design |
| 11,763,369 B2 | 19 Sep 2023 | System and method for reducing similar photos for display and product design |
| 12,131,363 B2 | 29 Oct 2024 | System and method for reducing similar photos from display and product design |
