# UI Testing Lab (`ui-lab`)

Automated UI testing lab for ITDS362 (Software Quality Assurance and Testing), automating Selenium's web form and QuickPizza test case `QP-01` using two chosen tool parts: **Part 3 (Robot Framework)** and **Part 4 (Cypress)**.

## Chosen Tool Parts

### Part 3: Robot Framework (`robot/`)

The `robot/` folder holds the Robot Framework + SeleniumLibrary test suites (`first.robot`, `web_form.robot`, `pizza_scenario.robot`), the reusable QuickPizza keyword resource file (`resources/quickpizza.resource`), `requirements.txt`, and the HTML reports, logs, and screenshots from two full headless runs in `results/run1/` and `results/run2/`.

Run the full QP-01 scenario from the `robot/` folder (with `.venv` activated and `CHROMEDRIVER` set):

```bash
robot -d results/run1 -v BROWSER:headlesschrome pizza_scenario.robot
```

### Part 4: Cypress (`cypress/`)

The `cypress/` folder holds the Cypress end-to-end specs (`cypress/e2e/web-form.cy.js` and `cypress/e2e/pizza-scenario.cy.js`), the custom `adminLogin` command in `cypress/support/commands.js`, `cypress.config.js`, and the full-run screenshots and videos in `cypress/screenshots/` and `cypress/videos/`.

Run all Cypress specs in Chrome from the `cypress/` folder (after `npm install`):

```bash
npx cypress run --browser chrome
```
