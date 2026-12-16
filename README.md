# Awesome-People-Workforce-Analytics

# Top People & Workforce Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Attrition Prediction, Headcount Planning & Self-Hosted People Analytics*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **People & Workforce Analytics**. These tools help HR, finance, and business leaders understand workforce composition, predict attrition risk, analyze compensation equity, and plan headcount—moving from static HR reports to continuous, evidence-based workforce intelligence.

**Examples** include Oracle Fusion HCM Analytics, Visier, Workday People Analytics, ChartHop, Lattice, Culture Amp, SAP SuccessFactors People Intelligence, Crunchr, One Model, Orgnostic, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine but fragmented open-source presence**, concentrated in **attrition prediction pipelines and educational dashboards** rather than full people analytics platforms. **GitHub topic search** surfaces dozens of repositories focused on employee attrition prediction with SHAP explainability, XGBoost models, and Streamlit dashboards . The gap versus SaaS is **enterprise data integration, governance, and multi-source workforce modeling**—Oracle Fusion HCM Analytics ships 2,000+ prebuilt KPIs , while open-source projects typically analyze a single HR dataset.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Fusion HCM Analytics](https://www.oracle.com/)**  
  Prebuilt cloud-native analytics for Oracle Cloud HCM with **2,000+ best-practice HCM KPIs**, managed data pipelines, and ready-to-use machine learning for attrition prediction and risk detection . Covers headcount trends, turnover (involuntary, new hire, high performer), absence analysis, recruiting metrics, talent review, succession planning, diversity equity, and compensation equity . **Best for**: Oracle Cloud HCM customers wanting packaged workforce insights without building a warehouse.

- **[Visier](https://www.visier.com/)**  
  People analytics platform with **Vee AI Agent** (40% customer adoption increase, 100% active user increase), **Model Context Protocol** integration with OpenAI ChatGPT and Anthropic Claude, and 14 new data extensions including point-of-sale and travel expenses for finance teams . Focus areas include manager effectiveness, skills-informed talent strategy, and planning model extensibility to FP&A systems . **Best for**: enterprises wanting AI-driven people analytics with broad data integration and agentic intelligence.

- **[Workday People Analytics](https://www.workday.com/)**  
  Augmented analytics surfacing **prioritized insights with explanatory narratives** across VIBE Index, workforce composition, retention/attrition, hiring, talent/performance, and skills . **VIBE Index** measures Value, Inclusion, Belonging, and Equity with a maturity model and parity benchmarks across intersections . **Configuration-dependent**: Employee Sentiment requires Peakon opt-in, Hiring requires Recruiting SKU, Skills requires HCM SKU, Talent/Performance requires Talent Optimization SKU . **Best for**: Workday HCM customers wanting AI-powered insights without manual analysis.

- **[ChartHop](https://www.charthop.com/)**  
  AI-powered people operations platform connecting workforce, business, and financial data . **June 2026 updates**: **Impact Dashboard** for Finance-ready headcount planning scenarios with waterfall charts (by-type/quarterly/monthly, drillable pivot by department); **Nine Box talent matrix** in Data Explorer (scales to 12-box/16-box); **ChartHop AI** can make changes via conversation with explicit approval before any update; **deeper two-way ADP Workforce Now sync** with 100+ field mappers . **Best for**: HR and Finance teams wanting shared headcount planning on a live organizational model.

- **[Lattice](https://lattice.com/)**  
  Performance and people management platform with **Lattice MCP** (pulls reviews, 1:1 notes, feedback, goals into AI chat), **AI Agent in 1:1s** (summer 2026), **evidence-based review drafts** grounded in real performance context, **auto-generated calibration groups**, and **Calibration Insights** flagging outlier ratings . **Best for**: teams wanting AI-assisted performance reviews and calibration grounded in real work data.

- **[Culture Amp](https://www.cultureamp.com/)**  
  People analytics module with **retention, comp ratio, promotion rate, and internal mobility** metrics; cross-platform data combining engagement, performance, and demographics; **Explore Data** natural-language interface; **Scenarios** for headcount and turnover forecasting (coming soon) . **Culture Intelligence** blends AI, people science, and organizational context for tailored insights . **Best for**: organizations wanting engagement data integrated with people analytics.

- **[SAP SuccessFactors People Intelligence](https://www.sap.com/)**  
  People analytics solution in SAP Business Data Cloud unifying HR, skills, and business data . **Data models** cover workforce composition, compensation, skills, learning, goals, succession, and career development . **Joule AI copilot** for self-service metrics and forecasts; harmonizes SAP and third-party data to eliminate silos . **Best for**: SAP SuccessFactors customers wanting AI-powered people insights across the SAP ecosystem.

- **[Crunchr](https://www.crunchr.com/)**  
  People analytics platform covering **hires, leavers, org structure, DE&I, mobility, performance, engagement, succession, rewards, absenteeism, and skills/learning** . Features **natural-language AI assistant**, strategic goal tracking, **industry benchmarking**, **driver analysis** for metric root causes, and **forecasting** for predictive workforce planning . **Best for**: HR teams wanting digestible, guided insights across the full employee lifecycle.

- **[One Model](https://www.onemodel.co/)**  
  People Data Cloud with **open architecture**—bring your own data models and methodologies, adapt to changing priorities (e.g., adding badging systems or collaboration tools for flexible work analysis) without waiting on IT . **Best for**: organizations wanting a flexible platform that adapts to evolving workforce questions rather than rigid templates.

- **[Orgnostic](https://www.orgnostic.com/)**  
  People analytics platform specializing in **strategic insights for HR leaders**—integrating HR data, generating predictive insights, facilitating data storytelling, consolidating scattered HR data, and producing automated reports and data health checks . **Best for**: HR leaders wanting data consolidation and storytelling support.

## Open-Source GitHub Projects

- **[End-to-End People Analytics System (96% AUC)](https://github.com/)**  
  Python-based people analytics system identifying at-risk employees with **96% AUC accuracy** . Covers full pipeline: data engineering, ML modeling, **SHAP explainability**, interactive dashboard with segment analysis, and a **retention What-If simulator** . **Best for**: teams wanting a complete attrition prediction reference implementation with explainability and scenario simulation.

- **[Enterprise AI-Powered HR Decision Support](https://github.com/)**  
  Enterprise HR decision support system for **predictive employee attrition analytics** with SHAP explainability and **LangGraph RAG retention agent** . **Best for**: teams exploring agentic AI for HR retention workflows.

- **[Employee Attrition Prediction (XGBoost, 0.83 ROC-AUC)](https://github.com/)**  
  Attrition prediction with **XGBoost (0.83 ROC-AUC)**, SHAP explainability, **Cox survival analysis**, cohort retention, and Streamlit dashboard. Built on a **responsible-use framework** (protected attributes excluded, disparate-impact audit) . **Best for**: teams wanting survival analysis alongside classification, with responsible-AI guardrails.

- **[HR Analytics Dashboard with Attrition Prediction](https://github.com/)**  
  Power BI-style HR analytics dashboard with **attrition prediction and HR assistant** . **Best for**: teams wanting a dashboard-first reference implementation.

- **[HR Data Warehouse with Attrition Prediction](https://github.com/)**  
  Enterprise HR data warehouse with **PostgreSQL, Python, XGBoost, and Power BI** . **Best for**: teams wanting a warehouse-centric analytics architecture reference.

- **[AURA (Attrition Understanding & Retention Analytics)](https://github.com/)**  
  Interactive HR analytics web application combining **data visualization, predictive analytics, and AI-driven insights** to identify at-risk employees and uncover attrition drivers . **Best for**: teams wanting a web-app reference for attrition analytics.

### Additional Strong Open-Source Options

- **FastAPI Attrition Scoring Service** — Compares 5 models (Logistic Regression, Decision Tree, Random Forest, SVC, KNeighbors) on IBM HR dataset. Documents an **accuracy-paradox**: deployed KNN has highest accuracy (84.7%) but lowest recall (0.11) on employees who actually leave . **Best for**: teams learning why accuracy alone is misleading for attrition prediction.
- **ANN Attrition Predictor with SMOTE** — ANN-based predictor with SMOTE-balanced training, FastAPI backend, and Streamlit dashboard for real-time risk scoring .
- **HR Attrition Analysis (Excel/Python/SPSS/Tableau)** — Predictive modeling with **91.84% accuracy** identifying turnover drivers across 1,470 IBM employees .

**Frameworks for building custom systems**: For **a complete attrition prediction pipeline with explainability**, the **96% AUC system** provides data engineering, ML, SHAP, and a What-If simulator . For **survival analysis alongside classification**, the **XGBoost + Cox model** includes responsible-AI guardrails . For **a warehouse-centric architecture**, the **PostgreSQL + XGBoost + Power BI** reference demonstrates the data layer . **No open-source project matches Oracle Fusion HCM Analytics' 2,000+ prebuilt KPIs , Visier's MCP integration with ChatGPT/Claude , or ChartHop's Finance-ready headcount planning with ADP two-way sync **—those are commercial differentiators.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source people analytics is attrition-prediction-heavy**: GitHub topic search surfaces dozens of repositories focused on **employee attrition prediction** with SHAP, XGBoost, and Streamlit dashboards . **No open-source project matches the breadth of Oracle Fusion HCM Analytics (2,000+ KPIs) , Visier's agentic AI and MCP integration , or ChartHop's Finance-ready headcount planning **.
- **Accuracy alone is misleading for attrition**: One FastAPI service documents an **accuracy-paradox**—KNN has the highest accuracy (84.7%) but the **lowest recall (0.11)** on employees who actually leave . Evaluate precision/recall and business impact, not just accuracy.
- **Workday People Analytics is SKU-gated**: Employee Sentiment requires Peakon opt-in, Hiring requires Recruiting, Skills requires HCM, and Talent/Performance requires Talent Optimization . Verify what your Workday contract includes before assuming availability.
- **SaaS data integration depth varies**: Oracle Fusion HCM Analytics provides **Oracle-managed data pipelines and models** for Oracle Cloud HCM data . Visier released **14 new extensions** in 2025 including point-of-sale and travel expenses . Open-source projects typically analyze a single HR dataset without enterprise integration.

---

**Made for HR analysts, people-ops teams, and developers evaluating people analytics and workforce intelligence infrastructure.**  
Let's be honest about the gap between enterprise people analytics platforms and open-source attrition prediction pipelines.
