
Follow these steps to prepare your environment for development and testing. Whether you're contributing code, testing features, or exploring the project, these instructions will help you start smoothly. 

## Prerequisites

1. **Git:** Ensure `git` is installed on your system. If not, download it [here](https://git-scm.com/).
2. **IntelliJ IDEA:** We recommend using **IntelliJ IDEA (Community Edition)** with **JetBrains Toolbox** to manage updates and multiple JetBrains products. Download IntelliJ [here](https://www.jetbrains.com/idea/) (you may need to scroll down on the **Downloads** page to find the community edition). If installing the IDE with **JetBrains Toolbox**, visit [this link](https://www.jetbrains.com/toolbox-app/) instead.
3. **Java Development Kit (JDK):** You may need to install JDK 17 if it does not come with your IntelliJ installation. Here is an installation guide from the [geeksforgeeks website](https://www.geeksforgeeks.org/download-and-install-java-development-kit-jdk-on-windows-mac-and-linux/).
4. A **GitHub Account**, with SSH key set-up. You can follow [this guide to create an account](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github), [this guide to create an SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) and [this guide to add the SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

## 1. Cloning the Project
You can clone Roky via IntelliJ or the command line:

### Option A: Clone via IntelliJ

1. Open IntelliJ IDEA.
2. Go to **File > New > Project from Version Control**.
3. Paste the repository URL: `git@github.com:PPartisan/Roky.git`
4. Select a directory and click **Clone**.

### Option B: Clone via Command Line

1. Open your terminal.
2. From an appropriate directory, run the following command:
```bash
git clone git@github.com:PPartisan/Roky.git
```
3. Navigate into the project directory:
```bash
cd Roky
```
## 2. Configuring the Application
If you are cloning the project for the first time, you may need to specify the Java version and run Gradle sync. 

### Set the Gradle JVM
1. Navigate to **File → Settings...** (keyboard shortcut, **Ctrl + Alt + S**).
2. From the **Settings** dialog box, navigate to **Build, Execution, Deployment → Build Tools → Gradle**.
3. A **Gradle JVM** dropdown menu is at the bottom of the box. From here, select _Project SDK 17_. If this does not exist, select _Download JDK_: set the version to _17_ and the vendor to _Amazon Corretto_.

### Set the Project JDK
1. Navigate to **File → Project Structure** (keyboard shortcut, **Ctrl + Alt + Shift + S**).
2. From the **Project** selection, click the **SDK** dropdown menu and select _17_. If this does not exist, select _Download JDK_ and set the version to _17_ and the vendor to _Amazon Corretto_.

### Run a Gradle Sync
1. On the far right of the IDE, there is an elephant-shaped icon. Hovering over it shows a "Gradle" tooltip. Press this to open the Gradle pane.
2. From this pane, click the button in the top row, fourth from the left. It looks like a "save" or "download" icon. Hovering over this button will show a "Download Sources" tooltip.
3. Wait for this step to complete. If you are running for the first time, it may take several minutes.

## 3. Setup Supabase CLI

Roky uses Supabase as its backend to store user and chat message data. To simplify development and protect our production server from work on our `develop` branch, we use Supabase CLI while building features. Supabase CLI creates a local Supabase server on your development machine, which means we can use and test the behaviour of Supabase without affecting our production server. So, it is strongly recommended that all new contributors configure Supabase CLI on their development machines. The official instructions exist [here](https://supabase.com/docs/guides/local-development/cli/getting-started?queryGroups=platform&platform=windows&queryGroups=access-method&access-method=studio), and we have guides on our [Supabase](https://github.com/PPartisan/Roky/wiki/Supabase) page written by Roky contributors. 

If you continue to experience problems, please raise an [Issue](https://github.com/PPartisan/Roky/issues) if the situation requires modifying our Wiki. Otherwise, communicate them on the [Discussions](https://github.com/PPartisan/Roky/discussions/categories/q-a) board or raise them in our WhatsApp channel.

## 4. Running the Application
You can run Roky directly from IntelliJ or the command line using Gradle.

### Option A: Run from IntelliJ

1. Open the `main.kt` file and press the green "Run" symbol next to `fun main()`.

### Option B: Run from the Command Line

1. First, build the project by running:
```bash
./gradlew assemble
```
Once assembled, you can run the application using:
```bash
java -jar build/libs/Roky-1.0-SNAPSHOT.jar
```
Note that the name of the jar file may differ from `Roky-1.0-SNAPSHOT.jar`. Check the contents of the `build/libs` directory.

### Configuring Roky to use Supabase-CLI

Distributed releases of Roky use Supabase as a backend, but for safety reasons, Roky contributors do not typically use this production server during development. Instead, Roky contributors have two strategies to simulate interactions with Supabase: hardcoded mocks and Supabase-CLI. 

_Hardcoded mocks_ refer to Roky source code that returns predetermined values for various user interactions. For example, logging in via the Login screen may "authenticate" against a list of usernames and passwords in the source code. Supabase-CLI, on the other hand, refers to an instance of Supabase designed to run locally on a contributor's computer. It captures the interactions between our app and our production server more accurately but requires more work to configure and deploy. The [Setup Supabase CLI](https://github.com/PPartisan/Roky/wiki/Project-Setup#3-setup-supabase-cli) section provides instructions on how to install and run Supabase-CLI.

To switch between these two strategies, contributors may modify the `USE_LOCAL_MOCKS` constant in the `gradle.properties` file in the project root directory. To use the _Hardcoded Mocks_ strategy, set `USE_LOCAL_MOCKS=true`. To use the _Supabase-CLI_ strategy, set this same value to `false`. 

To use _Supabase-CLI_, you must also create a `secrets.properties` file in the project root directory, and add the constants `SERVER_URL` and `CLIENT_KEY` with their respective values:
- SERVER_URL = http://127.0.0.1:54321
- CLIENT_URL = (this will be either the 'anon_key' or 'publishable key' depending on your Supabase CLI version)

## 5. Key Technologies Used

Roky currently uses the following libraries and tools:

* **Lanterna:** Lightweight UI framework for text-based user interfaces.
* **Supabase:** Backend service for authentication and database management.
* **Koin:** Dependency injection for better code modularity.
* **Kotlin Coroutines:** Enables asynchronous programming with concise code.
* **JUnit5 & Kotest:** Testing frameworks for unit and integration tests.
* **MockK:** Mocking framework for Kotlin to support unit testing.
* **Ktor:** A framework for building asynchronous server and client applications.

## Next Steps
Once you’ve set up the project, please familiarise yourself with our Contribution Guidelines so you can understand our coding standards.
If you encounter any issues during setup, please refer to the FAQ or ask for assistance in the **WhatsApp group**.