# Solution Report
# AI-Powered Student Dropout Risk Detection

**Domain:** Education  
**AI Approach:** Classification + Sentiment Analysis + Sequence Prediction  
**Reference files used:** `ai_usecase_reference_catalog.csv`, `business_kpi_sample.csv`  
**Dataset source:** [Google Drive – Part 4 Reference Files](https://drive.google.com/drive/folders/1akV6po4Nrgkc3yQrJkzA6cJlV-wBvUYs?usp=sharing)

---

## Task 1: Business Domain

**Selected Domain: Education**  
**Specific Context: Higher Education (Universities and Online Learning Platforms)**

Universities face a persistent, costly, and largely preventable problem — students who are at risk of dropping out are almost never identified early enough for meaningful intervention.
By the time a student formally withdraws, they have typically been disengaging for weeks or months. This is a problem where AI can deliver measurable, ethical, and high-impact value, directly aligned with the Education entry in the reference catalog:

> *"Student dropout risk — Attendance, assignment, assessment data — Classification —  
> Feed-forward neural network — Recall, intervention success rate"*
> — `ai_usecase_reference_catalog.csv`, row 7

---

## Task 2: Business Problem Definition

### What problem is being solved?

Universities struggle to identify at-risk students before it is too late to intervene. 

Dropout has serious consequences on all sides: 
1. Students lose qualifications and career prospects
2. Institutions lose tuition revenue, suffer lower completion-rate rankings, and waste teaching resources already invested.

The core challenge is that dropout risk is multifactorial and time-sensitive. 
A student showing declining LMS engagement, a pattern of missed assignments, and distress signals in free-text feedback in week 4 of a semester is at serious risk but no single indicator alone triggers a human alert under current processes. Advisors only learn about a problem reactively, which is typically too late.

### Who are the users and stakeholders?

| Stakeholder | Role in the System |
|---|---|
| **Students** | Primary subjects — receive timely, targeted support |
| **Academic Advisors** | Receive prioritised at-risk alerts; initiate outreach |
| **Student Counsellors** | Handle urgent welfare and mental health cases |
| **Financial Aid Officers** | Review cases where financial hardship drives dropout risk |
| **University Leadership** | Monitor cohort-level completion KPIs and ROI |
| **IT and Data Teams** | Maintain pipeline, model retraining, and integrations |
| **Regulators / Accreditors** | Require institutions to demonstrate student support duty of care |

### What is the current manual or traditional process?

1. Academic advisors carry caseloads of 200–500 students each, with no automated prioritisation — they cannot monitor all students closely.
2. At-risk identification relies on grade thresholds (e.g. failing a mid-term exam) or a student self-referring to support services — both are late signals that appear only after disengagement is already advanced.
3. Some universities run end-of-semester reviews where staff manually examine attendance spreadsheets to find struggling students — by which point the semester is nearly over.
4. Course feedback surveys are collected but rarely analysed systematically. They are read by individual module leaders with no cross-institutional aggregation or pattern detection.
5. Financial hardship — one of the strongest dropout predictors — is only known to the institution if the student voluntarily contacts the financial aid office.

### What are the limitations of the current process?

| Limitation | Impact |
|---|---|
| **Reactive, not proactive** | Intervention happens only after disengagement is severe — often too late to reverse |
| **Advisor overload** | No advisor can monitor hundreds of students closely; at-risk students fall through the gaps |
| **Single-signal triggers** | Grade-based alerts miss students who are emotionally or financially at risk but still submitting work |
| **No text analysis** | Free-text feedback and helpdesk tickets are never mined for distress signals |
| **No temporal pattern detection** | Gradual disengagement trends (e.g. logins declining week-on-week) are invisible to humans at scale |
| **Inconsistency** | Quality of early intervention depends entirely on an individual advisor's judgement and available time |

---

## Task 3: AI Task Type

### Primary AI Task: Classification

**Binary classification:** Predict whether a student will drop out — `dropout = 1` or `dropout = 0`  
**Multi-class risk banding:** Assign each student a risk tier — Low / Medium / High

### Supporting AI Tasks

| Task | Purpose |
|---|---|
| **Sentiment Analysis** | Analyse free-text course feedback and helpdesk tickets for emotional distress signals |
| **Sequence Prediction** | Detect declining engagement trends in weekly LMS activity time-series |
| **Anomaly Detection** | Flag sudden, abnormal behavioural changes (e.g. complete login cessation) |

### Why is classification the right task type?

The end output required by this system is discrete and actionable: "this student needs intervention, or does not." 
Classification directly produces this output — a calibrated probability score between 0 and 1 — which can then be thresholded into actionable risk bands, each triggering a specific response from a different stakeholder.

Regression would produce a continuous value but does not map cleanly to an intervention decision. Recommendation is not appropriate because we are flagging students to advisors, not recommending content to students. Anomaly detection alone is insufficient because it cannot predict future dropout from present patterns, it can only flag existing outliers.

---

## Task 4: Data Requirement Plan

### Type of Data Needed

The solution requires a combination of:
1. structured behavioural data  
2. unstructured text data**
drawn from multiple existing university systems.

### Structured Data

| Feature | Source System | Description |
|---|---|---|
| Weekly LMS login frequency | LMS (Moodle / Canvas) | Number of logins per week per student |
| Time-on-task per week (mins) | LMS | Total minutes spent on course materials |
| Assignment submission rate (%) | Assessment system | Percentage of assignments submitted |
| Average submission delay (days) | Assessment system | Mean days late per submission |
| Grade trajectory | Assessment system | Rolling average grade over time |
| Attendance rate (%) | Timetable / access system | Percentage of sessions attended |
| Support ticket count | Helpdesk system | Number of support requests raised |
| Financial aid and fee status | Finance system | Scholarship, fee payment status |
| Prior academic performance | Admissions system | Entry qualifications, prior GPA |
| Programme year | Student records | Year 1, 2, 3 (Year 1 carries highest risk) |
| Enrolment type | Student records | Full-time / part-time / international / domestic |

### Unstructured Data

| Feature | Source | Description |
|---|---|---|
| Course feedback text | Survey platform (e.g. Qualtrics) | Free-text module feedback — analysed for sentiment |
| Helpdesk ticket text | Helpdesk platform (e.g. Zendesk) | Emotional tone, urgency, financial keywords |

### Target Variable

- **Binary label:** `dropout` — `1` (student withdrew within the academic year), `0` (completed or still enrolled)
- **Risk tier label:** `risk_band` — Low / Medium / High (derived from the model's probability output)
- Historical labelled data covering 3–5 academic years is required for supervised training.

### Data Collection Method

- LMS data: automated API extraction on a weekly scheduled basis
- Assessment and attendance: nightly sync from the Student Information System (SIS)
- Helpdesk tickets: API integration with the helpdesk platform
- Course feedback text: end-of-module survey export
- Outcome labels: historical withdrawal records from the student records office

### Data Quality Risks

| Risk | Description | Mitigation Strategy |
|---|---|---|
| **Missing data** | Not all students use the LMS equally; some courses are largely offline | Impute with cohort medians; flag and weight sparse records |
| **Label noise** | Some students withdraw for positive reasons (e.g. transferred to a better institution) | Refine labels — only flag academically-driven or unplanned withdrawals |
| **Class imbalance** | Dropout rates are typically 10–20%; retained students dominate the training set | Apply class weighting or SMOTE oversampling during training |
| **Historical bias** | Past data reflects which students received support — those who got help may have graduated despite being at risk | Use careful causal framing; avoid feedback loop bias in label construction |
| **Privacy sensitivity** | Financial and mental health signals are highly personal | Apply data minimisation; pseudonymise all personally identifiable data |
| **Temporal leakage** | Using data that would not have been available at the time of prediction | Enforce strict temporal train/test splits; simulate real deployment conditions |
| **Distribution shift** | Model trained on pre-2020 data may not generalise to post-pandemic behaviour patterns | Monitor model performance monthly; trigger retraining when drift is detected |

---

## Task 5: Model Recommendation

### Recommended Architecture: Ensemble of Three Specialist Models

Given that the data is multi-modal — structured behavioural records, unstructured text, and time-series engagement sequences — no single model architecture handles all three inputs optimally. An ensemble of three specialist models is recommended, combined by a final ensemble layer.

---

### Model 1 — Feed-Forward Neural Network (structured features)

**Input:** Normalised structured features (LMS activity, grades, demographics, attendance)  
**Architecture:**
```
Input (n features)
  → Dense(128, ReLU) → Dropout(0.3)
  → Dense(64, ReLU)  → Dropout(0.3)
  → Dense(1, Sigmoid)
```
**Output:** P(dropout) score from structured data alone

**Why:** Structured tabular data does not have spatial or sequential structure, making a feed-forward neural network the most appropriate choice. It learns complex non-linear interactions between features — for example, the combination of declining grades and low attendance is far more predictive of dropout than either feature alone. This is directly supported by the reference catalog entry for the Education domain.

---

### Model 2 — Transformer (DistilBERT) for text data

**Input:** Tokenised course feedback text and helpdesk ticket text  
**Architecture:** Pre-trained DistilBERT fine-tuned for binary sentiment classification  
**Output:** Sentiment score indicating emotional distress or disengagement in text

**Why:** Transformer models with self-attention are the state of the art for NLP tasks. DistilBERT is 40% smaller than BERT with 97% of its performance, making it suitable for production deployment without requiring enterprise-scale infrastructure. Fine-tuning on a relatively small set of labelled education-domain examples (a few thousand) is sufficient due to transfer learning from the pre-trained model's broad language understanding.
A simpler LSTM could handle sentiment, but a Transformer captures longer-range contextual dependencies in text more effectively.

---

### Model 3 — LSTM (engagement time-series)

**Input:** Weekly sequences of LMS activity metrics over a rolling 10-week window  
**Architecture:**
```
Input (10 weeks × n features)
  → LSTM(64 units)
  → Dense(32, ReLU)
  → Dense(1, Sigmoid)
```
**Output:** Disengagement trend score from temporal behavioural patterns

**Why:** LSTM (Long Short-Term Memory) is specifically designed for sequential data where the order and trend of observations matter. A student whose login count declines from 15 → 10 → 4 → 1 over four weeks exhibits a fundamentally different pattern from one who consistently logs in 8 times per week — LSTM captures this directional deterioration in a way that a static feature vector cannot.

---

### Ensemble Layer

The probability outputs of all three models are combined using a weighted average (or a lightweight meta-learner such as logistic regression trained on the three scores).
The ensemble is more robust than any individual model and degrades gracefully when one data stream is unavailable for a particular student.

### Why Not Other Architectures?

| Architecture | Reason Not Primary |
|---|---|
| CNN | Optimal for spatial data (images, grid structures). Not naturally suited to tabular records or text sequences. |
| Vanilla RNN | LSTM is a superior RNN variant — it handles long-range dependencies and vanishing gradients better. |
| Gradient Boosting | A strong baseline for tabular data but cannot natively handle text or sequential inputs in a unified pipeline. |

---

## Task 6: Evaluation Plan

### Technical Metrics

The reference catalog identifies **Recall** and **intervention success rate** as the primary metrics for this use case. The full technical evaluation plan is:

| Metric | Target | Rationale |
|---|---|---|
| **Recall (Sensitivity)** | ≥ 0.80 | Catching at-risk students is the primary goal. A missed dropout (false negative) is far more costly than a false alarm. |
| **Precision** | ≥ 0.70 | Avoid overwhelming advisors with false alarms — too many will erode trust in the system and cause alert fatigue. |
| **AUC-ROC** | ≥ 0.85 | Measures overall model discrimination across all decision thresholds. |
| **F1-Score** | ≥ 0.75 | Balanced measure of precision and recall; primary metric for model comparison. |
| **Calibration (Brier Score)** | ≤ 0.15 | Probability scores must be reliable and well-calibrated, not just ordinal rankings. |

### Business Metrics

Derived directly from the `business_kpi_sample.csv` reference data:

| KPI | Baseline (from reference data) | Target after AI Deployment |
|---|---|---|
| Manual processing hours / month | **453.8 hours** (avg) | Reduce by 40% → ~272 hours |
| Average resolution time | **30.3 hours** (avg) | Reduce by 35% → ~20 hours |
| Error rate | **6.96%** (avg) | Reduce to < 3.0% |
| Student satisfaction score | **7.04 / 10** (avg) | Increase to ≥ 8.0 / 10 |
| Monthly cases handled | **2,778** (avg) | Handle same volume with fewer staff hours |
| Dropout rate (cohort) | Institutional baseline | Reduce by 15–25% within 2 academic years |
| Intervention success rate | Currently unmeasured | Target ≥ 60% of flagged students retained |

### Possible Failure Cases

| Failure Case | Description | Consequence |
|---|---|---|
| **False negatives at scale** | At-risk students systematically not flagged for a subgroup (e.g. part-time students) | Inequitable support; subgroup dropout rates remain unchanged |
| **False positive overload** | Too many low-risk students flagged as high risk | Advisor time wasted; students feel surveilled and stigmatised |
| **Distribution shift** | Model trained on pre-pandemic data performs poorly on current student behaviour | Silent accuracy degradation without monitoring |
| **Data pipeline failure** | LMS API downtime; model runs on stale or missing features | Risk scores become unreliable without the system noticing |
| **Adversarial behaviour** | Students inflate LMS logins without genuine engagement | Model picks up surface signals, not real learning |

### Human Review and Validation Process

1. **High-risk flags are never automatically acted upon.** All high-risk predictions must be reviewed and confirmed by an academic advisor before any contact is made with the student.
2. **Monthly model performance review** by the data team — track precision, recall, and AUC on the most recent cohort of outcomes.
3. **Quarterly calibration audit** — compare predicted risk scores against actual withdrawal rates to detect drift early.
4. **Annual independent bias audit** — examine model performance across demographic subgroups (age, nationality, programme type) to ensure equitable flagging rates.
5. **Advisor feedback loop** — advisors record intervention outcomes; these outcomes feed back into the retraining dataset.

---

## Task 7: Responsible AI Considerations

### Bias in Data

Historical training data reflects the students who received support in the past, not necessarily those who needed it. Students from underrepresented groups (international students, mature students, students with disabilities) may have been systematically under-supported in the past, meaning the model could learn to under-flag them.

Mitigation: 
- Perform subgroup analysis during model evaluation. 
- Apply fairness constraints during training if recall differs significantly across demographic groups.
- Involve student support staff in labelling and bias review.

### Incorrect Predictions

A false negative (missing a genuinely at-risk student) results in a student dropping out without support — the worst possible outcome. A false positive (flagging a student who is not at risk) risks wasting advisor time and causing the student to feel unnecessarily surveilled or stigmatised.

Mitigation: 
- Set the decision threshold to favour recall over precision (accept more false positives to avoid missing real cases). 
- All high-risk flags require human advisor review before action. 
- Provide confidence intervals alongside predictions so advisors know when the model is uncertain.

### Privacy Concerns

The model processes highly sensitive data: financial hardship records, mental health signals in free text, academic performance history, and attendance patterns. A data breach or misuse of this data could cause serious harm to students.

Mitigation: 
- Pseudonymise all personally identifiable data before it enters the model pipeline. 
- Restrict access to risk scores to authorised staff only. 
- Comply with GDPR (or equivalent local data protection law). 
- Conduct a Data Protection Impact Assessment (DPIA) before deployment. 
- Retain data only for as long as necessary.

### Over-Reliance on AI

Advisors may begin to act only on model alerts, ignoring students who fall below the risk threshold but who they would previously have supported through human judgement.
The model becomes a ceiling rather than a floor for support.

Mitigation: 
- Frame the model as a triage and prioritisation tool, not a replacement for human judgement. 
- Train advisors on the model's limitations and false negative rate.
- Maintain open-door drop-in support that is not gated by the model's predictions.

### Impact on Users (Students)

Students who are flagged as high risk may feel labelled, stigmatised, or surveilled if the system is not communicated transparently. There is also a risk that being labelled "at risk" becomes a self-fulfilling prophecy if advisors treat flagged students differently.

Mitigation: 
- Be transparent with students that the university uses data to offer proactive support. 
- Frame outreach positively ("we noticed you might benefit from a check-in") rather than as a warning. 
- Give students the right to opt out of data-driven profiling while still receiving standard support.

### Need for Human Oversight

AI predictions should never be the sole basis for a consequential decision about a student's academic journey. 
The model is a decision-support tool — not a decision-maker.

Mitigation: 
- Enforce the human review gate for all high-risk alerts. 
- Maintain a full audit trail of every model prediction, advisor action taken, and student outcome.
- Publish anonymised accuracy and fairness metrics annually as part of the institution's transparency reporting.

---

## Task 8: Final Solution Summary

> *This section serves as a standalone one-page overview of the complete solution.*

---

### Problem

Universities cannot identify at-risk students early enough to intervene before dropout. 
Current processes are reactive, advisor-dependent, and unable to synthesise signals across LMS behaviour, assessment records, attendance, financial data, and student feedback text.
The result is preventable dropout — costly for students and institutions alike.

### Proposed AI Solution

An ensemble AI system combining three specialist models:

1. **Feed-Forward Neural Network** — processes structured behavioural and academic features to produce a dropout probability score
2. **Transformer (DistilBERT)** — analyses free-text course feedback and helpdesk tickets for sentiment and emotional distress signals
3. **LSTM** — processes weekly LMS engagement sequences to detect disengagement trends over time

The three model outputs are combined by an ensemble layer into a single risk score (0–1), which is then classified into Low / Medium / High risk bands. 
Each band triggers a specific, proportionate intervention — from automated nudges for medium-risk students to urgent counsellor escalation for high-risk cases. 
All high-risk flags require human advisor review before any student contact is made.

### Required Data

- **Structured:** LMS activity logs, assessment records, attendance, financial aid status, demographics, prior qualifications (from university systems via API)
- **Unstructured:** Course feedback text, helpdesk ticket text (tokenised and embedded)
- **Labels:** 3–5 years of historical student outcome records (completed / withdrew)

### Model Recommendation

| Component | Model | Input |
|---|---|---|
| Structured risk scoring | Feed-Forward Neural Network | Tabular features |
| Text sentiment analysis | Transformer (DistilBERT) | Free-text feedback and tickets |
| Engagement trend detection | LSTM | Weekly LMS activity sequences |
| Final risk score | Ensemble (weighted average) | Outputs of all three models |

### Expected Business Impact

Based on the `business_kpi_sample.csv` reference data (monthly baseline averages):

| Metric | Baseline | Expected Post-Deployment |
|---|---|---|
| Manual processing hours | 453.8 hrs/month | ~272 hrs/month (−40%) |
| Average resolution time | 30.3 hours | ~20 hours (−35%) |
| Error rate | 6.96% | < 3.0% |
| Student satisfaction | 7.04 / 10 | ≥ 8.0 / 10 |
| Cohort dropout rate | Institutional baseline | −15 to −25% within 2 years |

### Risks and Mitigation Plan

| Risk | Mitigation |
|---|---|
| Demographic bias in predictions | Subgroup fairness evaluation; bias constraints during training |
| False negatives for vulnerable groups | Set threshold to favour recall; human review gate for all high-risk cases |
| Student privacy | GDPR-compliant pseudonymisation; DPIA before deployment; access controls |
| Over-reliance by advisors | Frame as triage tool; maintain model-agnostic support pathways |
| Student stigma | Transparent, positive framing of outreach; student opt-out rights |
| Model performance drift | Monthly accuracy monitoring; automated retraining pipeline |

---

*Prepared as part of Part 4: AI Solution Design for a Business Problem*  
*Reference catalog entry: Education — Student Dropout Risk (row 7, ai_usecase_reference_catalog.csv)*
