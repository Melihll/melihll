<div align="center">

<img src="./assets/system-flow.gif" width="100%" alt="Animated overview of the software development process">

# Melih Dereli

**Software · AI · Data**

[LinkedIn](https://www.linkedin.com/in/melihdrl) · [Medium](https://medium.com/@drlmelih8) · [KPSS Koçum](https://kpsskocum.com.tr/)

</div>

I’m a final-year Management Information Systems student at Bandırma Onyedi Eylül University in Türkiye. I build software for real users and study the decisions behind it, from database rules to what happens when a release goes wrong.

## What I’m building

### [KPSS Koçum](https://github.com/Melihll/kpss) · Study planning and session tracking

I built this app around one learner’s daily routine. A single study session can involve a video lecture and a textbook at the same time. The app needs to remember both positions while counting the study time once.

Three questions have shaped the design.

| What could go wrong? | Where to look |
| --- | --- |
| A break gets counted as study time. | [Timer logic](https://github.com/Melihll/kpss/blob/develop/apps/web/src/lib/study-session-timer.ts) and [tests](https://github.com/Melihll/kpss/blob/develop/apps/web/src/lib/study-session-timer.test.ts) |
| A plan becomes outdated before the learner accepts it. | [Planner lifecycle tests](https://github.com/Melihll/kpss/blob/develop/tests/integration/planner-v2-proposal-lifecycle.test.ts) |
| Another account tries to read a learner’s records. | [PostgreSQL row-level security tests](https://github.com/Melihll/kpss/blob/develop/tests/integration/auth-rls.test.ts) |

Built with React, TypeScript, Supabase and PostgreSQL. [Explore the interface with sample data](https://github.com/Melihll/kpss/tree/develop/docs/product/ux-lab-evidence/coach-visual-polish).

## Other projects

**[F1 pit stop prediction](https://github.com/Melihll/f1-pitstop-prediction)** · Python, XGBoost, Streamlit

I used lap data to predict whether a driver would pit on the next lap. The [evaluation](https://github.com/Melihll/f1-pitstop-prediction/blob/main/figures/XGBosst.png) shows why an alert system can catch most stops and still produce too many false alarms.

**[RAGsherlock](https://github.com/Melihll/RAGsherlock)** · Python, FastAPI, LangGraph, Chroma

An interactive mystery where each suspect has a separate collection of memories. The [retrieval tool](https://github.com/Melihll/RAGsherlock/blob/main/graph/nodes.py) looks up relevant details as the player asks questions.

**[MERCEK Career](https://github.com/Melihll/mercek-career)** · FastAPI, React, TypeScript

An experiment in turning a job listing into interview questions and a focused study plan.

## What I’m learning

I’m working through Harvard’s CS50 SQL course and exploring how to release cloud applications safely. My next question is how to detect a broken user workflow early enough to stop a rollout.
