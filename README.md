# UiPath Web Automation Demo

[![UiPath pack and analyze](https://github.com/mghazalde/uipath-web-automation-demo/actions/workflows/uipath-ci.yml/badge.svg)](https://github.com/mghazalde/uipath-web-automation-demo/actions/workflows/uipath-ci.yml)

Author: Mohamed Ghazal, Senior QA / Test Automation Lead.

A portfolio project showing web UI test automation with **UiPath Studio** (RPA):
a small, readable test suite of five independent test cases against a public practice
site, built with classic UiPath activities (Open Browser, Type Into, Click, Get Text,
Element Exists, Select Item, Inject JS Script) and plain Visual Basic expressions.
A GitHub Actions pipeline compiles the project and runs the UiPath Workflow Analyzer
on every push.

## Application under test

[the-internet.herokuapp.com](https://the-internet.herokuapp.com/), a well-known
test-automation practice site maintained by Sauce Labs
([source](https://github.com/saucelabs/the-internet)). All credit for the site goes to
its authors. The demo credentials it publishes are used here: user `tomsmith`,
password `SuperSecretPassword!`.

## Test cases

| ID | Workflow | Test case | What it verifies |
| --- | --- | --- | --- |
| TC01 | `Tests/TC01_LoginSuccess.xaml` | Login with valid credentials | After logging in, the flash banner says **"You logged into a secure area!"** |
| TC02 | `Tests/TC02_LoginInvalidPassword.xaml` | Login with an invalid password | A wrong password is rejected with the banner **"Your password is invalid!"** |
| TC03 | `Tests/TC03_AddRemoveElements.xaml` | Add and remove an element | **Add Element** creates a **Delete** button and clicking **Delete** removes it again |
| TC04 | `Tests/TC04_Dropdown.xaml` | Select a dropdown option | After **Select Item "Option 2"**, the select element's live value is `2` (read back with Inject JS Script) |
| TC05 | `Tests/TC05_DynamicLoading.xaml` | Wait for dynamically loaded content | Clicking **Start** on the Dynamic Loading example renders **"Hello World!"** |

Each test case is a separate workflow that opens its own browser, so the cases are
independent and can also be run one by one. `Main.xaml` is the runner: it invokes all
five in sequence, catches any failure per case, logs a PASS/FAIL line per case, prints
a summary, and fails the run if any case failed.

## Tech stack

| Layer | Choice |
| --- | --- |
| RPA tool | UiPath Studio, Community plan (free) |
| Activity style | Classic UI Automation activities, Visual Basic expressions |
| Dependencies | `UiPath.UIAutomation.Activities` 23.10.7, `UiPath.System.Activities` 23.10.5 (pinned versions that include the classic activities this project uses) |
| Browser | Google Chrome with the UiPath extension |
| CI | GitHub Actions on `windows-latest` with the official UiPath CLI (`UiPath.CLI.Windows`) |

## Project structure

```
project.json                          UiPath Studio project definition (open this in Studio)
Main.xaml                             Test runner: invokes all five cases, logs PASS/FAIL and a summary
Tests/TC01_LoginSuccess.xaml          TC01 - valid login
Tests/TC02_LoginInvalidPassword.xaml  TC02 - invalid password
Tests/TC03_AddRemoveElements.xaml     TC03 - add/remove elements
Tests/TC04_Dropdown.xaml              TC04 - dropdown selection (Select Item + Inject JS Script)
Tests/TC05_DynamicLoading.xaml        TC05 - dynamic loading
.github/workflows/uipath-ci.yml       CI: UiPath CLI pack + workflow analyzer on windows-latest
```

## Run it locally (Windows, free)

UiPath Studio and Robot run on Windows only, so you need a Windows 10/11 machine.

1. **Install UiPath Studio (Community, free).**
   Go to [uipath.com](https://www.uipath.com/), choose **Try UiPath Free**, and create a
   free account (Google/Microsoft sign-in works). From the Automation Cloud portal,
   download **UiPath Studio** (the Community plan is free for individuals) and install it.
2. **Sign in** in Studio with the same account. Choose the **Studio** (not StudioX) profile
   when asked.
3. **Install Google Chrome** if you do not have it.
4. **Install the UiPath Chrome extension** so the Robot can drive Chrome:
   in Studio, go to **Home > Tools > UiPath Extensions > Chrome** and click Install, then
   confirm in Chrome under `chrome://extensions` that **UiPath Web Automation** is enabled.
5. **Get this project:** clone the repo or download it as ZIP
   (`Code > Download ZIP`) and extract it.
6. **Open the project:** in Studio, **Open a Local Project** and select `project.json`.
   Studio restores the two activity dependencies automatically on first open.
7. **Run the suite:** open `Main.xaml` and press **Run** (F5). Chrome opens per test case;
   watch the Output panel for one PASS/FAIL line per case and the final summary.
   To run a single case, open its file under `Tests/` and press F5.

## CI pipeline

Every push and pull request runs [`.github/workflows/uipath-ci.yml`](.github/workflows/uipath-ci.yml):

1. Checks out the repo on a `windows-latest` runner (UiPath projects of type `Windows`
   can only be compiled on Windows).
2. Installs the official **UiPath CLI** (`dotnet tool install --global UiPath.CLI.Windows`).
3. Runs `uip rpa pack`, which restores the activity dependencies, runs the **UiPath
   Workflow Analyzer**, compiles every workflow, and produces the deployable `.nupkg`
   (uploaded as a build artifact).

A green badge means the project compiles cleanly and passes the workflow analysis.
Actually *executing* the five test cases needs a Windows machine with a browser - run
them locally as above, or connect the machine as a robot to a free Automation Cloud
community tenant and trigger the published process from Orchestrator.

## License

MIT - see [LICENSE](LICENSE). This license covers the workflows in this repository only,
not the practice site.
