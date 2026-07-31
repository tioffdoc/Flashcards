# Flashcards Progressive Web App (PWA) Requirements

## 1. Project Overview

Create an **offline-first Progressive Web App (PWA)** for studying flashcards. The application must work on **iOS** and should function completely offline after installation. All features, including creating, editing, searching, studying, and analyzing flashcards, must work without an internet connection. All user data should be stored locally on the device.

---

# 2. Home Screen

The Home Screen should use a **modern card-based scrolling layout**. At the top of the screen, display a personalized greeting based on the time of day, for example:

* Good Morning, John
* Good Afternoon, John
* Good Evening, John

The greeting should use the name entered by the user.

The Home Screen should contain the following cards.

---

## Today

Display today's study statistics, including:

* Total number of flashcards completed today.
* Number of correct answers.
* Number of incorrect answers.
* Average response time for each topic.
* Highlight topics where my response time is significantly higher than my average.

---

## Weekly Progress

Display weekly study statistics, including:

* Total number of correct answers.
* Total number of incorrect answers.
* Weakest topics based on:

  * Number of incorrect answers.
  * Difficulty ratings provided after each flashcard.
  * Average response time.
* Most improved topics compared with the previous week based on the increase in correct answers.
* Average response time for each topic.

---

## Progress Graphs

Include two separate graphs:

* Daily Progress
* Weekly Progress

Requirements:

* Upward trends should be displayed in **green**.
* Downward trends should be displayed in **red**.
* The graphs should clearly show performance trends over time.

---

# 3. Daily Goal ( display it on Home Screen)

Allow me to create a fully customizable study session.

The Daily Goal should include:

* Number of flashcards.
* Subject selection.
* Topic selection under each subject.
* Support selecting multiple subjects.
* Support selecting multiple topics.

The flashcards included in the goal can be filtered by:

* Only previously answered incorrectly.
* All flashcards within the selected topics.
* Random mode.

Random mode should also provide the following options:

* Random incorrect flashcards only.
* Random flashcards from all selected topics.

Once the goal has been created, include a **START** button that begins the study session using the selected flashcards.

---

# 4. Flashcard Study Session

When studying flashcards:

* Display one flashcard at a time.
* After I answer a flashcard:

  * Show the correct answer.
  * Display the amount of time taken to answer.
  * Ask me to rate the difficulty using four separate options:

    * Easy
    * Medium
    * Hard
    * Very Hard

Include an **EXIT** button that allows me to leave the study session at any time before completing the goal.

If I exit early, save all completed progress.

---

# 5. Performance Analysis

The application should automatically identify weak topics.

The analysis should consider all of the following:

* Number of incorrect answers.
* Difficulty ratings (Easy, Medium, Hard, Very Hard).
* Average response time.

The combination of these factors should determine the weakest topics and the topics that require additional practice.

---

# 6. Navigation

Place a **hamburger menu** in the top-left corner.

Selecting it should open a sidebar containing:

* Search
* Add Flashcard

---

# 7. Search

The search feature should allow me to search across:

* Subjects
* Topics
* Flashcard questions
* Flashcard answers

The search results should display matching flashcards immediately.

---

# 8. Add Flashcards

Selecting **Add Flashcard** should open the flashcard management screen.

The hierarchy should be:

Subject → Topic → Flashcard

### Subject

Display a **+** button beside **Subject**.

Selecting it should allow me to create new subjects.

---

### Topic

Each subject should contain multiple topics.

Display a **+** button beside **Topic**.

Selecting it should allow me to create new topics within the selected subject.

---

### Flashcards

Each topic should contain multiple flashcards.

Each flashcard should include:

**Front**

* Question

**Back**

* Answer
* Explanation
* Optional images

Every field should be editable.

After creating a flashcard, display a **SAVE** button centered at the bottom of the screen.

Previously saved flashcards should also be editable.

---

# 9. User Profile

Place a **User Profile** icon in the top-right corner.

When selected:

* Ask only for the user's name.
* Store the name locally on the device.
* Use the stored name to display a personalized greeting on the Home Screen based on the current time of day.

---

### Settings

Include a **Settings** option within the User Profile screen.

**Appearance**

* Light Mode
* Dark Mode
* Accent Color (user-selectable)
* Font Size: Small, Medium, Large

**Backup and Restore**

* Export: save all app data (subjects, topics, flashcards, progress history, and settings) to a local file.
* Restore: import data from a previously exported file, replacing or merging with current data.

**Date Format**

* DD/MM/YYYY
* MM/DD/YYYY
* YYYY/MM/DD

All settings should persist locally on the device and apply immediately across the app.

---

# 10. General Requirements

The application should have a clean, modern, and intuitive user interface.

The design should be optimized for iPhone screens while remaining responsive for other devices that support Progressive Web Apps.

The code should be modular, maintainable, and scalable.

The application should prioritize fast performance, smooth animations, and an excellent user experience while operating entirely offline.
