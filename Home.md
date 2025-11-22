Welcome to the What-we-eat wiki!

# 🍽️ What We Eat – Group Dining Decision Platform

A fun, fast, and fair way for groups in Thailand to decide where and what to eat.

---

## 📌 Background
In Thai culture, eating together with friends, family, or colleagues is important, but deciding *where to eat* often leads to wasted time and conflicts.  

Existing apps like GrabFood, Wongnai, or LINE MAN focus mainly on food ordering, not on helping groups reach a fair decision.  

**Problem to solve:**  
Enable groups to decide on a restaurant quickly and fairly, considering local cuisine, budget, and group preferences.

---

## 🎯 Objectives
- Help groups decide on a restaurant efficiently.  
- Ensure fairness (everyone has input).  
- Provide smart recommendations (location, cuisine, ratings, allergies, mood).  
- Save time and reduce conflicts.

---

## ⚙️ Key Features
- **Room-based Group Decision** – Create/join rooms via QR or code.  
- **Preference Setup** – Each participant sets cuisine, budget, allergies, mood.  
- **Smart Suggestions** – Restaurants fetched from APIs (Google Maps, Wongnai, GrabFood, LINE MAN).  
- **Group Voting** – Swipe/list interface for Accept/Reject.  
- **Fair Decision-Making** – Final choice based on majority with smart tie-break rules.  
- **Post-Dining Feedback** – Ratings & optional photo uploads.  
- **Admin Tools** – Moderate reviews/photos, manage data, analytics.  

---

## 🔒 Privacy
- Admins see only flagged content or aggregated statistics.  
- Votes and preferences are private to the group.  
- Data stored securely in **Thailand** (PDPA-compliant).  

---

## 🛠️ Tech Stack
- **Frontend**: React, Next.js
- **Backend**: Next.js 
- **Database**: PostgreSQL  
- **Deployment**: Docker + GitHub Actions (CI/CD)  
- **APIs**: Google Maps

---

## 🚀 Usage Flow
1. **Create/Join Room** – Host shares code or QR.  
2. **Set Preferences** – Cuisine, budget, mood, allergies.  
3. **Suggestions** – Restaurants fetched & filtered by APIs.  
4. **Voting** – Group members Accept/Reject.  
5. **Decision** – Highest approval wins (fair tie-break).  
6. **Result** – Chosen restaurant shown with map directions + share option.  
7. **Feedback** – Quick rating & photos for better future recs.  

---

## 👤 User Roles
- **Guest** – Join rooms, set preferences, vote.  
- **Registered User** – History, reviews, photos, personalized suggestions.  
- **Host** – Create/manage rooms (equal voting power).  
- **Admin** – Moderate content, manage restaurant data, monitor analytics.  

---

## 📍 Impact
- Saves time and reduces arguments.  
- Makes group dining more enjoyable.  
- Helps restaurants reach more potential customers.  

---

# 📄 Documentation & Videos

* [GG Doc Link](https://docs.google.com/document/d/1lpNJAadCo4cqqWD7-w_K0akjBc4lDBaMn1u7tO5rYpU/edit?usp=sharing)
* [Jira Link](https://whatweeat.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog?atlOrigin=eyJpIjoiZjAxM2M3MDRlNDgzNGFiYTkwNTM3ZmFmZjMwMzI3OGEiLCJwIjoiaiJ9)

### Software Demonstration
[Demo video Link](https://youtu.be/lyA92GLkeNM?si=_H367hINM2da1Pe7)

### Sprint Videos

* [Sprint 1](https://youtu.be/OVbAiq7yjBQ?feature=shared)
* [Sprint 2](https://youtu.be/CaL2scmboik)
* [Sprint 3](https://youtu.be/HSwlEBdlIQ0?si=959Ukg6LlrAV8a6I)
* [Sprint 4](https://youtu.be/ovUweeUERIg?si=9hN5qsMwIIqY5lsN)
* [Sprint 5](https://youtu.be/wVv01Df6Tfk?si=cgTUS_y8mc96Ty0i)

### Software Development Video
[Video Link](https://youtu.be/LgBe3M6c_2I?si=Cyu-Fi4_BKWMw47e)
---



