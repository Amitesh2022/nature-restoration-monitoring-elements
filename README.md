# Nature Restoration Monitoring Elements

## One-sentence benefit

Helps environment teams track ecosystem-restoration measures and national targets.

## Live demo

[Watch the working product](docs/demo.webm)

## Screenshots

![Nature Restoration Monitoring Elements](docs/screenshot.png)

## Main features

- See restoration measures and milestone progress.
- Search by ecosystem, region, owner, or status.
- Add a new restoration measure and move it through review.
- Reuse the components in different websites and frameworks.
- See loading, empty, success, and error information clearly.

## Technology used

Lit, Web Components, TypeScript, Spring Boot, Java, and automated tests.

## Installation instructions

Install Node.js 20 or later and Java 21 or later. Run `npm ci` in the main folder and `mvn spring-boot:run` inside `backend`. Then run `npm run dev` in another terminal and open the address shown.

## Commercial licensing/contact

For commercial licensing or project enquiries, contact Amitesh2022 through GitHub.

## Business problem and users

Countries need clear plans and evidence to restore forests, wetlands, rivers, seas, and urban nature. Environment teams, ecologists, land managers, water managers, and regional authorities use these components to follow delivery.

## Key workflows

Review restoration measures, search an ecosystem, add a measure, assign ownership, and follow each milestone until it is approved.

## Lit and Web Components highlights

Lit creates reusable page elements that work in plain websites or with other frontend frameworks. Each element manages its own display and sends clear events. Automated checks protect the reusable status component.

## Java backend highlights

The Java service lists, searches, creates, and updates real restoration records. It checks requests, returns clear errors, provides a health check, and includes Java tests.

## Architecture and state flow

The browser components call the Java service. The service checks and stores each restoration measure, then returns the result so every component stays up to date.

## Accessibility and responsive behaviour

Native controls, keyboard support, readable text, and layouts that adapt to narrow host pages help people use the product on different devices.

## Verification commands

Run `npm test`, `npm run build`, and `cd backend && mvn test package`.

## Structure

The `src` folder contains the reusable web components. The `backend` folder contains the Java service. The `docs` folder contains the screenshot and demo.

## Tradeoffs

The example keeps information in memory. A live service would use geospatial evidence, field surveys, secure accounts, and a permanent database.

## Roadmap

Add national targets, habitat maps, river-connectivity measures, field evidence, finance tracking, and public progress reports.

