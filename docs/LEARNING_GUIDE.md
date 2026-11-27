# FraudShield learning guide

Everything you need to understand, explain and defend this project. Read it in order. Sections 1–4 are the
"must know" part for tomorrow, and sections 5–10 go deeper. A self-test is at the end.

**Contents**
1. The problem in plain words
2. The big picture: how FraudShield solves it
3. One transfer, step by step (the most important section)
4. The four portals
5. Machine learning concepts
6. Graph concepts
7. Backend concepts (Java / Spring Boot)
8. Security concepts
9. Frontend concepts (React)
10. Database design
11. Code map: which file does what
12. Glossary
13. Self-test questions
14. Study plan for tonight

---

## 1. The problem in plain words

| Term | Meaning |
|---|---|
| **Account takeover** | A criminal gets into a victim's bank account (stolen password, phished OTP, malware) and sends money out. |
| **Money mule** | A person whose account is used to receive stolen money and pass it on. Many are *unwitting*: they were promised a "commission" and did not know the money was stolen. |
| **Social engineering** | Tricking people (calls, messages, fake job offers) rather than hacking computers. |
| **Money laundering** | Moving dirty money through several accounts so its criminal origin is hidden. Classic stages: **placement** (money enters), **layering** (it hops between accounts), **integration** (it is cashed out or used). |
| **Fan-in** | Many different accounts send money into one account. This is the typical sign of a mule collecting from several victims. |
| **Rapid onward transfer** | Money is forwarded almost as soon as it arrives. A normal person does not receive ₹5 lakh from strangers and send it all on 10 minutes later. |
| **Multi-stage chain** | A → B → C → D within hours (layering). |

**Why it matters in India:** victims lose money, honest intermediaries get arrested, and police hit a dead end. The
national cyber-crime helpline is **1930** (cybercrime.gov.in).

**The three failures FraudShield fixes:**
1. Banks notice *after* the money moved → FraudShield scores every transfer *before* it executes.
2. Investigators see one hop → FraudShield traces the whole flow as a graph.
3. The intermediary is treated as the criminal → FraudShield warns them, records their self-report, and labels them
   a *likely unwitting mule* with reasons.

---

## 2. The big picture

```
Browser (React, port 5173)
   │  JSON over HTTP, with a login token
   ▼
Spring Boot backend (Java 17, port 8080)  ── JDBC ──►  MySQL database
   │  POST /score
   ▼
Python ML service (FastAPI, port 8000)  ──►  3 trained models (.joblib files)
```

Why separate services? Java/Spring is the industry standard for banking back ends: transactions, security,
reliability. Python is the standard for ML (scikit-learn). They talk over HTTP, so each can be changed independently.

**The four building blocks of the decision:**

| Block | What it is | What it catches |
|---|---|---|
| Transaction model | Random Forest trained on PaySim | Account-takeover style transfers (draining an account, unusual amounts) |
| Mule model | Random Forest on **graph features** of each account | Mule behaviour: fan-in, fast forwarding, chains |
| Anomaly model | Isolation Forest | Behaviour that is simply unusual, without needing labels |
| Rules | Hand-written, explainable checks in Java | Clear patterns (fan-in ≥3, forwarding ≥70% within 2h, frozen receiver…) |

**Combined score:**

```
final = 0.30 × fraud probability + 0.30 × mule probability + 0.10 × anomaly + 0.30 × rule score
ALLOW < 0.30 ≤ MFA (OTP) < 0.55 ≤ HOLD < 0.80 ≤ BLOCK
```

On top of the thresholds there are **overrides**: a frozen receiver means BLOCK; strong rule evidence means HOLD or
BLOCK; a large new payee or a fan-in receiver means at least an OTP; and if the ML service is down, rules decide and
every transfer needs at least an OTP (**fail-safe**).

---

## 3. One transfer, step by step

This is the heart of the project. Be able to tell this story.

1. **Customer clicks Send** in React (`customer/CustomerApp.jsx`). The browser creates an **idempotency key** (a
   random ID for this one intended payment) and sends `POST /api/me/transfers` with the login token.
2. **The backend checks who is calling** (`security/AuthInterceptor.java`). Is the token valid? Is the role
   CUSTOMER? The sender is forced to be the customer's *own* account.
3. **Duplicate check** (`TransactionService.create`). If this idempotency key was already used, the original
   transaction is returned and nothing is charged again.
4. **Validation:** do the accounts exist, are they different, is the sender frozen, is there enough balance?
5. **Rules** (`risk/RuleEngine.java`) look at recent completed transfers in MySQL: fan-in, rapid onward,
   chain depth, draining the account, new payee, velocity, flagged or frozen accounts.
6. **ML scoring** (`ml/MlClient.java` → Python `/score`). The backend sends the transfer plus the recent network of
   transfers. Python (`scoring.py`) computes features with the **same code used in training** (`features.py`) and
   returns the fraud probability, mule probabilities for the sender and receiver, the anomaly score and reasons.
7. **Combine** (`risk/RiskEngine.java`): weighted score → thresholds → overrides → decision, plus a list of
   human-readable reasons.
8. **Save** in one database transaction: the transaction row, the **risk assessment** (every score and reason), the
   alerts and the audit-log entries.
9. **Act on the decision:**
   - **ALLOW** → `ExecutionService.execute` moves the money now.
   - **MFA** → an OTP is generated and stored only as a hash; the customer must enter it. 3 wrong attempts → REJECTED.
   - **HOLD** → it waits in the analyst's review queue. Approve → execute; reject → never. If nobody acts in 24h →
     EXPIRED and never executes.
   - **BLOCK** → it never executes. If the sender looked like a mule, the account is put **under review**, and a
     **mule warning** is shown to them.
10. **Execution** (`service/ExecutionService.java`) is the *only* place money moves. It locks both account rows
    (always in the same order, to avoid deadlocks), re-checks the balance, debits, credits and marks the transfer
    COMPLETED. It refuses anything that is not APPROVED, so blocked or held transfers can never slip through.

**State machine** (memorise it):

```
ALLOW → APPROVED → COMPLETED
MFA   → PENDING_MFA → (correct OTP) APPROVED → COMPLETED     (3 wrong) → REJECTED
HOLD  → HELD → (analyst approves) APPROVED → COMPLETED        (rejects) → REJECTED   (24h) → EXPIRED
BLOCK → BLOCKED (final)
APPROVED but the balance is gone at execution → FAILED
```

---

## 4. The four portals

| Role | Who in real life | Can do | Cannot do |
|---|---|---|---|
| CUSTOMER | Bank customer | Own account only: send money, OTP, cancel pending transfers, see warnings, report fraud | See other accounts or any model internals |
| ANALYST | Bank fraud team | Dashboard, alerts, review queue, freeze or review accounts, escalate cases | Manage users |
| INVESTIGATOR | Police / cyber cell | Read cases, trace money, read the audit log, update case findings, print a report | Approve, freeze or move money (read-only by design) |
| ADMIN | Bank IT / compliance | Users, settings, simulation lab, every staff screen | Use the customer portal as someone else |

**Hand-offs:** a customer report or analyst escalation becomes an **investigation case**, which the investigator
works. Every step is audited, including *who opened a case file*. This record of who touched the evidence is called a
**chain of custody**.

**Why separate portals?** This is the **principle of least privilege**: each person can do only what their job needs.
It also makes the "who benefits" story clear.

---

## 5. Machine learning concepts

### 5.1 The datasets

| Dataset | What it is | Used for |
|---|---|---|
| **PaySim** (Kaggle `ealaxi/paysim1`) | Simulated mobile-money transactions based on real logs from an African mobile-money service. Columns: step (hour), type, amount, sender/receiver, balances before and after, isFraud | Transaction model |
| **IBM Transactions for AML** (NeurIPS 2023) | Simulated bank transfers with labelled laundering patterns: fan-in, fan-out, cycles, scatter-gather | Mule model |
| **SAML-D** | Another synthetic AML dataset with 28 typologies | Planned cross-dataset test |
| **Our synthetic generators** (`synthetic.py`) | Same column formats, used when the Kaggle files are absent | Default training here |

Be honest: **the default models are trained on our generated data**. The scripts load the real files automatically
when you put them in `ml-service/data/raw`.

### 5.2 Random Forest
- A **decision tree** asks yes/no questions ("is amount > 90% of balance?") until it reaches an answer. One tree
  overfits easily.
- A **Random Forest** trains many trees (we use 200), each on a random sample of rows and features, and averages
  their votes. That gives a stable **probability** between 0 and 1.
- Why we use it: it handles mixed features well, needs little tuning, is robust, and gives **feature importance**.
- `class_weight="balanced_subsample"` makes the rare fraud class count more (see imbalance below).

### 5.3 Isolation Forest
- **Unsupervised**: it learns from normal data only, with no labels needed.
- The idea: unusual points are easy to "isolate" with few random splits. The fewer splits needed, the more anomalous
  the point.
- We train it on normal account behaviour and turn its score into 0–1.
- Why: new fraud patterns have no labels yet, and anomaly detection can still notice them.

### 5.4 Logistic Regression (baseline)
A simple linear model. We report it so the Random Forest's improvement can be measured. Every model needs a
**baseline** to compare against.

### 5.5 Class imbalance
Fraud is under 1% of transactions. A model that always says "not fraud" is 99% *accurate* but useless. So:
- We **don't report accuracy** as the main metric.
- We use class weights and choose the decision threshold on validation data.

### 5.6 Metrics (be able to explain each)

The **confusion matrix:**

| | Predicted fraud | Predicted normal |
|---|---|---|
| **Actually fraud** | TP (caught) | FN (missed) |
| **Actually normal** | FP (false alarm) | TN |

| Metric | Formula | Plain meaning |
|---|---|---|
| Precision | TP / (TP + FP) | Of the transfers we flagged, how many were really fraud? (Analyst workload) |
| Recall | TP / (TP + FN) | Of all the fraud, how much did we catch? (Money saved) |
| F1 | 2·P·R / (P + R) | Balance of precision and recall |
| ROC-AUC | Area under the true-positive vs false-positive curve | Ranking quality. It can look high even on imbalanced data, so treat it with care |
| **PR-AUC** | Area under the precision–recall curve | The best single number for rare fraud |
| Recall @ 1% FPR | Recall when only 1% of normal transfers are falsely flagged | Realistic bank operating point |

**Our results** (`ml-service/reports/metrics.md`, synthetic data):
- Transaction RF: precision 0.56, recall 0.63, **F1 0.59**, PR-AUC 0.60. Logistic regression: F1 0.45.
- Mule detection: rules only F1 0.02 (catches mules but flags everyone), Isolation Forest 0.06, RF 0.36,
  **combined 0.42**. That is the argument for a hybrid design.

### 5.7 Data leakage (an important viva point)
**Leakage** means the model sees information it would not have at decision time. PaySim's `newbalanceOrig`,
`newbalanceDest` (balances *after* the transaction) and `isFlaggedFraud` give the answer away. Papers using them report
about 99%. We **removed them** and use only pre-transaction information, so our numbers are lower but honest.

### 5.8 Time-based split
We train on earlier data and test on later data (60 / 15 / 25%). A random split would let the model "see the future"
and look better than it really is. The 15% **validation** part is used only to choose the decision threshold.

### 5.9 Train/serve consistency
`features.py` is used by **both** training and live scoring, so features are computed identically. We found and fixed
a real bug here: the backend sent only 48h of history, so old relationships looked "new". It now sends 30 days of the
two parties' history.

### 5.10 Label design (another real bug we fixed)
At first, a mule's *first* incoming payment was labelled "mule". But at that moment it looks exactly like anyone's
first payment, so the model learned that "every first receipt is a mule" (0.99). We **dropped those ambiguous
examples** and added realistic look-alikes (big one-off payments, small shops). Precision fell, but the model became
honest and sensible. Good ML is mostly about good labels.

### 5.11 Explanations
For each flagged transfer, the service lists the features whose values sit on the "fraud side" of the training data,
ranked by Random Forest importance. For example: "many distinct senders in 24h", "money forwarded almost as fast as it
arrives". This is simpler than **SHAP**, which is future work.

---

## 6. Graph concepts

- **Graph:** accounts are **nodes**; transfers are **directed edges** (arrows) carrying amount and time.
- **Directed multigraph:** two accounts can have many transfers between them.
- **Graph features per account** (24-hour window, `features.py`):

| Feature | Meaning |
|---|---|
| fan_in / fan_out | Number of distinct senders / receivers |
| in_count, out_count, in/out amounts | Activity volume |
| pass_through | Money out ÷ money in (≈1 means a pipe) |
| min_hold_minutes | Fastest time between receiving and sending on |
| upstream_depth | Longest chain of quick hops ending here |
| new_counterparty_share | How many counterparties are brand new |

- **Upstream depth** is computed with **dynamic programming** over edges in time order: the depth of an edge is
  1 + the deepest edge that arrived at its sender in the previous 24h.
- **Time-respecting path:** when tracing money downstream, each next hop must happen *after* the money arrived. A
  transfer made yesterday cannot carry money that arrives today. This idea comes from **FlowScope** (AAAI 2020).
- **BFS (breadth-first search)** collects accounts within N hops for the graph view.
- **Role heuristics** (`GraphService.classify`): likely unwitting mule, mule pattern needing review, layering hop,
  likely collector, possible victim. These describe *behaviour*, not guilt.

---

## 7. Backend concepts (Java / Spring Boot)

| Concept | Where | Explain it as |
|---|---|---|
| **REST API** | `web/*Controller.java` | URLs plus HTTP verbs: GET reads, POST creates, PATCH updates; JSON in and out |
| **Layered architecture** | controller → service → repository | Controllers handle HTTP, services hold business logic, repositories talk to the database |
| **Dependency injection** | Constructors receive services | Spring creates the objects and wires them together |
| **JPA / Hibernate** | `domain/*.java` with `@Entity` | Java classes mapped to database tables |
| **Spring Data repositories** | `repo/*Repository.java` | Interfaces; Spring writes the SQL from the method names or `@Query` |
| **DTOs** | `web/dto/*.java` | Separate response objects, so internal fields never leak (customers never see model scores) |
| **@Transactional** | Services | All-or-nothing: if any step fails, nothing is saved |
| **Pessimistic locking** | `lockById` (`SELECT … FOR UPDATE`) | Two transfers on the same account wait for each other instead of both spending the money |
| **Lock ordering** | `ExecutionService` | Always lock the lower account ID first, so two transfers cannot deadlock each other |
| **Optimistic locking** | `@Version` fields | Detects if a row changed underneath us |
| **Idempotency** | `idempotency_key` unique column | Retrying the same request never pays twice |
| **Scheduled job** | `HoldExpiryJob` | Every minute, expire holds older than 24h |
| **Validation** | `@NotBlank`, `@DecimalMin`… | Bad input gets a 400 error before any logic runs |
| **Error handling** | `GlobalExceptionHandler` | Every error becomes JSON `{status, code, message}` |
| **Fail-safe** | `MlClient` returns empty on failure | If the ML service is down, rules decide and at least an OTP is required |

**HTTP status codes used:** 200 OK, 201 Created, 204 No Content, 400 Bad request, 401 Not signed in,
403 Wrong role, 404 Not found, 409 Conflict (wrong state, key reused), 422 Business rule (insufficient funds).

---

## 8. Security concepts

| Concept | In this project |
|---|---|
| **Password hashing** | PBKDF2-HMAC-SHA256 with a random salt and 120,000 iterations (`PasswordHasher.java`). The password itself is never stored. |
| **Salt** | Random bytes added per user, so identical passwords produce different hashes |
| **Bearer token** | After login, a random 256-bit token is sent in every request: `Authorization: Bearer …`. Only its SHA-256 hash is stored, and it expires in 8h |
| **Authentication vs authorisation** | Authentication = *who are you* (login). Authorisation = *what may you do* (`@RequireRole`) |
| **Least privilege** | Each role gets only what it needs. Investigators are read-only |
| **Object-level checks** | A customer can only act on transactions from their own account (another's returns 404) |
| **OTP** | 6 digits, valid 5 minutes, stored as a hash, 3 attempts. Demo mode shows it on screen instead of sending an SMS |
| **Audit log** | Append-only record of logins, decisions, executions, reviews and case access |
| **Prototype limits** | No HTTPS, no staff MFA, no account lockout. A real bank adds these plus an identity provider |

---

## 9. Frontend concepts (React)

| Concept | Where |
|---|---|
| **Components** | Every page is a function returning JSX (`pages/*.jsx`) |
| **State and effects** | `useState` holds data; `useEffect` loads data or draws the graph |
| **Custom hook** | `useLoad` in `components.jsx`: load data and handle errors and reloads |
| **Context** | `auth.jsx`: the signed-in user is available everywhere |
| **Routing** | `react-router-dom`: URL → page. Each role gets different routes (`App.jsx`) |
| **API layer** | `api.js`: one place that adds the token and turns errors into messages |
| **Charts** | Recharts (dashboard bars) |
| **Graph drawing** | Cytoscape.js (`FlowGraph.jsx`): node colour = role, dashed red edge = blocked |
| **Vite dev proxy** | `/api` from port 5173 is forwarded to 8080, so there are no CORS problems in development |

---

## 10. Database design (MySQL)

| Table | Holds | Key points |
|---|---|---|
| accounts | Customers' accounts | `CHECK (balance >= 0)`; `version` for optimistic locking |
| transactions | Every transfer attempt | Unique `idempotency_key`; status, decision, risk score; indexes on (account, time) |
| risk_assessments | Why each decision was made | All scores, rules fired and reasons: the **decision record** |
| alerts | Explained suspicious-activity alerts | Type, severity, account, transaction, open/resolved |
| otp_challenges | OTP attempts | Hash only, expiry, attempts |
| audit_logs | Who did what, when | Append-only |
| users | Logins | Password hash, role, linked account for customers |
| auth_tokens | Sessions | Token hash and expiry |
| investigation_cases | Cases for investigators | Source (analyst or customer), priority, status, findings |

Schema: `database/schema.sql`. Tables are created automatically on backend start, and demo data is seeded
(`DataSeeder.java`).

---

## 11. Code map: which file does what

**Python ML (`ml-service/fraudshield_ml/`)**

| File | Job |
|---|---|
| `synthetic.py` | Generates PaySim-format and IBM-AML-format data with injected laundering patterns and realistic look-alikes |
| `datasets.py` | Loads the real Kaggle files if present, converts them to edges, builds labelled account snapshots |
| `features.py` | Transaction features and graph features; shared by training and serving |
| `train.py` | Trains RF / LR / Isolation Forest, time split, thresholds, metrics, ablation; writes models and reports |
| `scoring.py` | Loads the models and scores one transfer with reasons |
| `service.py` | FastAPI endpoints `/score`, `/health`, `/model-info` |

**Java backend (`backend/src/main/java/com/fraudshield/`)**

| Folder / file | Job |
|---|---|
| `domain/` | Entities: Account, Transaction, RiskAssessment, Alert, OtpChallenge, AuditLog, AppUser, InvestigationCase |
| `repo/` | Database access |
| `risk/RuleEngine.java` | The explainable mule rules |
| `risk/RiskEngine.java` | Combines ML and rules into a decision |
| `ml/MlClient.java` | Calls Python, with fail-safe |
| `service/TransactionService.java` | The transfer workflow, review, holds, cancel |
| `service/ExecutionService.java` | The only place money moves (locking) |
| `service/OtpService.java` | OTP issue and verify |
| `service/AlertService.java` | Explained alerts and the mule warning |
| `service/GraphService.java` | Graph, tracing, role classification |
| `service/CaseService.java` | Investigation cases |
| `service/CustomerService.java` | Customer-safe views and actions |
| `service/ScenarioService.java` | Attack simulations |
| `security/` | Password hashing, tokens, role checks |
| `web/` | REST controllers and DTOs |

**React (`frontend/src/`)**: `App.jsx` (portals and routes), `pages/Login.jsx`, `customer/CustomerApp.jsx`,
`pages/Dashboard.jsx`, `ReviewQueue.jsx`, `Alerts.jsx`, `MoneyFlow.jsx`, `Cases.jsx`, `CaseDetail.jsx`, `Users.jsx`,
`Scenarios.jsx`, `Model.jsx`, `FlowGraph.jsx`.

**Tests:** `ml-service/tests/test_ml.py` (7), `backend/src/test/...` (27), `tests/e2e/run_e2e.py` (34).

---

## 12. Glossary

| Term | Meaning |
|---|---|
| AML | Anti-Money Laundering |
| KYC | Know Your Customer: identity details a bank holds |
| MFA / OTP | Multi-factor authentication / one-time password |
| Typology | A known laundering pattern (fan-in, fan-out, cycle, scatter-gather, chain) |
| Scatter-gather | Money split across many accounts, then collected again |
| False positive | An honest transfer flagged as fraud |
| Threshold | The score above which we act |
| Ablation | Removing parts of a system to measure each part's contribution |
| Idempotent | Doing it twice has the same effect as doing it once |
| Fail-safe | When a part fails, the system defaults to the safer behaviour |
| Synthetic data | Generated, not real, data |
| Hybrid model | ML combined with rules |

---

## 13. Self-test (answer aloud; if you can, you're ready)

1. Explain the money-mule problem in two sentences, and why the intermediary gets arrested.
2. Name the four decisions and when each happens.
3. Walk through a transfer from the click to the money moving. Which single class moves money?
4. Why can a BLOCKED or expired transfer never execute?
5. What is an idempotency key, and what happens if the same key is sent twice? With a different amount?
6. Why lock accounts in ID order?
7. What does a Random Forest do? An Isolation Forest? Why use both?
8. Why is accuracy a bad metric here? What do precision and recall mean for a bank?
9. What is data leakage, and which PaySim columns leak?
10. Why a time-based split instead of a random one?
11. Name four graph features and what each reveals about a mule.
12. What is a time-respecting path?
13. How does the system decide someone is a *likely unwitting mule*? Why "likely"?
14. What happens if the Python service crashes?
15. How are passwords and OTPs stored?
16. What can an investigator *not* do, and why?
17. What are the two ML bugs you found and fixed, and what did each teach you?
18. What are the limitations, and what would you do next?

## 14. Study plan for tonight (about 2 hours)

| Time | Do |
|---|---|
| 20 min | Sections 1–4 here; tell the "one transfer" story aloud |
| 20 min | Run the app; follow `DEMO_GUIDE.md` once end to end |
| 25 min | Section 5 (ML) and open `ml-service/reports/metrics.md` |
| 15 min | Sections 6–8; open `RuleEngine.java` and `ExecutionService.java` and read them once |
| 15 min | Self-test questions aloud |
| 15 min | Viva questions in `DEMO_GUIDE.md`; prepare your limitations answer |
| 10 min | Re-run the demo; check the logins work |
