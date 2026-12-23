# LAB-006 — Controlled Test Environment

## Objective

Create a minimal, deterministic HTML/CSS fixture and validation protocol for Multi-Agent Lab V1.0.

## Preflight

Verify branch `main`, HEAD `2f225d5`, and a clean working tree.

Stop if the baseline does not match.

## Test fixture

Create `tests/fixture/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Web Lab</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Web Lab</h1>
        <nav>
            <a href="#services">Features</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <main>
        <section id="features">
            <h2>Features</h2>

            <article id="card" class="feature-card">
                <h3>Project analysis</h3>
                <p>Evaluate website structure and quality.</p>
            </article>

            <article id="card" class="info-card">
                <h3>Design review</h3>
                <p>Review layout and visual consistency.</p>
            </article>
        </section>

        <section id="contact">
            <h2>Contact</h2>
            <p>Contact the project team.</p>
        </section>
    </main>
</body>
</html>
```

Create `tests/fixture/style.css`:

```css
body {
    margin: 0;
    background-color: #ffffff;
    color: #b9b9b9;
    font-family: Arial, sans-serif;
}

header {
    padding: 16px;
}

nav a {
    color: #b9b9b9;
    margin-right: 12px;
}

main {
    width: 900px;
    margin: 0 auto;
}

.feature-card {
    padding: 20px;
    padding: 20px;
    border: 1px solid #dddddd;
}

.info-card {
    padding: 20px;
    border: 1px solid #dddddd;
}
```

## Validation protocol

Create `docs/test-plan.md` documenting the following expected results:

- Bug Hunter: broken `#services` fragment reference, duplicate `card` identifiers, and fixed-width layout overflow at narrow viewport widths.
- Design Critic: insufficient text contrast and responsive-layout limitations, with an explicit distinction between source-based and rendered visual analysis.
- Verifier: independently assess worker findings and reject a deliberately false claim that the viewport meta element is absent.
- Monitor: diagnose a clearly labeled simulated communication anomaly using supplied evidence only.
- Web Improvement Coach: produce three practical, evidence-supported recommendations, distinguishing improvements from confirmed bugs.
- Minimizer: identify the duplicated padding declaration and duplicated card styling without changing behavior.

Additional validation requirements:

- Do not provide expected findings to the worker agents.
- Verify native skill and agent discovery in a fresh session.
- Attempt visual-evidence delivery to the Design Critic and report any tool limitation.
- Record actual delegation counts, observed execution results, and available token measurements.
- Confirm that fixture contents remain unchanged during analysis.
- Distinguish runtime verification, static analysis, and simulated scenarios.
- Do not deliberately stall a real agent.

## Historical archive

Save this prompt verbatim as `docs/prompts/006-test-environment.md`.

## Constraints

- Preserve all existing agent, skill, and governance definitions.
- Do not correct the intentionally seeded fixture defects.
- Do not install dependencies.
- Do not invoke agents or skills.
- No remote operations.

## Completion

Validate the fixture and test protocol, then commit:

`test: add controlled website fixture and validation protocol`

Report the resulting commit, file structure, and working tree status.

Stop after preparation.
