# Omer Moussaffi

**Senior Computer Vision & Algorithms Engineer**

West Cork, Ireland · EU citizen · Open to relocation<br>
[Email](mailto:mousomer@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mousomer/) · [GitHub](https://github.com/mousomer)

I’ve spent 18+ years developing algorithms for computer vision, machine learning and video compression. At Ravin AI, I owned the development and operation of a system that reconstructed vehicles in 3D from phone and CCTV imagery. I’m the sole inventor on 11 US patents granted to Shutterfly for photo selection and pattern recognition.

## Professional experience

**INGINIVIEW Limited** was my contracting company for Raizor and the final three years at Ravin AI.

### Raizor | Senior Director of Engineering | Feb 2026 – Nov 2026

Hands-on individual contributor responsible for ML evaluation, quality criteria and performance optimisation in a small engineering team.

#### Image quality and experimental design

- Built an evaluation toolkit for high-resolution background removal and alpha matting. Compared foreground segmentation methods on matched images, restoring the original image geometry and excluding padding introduced during resizing.
- Designed reproducible test sets across scene types, group sizes and image resolutions. Limited repeated examples from the same source to broaden coverage of difficult cases.
- Automated regression checks for whole images and selected regions, measuring boundary accuracy and transparency errors against reference mattes. Used synthetic defects to test whether a quality score ranked increasingly damaged versions of the same image in the expected order.
- Prototyped a composite image-quality score using ridge regression. Grouped related images by source during cross-validation and checked whether the score ranked levels of degradation correctly on held-out images.
- Built a blinded A/B review tool that recorded separate judgements for whole images and local defects. Reviewers could flag a damaged edge even when they preferred the image overall.

#### Model selection and research

- Set acceptance criteria for fine image detail that contributed little to whole-image scores. Rejected faster alternatives when local comparisons revealed visible losses.
- Recommended keeping the existing resizing method after an alternative improved average boundary accuracy but misclassified background as foreground in a difficult case.
- Tested a vision-language model for selecting candidate masks. Repeated runs gave consistent results, but changing only the mask identifiers changed some selections. Recommended against automating selection.

#### Performance and reliability

- Profiled a production image inference pipeline by stage and added request-level diagnostics. Compared GPU configurations using per-image latency and output quality.
- Optimised post-processing and removed redundant image conversions. Measured lower end-to-end processing times on a second set of images in the same resolution range. Checked output agreement in a separate test.
- Modelled processing time by image resolution and processing path to estimate capacity for different workloads. Kept projected savings separate from measured costs.
- Traced a risk of silent image degradation to incomplete model initialisation under memory pressure. Prevented partially initialised models from entering the cache and tested recovery on subsequent requests.
- Distinguished image decoding errors from stale orientation metadata on export and tested a proposed fix across image formats.

### Ravin AI | Senior Research Engineer | Nov 2019 – Oct 2025

Developed vehicle reconstruction and insurance claims models in Python on AWS. Based in Haifa, Israel, then remote from Ireland from 2022.

#### Production ownership

- Owned the research, mathematical design, implementation and production deployment of a system that reconstructed vehicles in 3D from mobile phone and CCTV imagery.
- Managed monitoring, incident response and ongoing maintenance for the vehicle reconstruction system.

#### Multi-view geometry and visibility

- Traced oversized projections of vehicle parts to hidden geometry that 2D maps could not distinguish. Replaced the maps with a 3D visibility model that precomputed which points on each component were visible from sampled camera angles. Projecting only those points made reconstruction viable.
- Implemented and refined camera calibration, homographies, camera pose estimation, feature correspondence, triangulation and bundle adjustment across multi-view reconstruction work.
- Built tools to prepare 3D point clouds for individual vehicle components and rescale vehicle models using physical dimensions before projection.
- Approximated visibility in vehicle point clouds by processing points in depth order and using incremental Delaunay triangulation to test whether projected points fell inside a convex hull.
- Subsequently prototyped mesh-based self-occlusion tests to determine whether a nearer vehicle surface obscured a projected point.

#### Repair estimation and insurance decisions

- Designed a system to recommend repair or salvage and route uncertain claims to manual review. Evaluated the trade-off between automated decision accuracy and the proportion of claims requiring human review.
- Developed customer-specific criteria for insurance triage that weighted incorrect repair and salvage recommendations by their different financial consequences. Evaluated models on both error cost and accuracy.
- Prototyped gradient-boosted classifiers for insurance triage, evaluated predictions against held-out labels and adapted the prediction service to accept additional model inputs.
- Developed statistical estimators for vehicle repair costs and repair duration using damage characteristics and workshop information. Handled categorical inputs and analysed prediction errors.
- Used vehicle photographs and free-text claims information to assess damage and estimate repair costs.
- Reworked appraisal rules to distinguish chargeable damage from non-chargeable issues and handle missing repair information. Extended verification from individual damage records to interacting pairs.

#### Correspondence, numerical optimisation and evaluation

- Matched detected vehicle parts to 3D geometry by component identity and location on reflective surfaces where conventional feature matching struggled.
- Used minimum-cost assignment to match detected and projected region centres, distinguish repeated components and evaluate candidate viewpoints.
- Estimated vehicle pose and scale through nonlinear optimisation. One formulation minimised the L2 distance between projected and detected bounding-box edges.
- Found that stochastic gradient descent (SGD) performed poorly when optimising across multiple images but worked well for outlier rejection. The rejected examples proved to be mislabelled, a pattern I had first observed at Shutterfly.
- Evaluated reconstruction quality using projection errors, bounding-box intersection over union (IoU) and the number of matched parts.
- Adapted the search for orientation and scale to mobile and fixed cameras. Added fallback scale estimates for sparse detections and reset parameters when camera distances were physically impossible.

#### Motion estimation and missing observations

- Adapted Savitzky–Golay smoothing for iterative vehicle reconstruction across gaps in video. Fitted local polynomials by weighted least squares to irregularly spaced observations and used residuals to reweight subsequent fits.
- Interpolated position, orientation and scale across missing frames, accounting for angular wraparound. Used both interpolation and extrapolation in vehicle image analysis.

#### Damage taxonomy and attribution

- Initiated the redesign of the vehicle damage taxonomy and resumed technical ownership at several stages of the project.
- Harmonised component labels across vision workflows by mapping part types to locations and using the vehicle side and viewing direction to distinguish instances of the same part.
- Contributed to damage attribution by assigning detected damage to individual vehicle components. A colleague owned damage detection.

#### Service integration and collaboration

- Separated image-based and 3D modelling during a service migration, added per-view timeouts and replaced individual upload threads with shared asynchronous image storage.
- Assessed vehicle damage in collaboration with external partners.

### PomVom | Algorithms Team Lead | 2018 – 2019

Herzliya, Israel

- Led a two-person algorithms team matching event photographs to guests from small sets of reference images.
- Developed face detection, recognition and image-quality methods for automated photo distribution using Python, scikit-learn and Google Cloud services.
- Replaced an in-house pairwise neural network with a pre-trained FaceNet model and improved recognition by correcting how input images were preprocessed.
- Used 128-dimensional face embeddings, naïve Bayes and affinity propagation clustering to associate photographs of the same guest.
- Used image-quality estimates and outlier analysis to investigate poor matches in an automated photo distribution system.

### Shutterfly Israel | Senior Research Engineer | 2013 – 2018

Haifa, Israel · Computer vision, machine learning and business intelligence for photo albums and automated product creation.

- Sole inventor on 11 granted US patents assigned to Shutterfly, LLC. Four cover photo selection and seven cover support vector machine methods for pattern recognition. See the [grant register](#grant-register).
- Shutterfly deployed several of my inventions commercially.
- Developed algorithms that processed millions of customer photographs across Shutterfly’s automated photo products.
- Developed patented support vector machine (SVM) methods for assessing how adding or removing training examples affected precision, recall and model complexity. Measured each example’s effect on false positives, false negatives and the number of support vectors.
- Developed photo similarity and multi-image search algorithms for automated photo products. My patented photo selection methods grouped similar shots, identified duplicates and let customers swap a representative image in a proposed layout for another from the same group.
- Designed a scoring method to rank photographs within a burst using focus, exposure, facial expressions and the presence of people important to the customer.
- Used support vector machines to improve face detection precision. Discovered that examples flagged as outliers were mislabelled.
- Developed focus estimation methods for severely degraded photographs.
- Identified and fixed image quality problems in Shutterfly’s automated photo product workflow. Presented the findings to US management and persuaded leadership to recruit specialists in colour and image quality.
- Translated research algorithms into production C++ implementations and maintained coding standards for the algorithms team. Worked in C++, Python and MATLAB across classical machine learning, neural networks and image processing.
- Implemented face-detection and object-classification workers on AWS.
- Built an AWS Lambda worker to detect pets in photographs. Developed a separate analyser that used the distribution of pet detections across each customer’s photos to infer whether they owned a pet.
- Investigated outliers in a follow-up analysis and found that internal test bots generated substantial processing load.
- Participated in architecture decisions, code reviews and production releases as the algorithms team grew from three to around ten engineers.
- Built business intelligence models using TF-IDF and Bayesian modelling with SQL, Scala and Apache Spark to investigate how to convert more users into paying customers.

### Rosetta-IP | Algorithm Developer | 2013

Netanya, Israel and Beijing, China

- Developed video compression algorithms for rural digital radio infrastructure in China, where transmission required very low bit rates.

### Bullseye Central | Algorithmic Trader | 2012 – 2013

Netanya, Israel

- Performed statistical analysis of market data in R and MATLAB and implemented high-frequency trading algorithms in C++.
- Implemented pairs trading algorithms and the Black–Scholes options pricing model in C++. Optimised trading software at the algorithm and compiler levels.

### Xyntific | Lead Developer | 2010 – 2012

- Led development of a scalable video compression engine based on wavelet transforms and functional analysis.
- Investigated wavelet filter optimisation and designed non-dyadic zerotree compression schemes for coding wavelet coefficients.
- Developed a mathematical framework for general non-dyadic zerotree structures, describing how to organise coefficients across scales. Documented the work in the [*Video Compression Technical Report*](https://github.com/mousomer/xyntific/blob/master/docs/research/reportOmer.pdf) (research draft, 20 November 2010). See the [status and errata](https://github.com/mousomer/xyntific/blob/master/docs/research/reportOmer.md).
- Continued the wavelet research begun at Numeri by implementing non-dyadic wavelet transforms with lifting schemes in C. The [Xyntific implementation](https://github.com/mousomer/xyntific) supports arbitrary image dimensions without padding to powers of two. The command-line parser uses code from James E. Fowler’s QccPack.

### Numeri | Lead Algorithms Researcher | 2007 – 2009

Haifa, Israel

- Prototyped video compression algorithms in MATLAB and implemented real-time wavelet and 3D multiwavelet transforms in C.
- Developed motion estimation and video segmentation methods for codec preprocessing using optical flow, block matching and Markov random fields.
- Investigated coding theory and optimised transform implementations under real-time computational constraints.
- Developed wavelet-based video compression algorithms that helped Numeri secure a research grant.

## Technical expertise

Experience across commercial work, independent projects and research, including technologies used in earlier roles.

| Domain | Methods and tools |
|---|---|
| Programming and scientific computing | Python, C, C++, MATLAB, R, SQL, Scala, Bash, Prolog, SPSS |
| Scientific and machine learning libraries | NumPy, SciPy, scikit-learn, OpenCV, PyTorch, TensorFlow |
| Applied mathematics | Linear algebra, projective and computational geometry, functional analysis, numerical optimisation, probability, statistical estimation |
| Numerical methods | Polynomial approximation, weighted least squares, interpolation and extrapolation, Savitzky–Golay filtering, missing-data methods |
| Geometric reconstruction | Camera calibration, homographies, pose estimation, feature correspondence, semantic component matching, triangulation, bundle adjustment, 3D reconstruction, visibility and occlusion modelling |
| Imaging | Face detection and recognition, image retrieval, focus estimation, image-quality assessment, foreground segmentation, background removal, alpha matting |
| Machine learning and statistics | Statistical classification, neural networks, support vector machines, decision trees, gradient boosting, Bayesian modelling, clustering, affinity propagation, outlier analysis, feature engineering, TF-IDF, taxonomy design |
| Signal processing and compression | Wavelets, 3D multiwavelets, lifting schemes, non-dyadic transforms, zerotree coding, motion estimation, optical flow, block matching, video segmentation |
| Evaluation and decisions | Experimental design, automated scoring, matched comparisons, failure analysis, regression testing, cost-sensitive evaluation, acceptance criteria, human-review workload |
| Performance and parallel processing | Inference profiling, GPU pipeline optimisation, multithreading, multiprocessing |
| Software and data engineering | Linux (Ubuntu), Make, Git, Docker, AWS (including Lambda), Google Cloud, Apache Spark, PySpark SQL, automated testing, continuous integration |
| AI-assisted engineering | Codex, Claude Code, repository governance, task routing, context selection, code retrieval, session analysis, executable checks, deterministic replay, cross-language tests |
| Interdisciplinary work | Game theory, social choice theory, mathematical finance, scientific modelling, technical education, technical writing in TeX and LaTeX |

## Independent engineering and research projects

### Harness engineering for coding agents

#### Research and evaluation

- Coding agents consulted project guidance more often in one controlled trial, but a review of their work found no improvement in output quality. I tested different ways of delivering instructions and measured guidance use and task quality separately.
- Tested whether a code search tool should withhold low-confidence BM25 matches. Removing the cutoff raised top-five hits from 35 to 42 among the 54 answerable queries in a 60-prompt development set. The trial measured retrieval on a small corpus and did not assess coding accuracy.
- **Harness Observatory** — Built a local analysis pipeline connecting Codex and Claude Code session records to Git revisions, project instructions and CI results. Used DuckDB and Parquet to study when agents accessed guidance and when people intervened.

#### Engineering tools

- **[Canonical Harness](https://github.com/mousomer/canonical-harness)** — Built reusable workflows that select repository instructions, route tasks and verify changes against the latest task requirements in continuous integration. Designed reports that distinguish a failed check from one that never ran or covered only part of the task.
- **Delegated task contracts** — Built a tool that records which files an agent may change and which checks it must run. A change of scope requires fresh acknowledgement and new test results before review.
- **Code search** — Built a local source index to help coding agents locate relevant code. Compared exact lookup with BM25 ranking on fixed Git snapshots and measured where labelled results appeared in the displayed list.

### [Tet4D](https://github.com/mousomer/tet4d) | C++, Python, Godot and software testing

- Designed the architecture and led AI-assisted development of a playable 2D, 3D and 4D game with a native C++ core, a Python reference implementation and a Godot interface.
- Used deterministic replay and cross-language tests to detect differences between C++ and Python implementations of the same game rules.
- Used Codex and Claude for implementation and refactoring, reviewed generated changes and checked them with automated regression tests.
- Used Tet4D to investigate how gluing edges changes movement and rotation on discrete models of the sphere and real projective plane. The [surface visualisations](https://github.com/mousomer/tet4d/tree/learning/learning/surface-sequences) show how a square becomes a closed surface.
- The [learning modules](https://github.com/mousomer/tet4d/blob/learning/learning/INDEX.md) cover [edge gluing and surface identification](https://github.com/mousomer/tet4d/blob/learning/learning/tutorials/gluing-and-topologies/chapter_01_gluing_and_topologies.md), [curvature and Mercator maps](https://github.com/mousomer/tet4d/blob/learning/learning/tutorials/curvature-seams-and-mercator/chapter_02_curvature_seams_and_mercator.md) and [how crossing a seam can reverse orientation](https://github.com/mousomer/tet4d/blob/learning/learning/tutorials/seam-comparisons/chapter_03_seam_comparisons.md).

### Bird collisions and infrastructure-related injuries | Independent analysis

- Analysed 15 years of bird rehabilitation records to study changes in the proportion of admissions attributed to infrastructure, including cases involving injury or death.
- Used quasi-binomial logistic regression to account for variation in annual proportions and changes in recording practices. Tested sensitivity to alternative cause definitions and adjusted for multiple comparisons across groups of outcomes.

### Wavelet coding research | Independent extension of earlier work

- Evaluated non-dyadic zerotree coding using paired comparisons of alternative wavelet coding configurations.

### Investment research assistant | Prototype

- Built a local research prototype with three typed, read-only actions, an information cutoff date and explicit handling of missing values.
- Wrote tests for the distinction between unknown and zero values and for excluding information outside the permitted time window.

### PyTorch learning application | Technical education

- Developed an interactive introduction to neural networks in PyTorch using worked examples, progressive exercises and immediate feedback.

## Scientific consulting, academic collaboration and presentations

### Statistical modelling and scientific consulting | From 2006

- Developed statistical models, decision trees and game-theoretic models for doctoral researchers studying ecology and peer behaviour.
- Provided scientific modelling services to Dr Guy Sion through INGINIVIEW Limited.

### University and college teaching

- Tutored students in statistics using SPSS and in digital signal processing using MATLAB to teach Fourier, Laplace and Z-transforms.
- Tutored students in modern mathematics and physics, including mechanics, electromagnetism and fluid mechanics.
- Worked as a teaching assistant at Tel-Hai Academic College, Braude Academic College and the Hebrew University of Jerusalem.

### Science education and outreach | 2001–2005 and 2009–2012

- Designed and delivered science workshops, demonstrations and teaching aids for audiences with varied technical backgrounds.
- Worked as a science guide and developed educational workshops. Outreach settings included the Hebrew University Youth Center, Tel-Hai Academic College and Bloomfield Science Museum.

### Selected research presentations and manuscripts

- Moussaffi, O. and Sion, G. (2011). “The curious incidence of the gecko at winter-time: A rational explanation for a seemingly irrational behavior of the sub-adults of Ptyodactylus guttatus.” Oral presentation by O. Moussaffi, 48th Meeting of the Zoological Society of Israel, Tel Aviv, 25 December 2011. Hebrew abstract, p. 45.
- *Running Second* — manuscript in preparation for publication. Developed [decision models and reinforcement-learning simulations](https://github.com/mousomer/gifted-masking/tree/master/src/gifted_masking) to explore how gifted pupils might mask their abilities in response to feedback from peers. See the [gifted-masking repository](https://github.com/mousomer/gifted-masking/tree/master).

## Education and professional development

- BSc in Mathematics, Physics and Philosophy, Hebrew University of Jerusalem, 2000.
- MSc studies in Mathematics, Hebrew University of Jerusalem. Completed the coursework. The thesis, *Zero Trees for non-dyadic M-band wavelets*, remained unfinished and the degree was not awarded.
- Computer Science certificate studies, Open University of Israel (incomplete).
- Passed the FINRA Series 7 examination in 2012.
- MITx 6.86x, Machine Learning with Python: From Linear Models to Deep Learning, edX, 2025.

## Intellectual property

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
