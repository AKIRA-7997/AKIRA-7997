![AKIRA — Applied AI, mobile and games](./assets/akira.svg)

<p align="center">I'm <strong>Gowthaman S.</strong>, an AI &amp; Data Science undergraduate at <strong>Chennai Institute of Technology</strong> (B.Tech, class of 2029).<br> I build Flutter apps, Python backends and games in Godot.</p>

### Apps & local AI

<picture>
  <source media="(max-width: 960px)" srcset="https://raw.githubusercontent.com/AKIRA-7997/AKIRA-7997/main/assets/fit-mobile.svg">
  <img width="100%" src="./assets/fit.svg" alt="FiTGUY — Search foods, adjust portions and log meals. Basic chat still works offline.">
</picture><br>
<picture>
  <source media="(max-width: 960px)" srcset="https://raw.githubusercontent.com/AKIRA-7997/AKIRA-7997/main/assets/ether-mobile.svg">
  <img width="100%" src="./assets/ether.svg" alt="ETHER — Local voice chat, searchable memory and visual explanations for study videos.">
</picture>

<details>
<summary><strong>Inside FiTGUY and ETHER · Private repositories</strong></summary>

#### FiTGUY · Fitness companion

`Dart` `Flutter` `Firebase` `Gemini` · Private repository

I connected USDA FoodData Central to a meal tracker that recalculates nutrition as you adjust portions. Firestore saves meal and chat history per user. When Gemini is unavailable, a rule-based assistant handles basic questions.

I'm developing a custom fitness model alongside the app, starting with training data review and response evaluation.

#### ETHER · Desktop assistant & study tools

`Python` `FastAPI` `Ollama` `SQLite` · Private repository

**ETHER Presence** runs on Windows. I keep conversations in SQLite and use FTS5 to search them, even after switching local models. It supports voice input, spoken replies and one-time approvals for desktop actions.

**Ether Essence** pairs YouTube playback with explanations, graphs and visual examples for studying.

</details>

### Machine learning & systems

<a href="https://github.com/AKIRA-7997/GOODIE_AI"><picture>
  <source media="(max-width: 960px)" srcset="https://raw.githubusercontent.com/AKIRA-7997/AKIRA-7997/main/assets/goodie-mobile.svg">
  <img width="100%" src="./assets/goodie.svg" alt="GOODIE AI — Retail demand forecasting">
</picture></a><br>
<a href="https://github.com/AKIRA-7997/FLOCKVISION"><picture>
  <source media="(max-width: 960px)" srcset="https://raw.githubusercontent.com/AKIRA-7997/AKIRA-7997/main/assets/flock-mobile.svg">
  <img width="100%" src="./assets/flock.svg" alt="FlockVision — Farm planning &amp; profit simulation">
</picture></a><br>
<a href="https://github.com/AKIRA-7997/WORKSHOP"><picture>
  <source media="(max-width: 960px)" srcset="https://raw.githubusercontent.com/AKIRA-7997/AKIRA-7997/main/assets/fashion-mobile.svg">
  <img width="100%" src="./assets/fashion.svg" alt="Fashion-MNIST — Clothing classification &amp; error analysis">
</picture></a><br>
<picture>
  <source media="(max-width: 960px)" srcset="https://raw.githubusercontent.com/AKIRA-7997/AKIRA-7997/main/assets/systems-mobile.svg">
  <img width="100%" src="./assets/systems.svg" alt="UniFleet — Warehouse robot routing &amp; scheduling. Algorithms in Python — String matching, graphs &amp; backtracking">
</picture>

<details>
<summary><strong>Engineering notes, tests and pull requests</strong></summary>

**[GOODIE AI](https://github.com/AKIRA-7997/GOODIE_AI) · Retail forecasting**\
Our two-person team built a Flutter app that turns demand forecasts into restocking advice. A Flask API serves our scikit-learn Random Forest model. My [workspace pull request](https://github.com/AKIRA-7997/GOODIE_AI/pull/1) adds saved inventory, input validation and API tests.

**[FlockVision](https://github.com/AKIRA-7997/FLOCKVISION) · Farm planning**\
My Flutter simulator estimates broiler weight and shows how feed costs and market prices affect profit. The [forecast tests](https://github.com/AKIRA-7997/FLOCKVISION/blob/main/test/prediction_service_test.dart) check how uncertainty changes with less input data.

**[Fashion-MNIST](https://github.com/AKIRA-7997/WORKSHOP) · Image classification**\
I trained a clothing classifier in TensorFlow/Keras and added [error analysis](https://github.com/AKIRA-7997/WORKSHOP/blob/main/cnn_image_classifier.py) to inspect the CNN's most confident mistakes.

**UniFleet · Warehouse simulation**\
I worked on routing and scheduling simulated warehouse vehicles with FastAPI, A* pathfinding and live WebSocket updates.

**Algorithms in Python**\
I implemented KMP and Rabin–Karp for string matching, Dijkstra’s algorithm for shortest paths and backtracking for N-Queens.

</details>

### Games & collaboration

<a href="https://github.com/AKIRA-7997/DAVE_CAN-"><picture>
  <source media="(max-width: 960px)" srcset="https://raw.githubusercontent.com/AKIRA-7997/AKIRA-7997/main/assets/dave-mobile.svg">
  <img width="100%" src="./assets/dave.svg" alt="DAVE CAN — Break line of sight. The enemy searches the last place it saw you.">
</picture></a><br>
<picture>
  <source media="(max-width: 960px)" srcset="https://raw.githubusercontent.com/AKIRA-7997/AKIRA-7997/main/assets/coop-mobile.svg">
  <img width="100%" src="./assets/coop.svg" alt="DAVE CAN Online — Room codes &amp; co-op networking">
</picture><br>
<a href="https://github.com/AKIRA-7997/Gaming_Hackathon_assets"><picture>
  <source media="(max-width: 960px)" srcset="https://raw.githubusercontent.com/AKIRA-7997/AKIRA-7997/main/assets/jam-mobile.svg">
  <img width="100%" src="./assets/jam.svg" alt="Game jam assets — Shared art and sound collection">
</picture></a>

I've also contributed to **Roblox games** and participated in the **OpenSwarm** hackathon.

<details>
<summary><strong>DAVE CAN gameplay, enemy AI and networking</strong></summary>

**[DAVE CAN](https://github.com/AKIRA-7997/DAVE_CAN-) · Stealth horror**\
I programmed [enemy behavior](https://github.com/AKIRA-7997/DAVE_CAN-/blob/main/scripts/enemy.gd) in Godot. When you break line of sight, the enemy searches your last known position before returning to patrol. My [gameplay guide](https://github.com/AKIRA-7997/DAVE_CAN-/pull/1) covers the escape mechanics.

**DAVE CAN Online · Co-op networking**\
I wrote a Python WebSocket relay so players can join rooms by code. The host runs the enemies and game logic.

</details>

### Project proposals

<picture>
  <source media="(max-width: 960px)" srcset="https://raw.githubusercontent.com/AKIRA-7997/AKIRA-7997/main/assets/ideas-mobile.svg">
  <img width="100%" src="./assets/ideas.svg" alt="StallGuard — UPI status updates &amp; duplicate warnings. Smart Farming Assistant — Crop disease risk maps from field data. Hackathon Tracker — Deadlines &amp; event updates from email">
</picture>

<details>
<summary><strong>About the proposals</strong></summary>

- **StallGuard** · Our K! Hacks concept shows the last confirmed step of a UPI payment and warns before a duplicate attempt.
- **Smart Farming Assistant** · Our Smart India Hackathon proposal combines crop photos and sensor readings to map areas at risk of disease spread.
- **Hackathon Tracker** · A proposal to extract deadlines and status changes from event emails and display them on one dashboard.

</details>
