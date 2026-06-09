# 🌙 Nightly Flow - Task Management App
A modern, sleek Task Management application built with Flutter, featuring a beautiful "Moon at Night" aesthetic. This project demonstrates best practices in state management, UI/UX design, and performance optimization.
## ✨ Features
-   **Seamless State Management**: Powered by the `Provider` package for real-time UI updates and efficient data flow.
-   **Full CRUD Functionality**: 
    -   **Create**: Add new tasks through a stylized bottom sheet.
    -   **Read**: View your nightly tasks in a beautifully organized list.
    -   **Update**: Toggle task completion status with a strike-through effect or edit task titles.
    -   **Delete**: Remove tasks with smooth swipe-like animations.
-   **Modern Nightly UI**:
    -   Deep midnight-blue gradient backgrounds.
    -   Glowing moon icon and golden-yellow moonlight accents.
    -   Glassmorphic card designs with subtle borders.
-   **Fluid Animations**: Utilizes `AnimatedList` for elegant `SizeTransition` effects when adding or removing tasks.
-   **Optimized Performance**: Follows Flutter best practices to ensure smooth 60 FPS performance even with large lists.
## 🛠️ Technologies Used
-   **Flutter SDK**: The core framework for high-performance cross-platform development.
-   **Dart**: The programming language optimized for UI.
-   **Provider**: For clean, scalable state management.
-   **Material 3**: Leveraging the latest Android design language.
## 🚀 Getting Started

### Prerequisites
-   Flutter SDK installed (v3.0.0 or higher recommended)
-   Dart SDK
-   An Android/iOS emulator or physical device

### screenshots
![home screen](screenshots/homeScreen.jpg)
![task view](screenshots/taskView.jpg)

- 
### Installation
1.  **Clone the repository**:
     ```bash
    https://github.com/fffshafi902-droid/enhanced-to-do-project.git
    ```
2.  **Navigate to the project directory**:
    ```bash
    cd nightly-flow-tasks
    ```
3.  **Install dependencies**:
    ```bash
    flutter pub get
    ```
4.  **Run the app**:
    ```bash
    flutter run
    ```
## 📂 Project Structure
-   `lib/main.dart`: Contains the entire application logic including:
    -   `Task`: The data model.
    -   `TaskProvider`: State management logic using `ChangeNotifier`.
    -   `MyApp`: Theme configuration and root setup.
    -   `TaskListScreen`: The main UI layer with animations and modal sheets.
## 📜 License
This project is open-source and available under the MIT License.
---
*Capture your thoughts before sleep. Plan your peace.* 🌙