# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Four audiences, all confirmed by the maintainer:

- **Participating students** of the University of Applied Sciences Upper Austria, Hagenberg Campus. Before and during the jam they look up dates, register a team, wait for the topic and upload their animation.
- **Friends, family and alumni.** They want to see what a year's teams made and follow the award ceremony.
- **Prospective students.** For them the site is a showcase of the Department of Digital Media: what students animate in 36 hours.
- **Sponsors and press.** They want to see what the jam is and who supports it.

## Product Purpose

The website of the Hagenberg Animation Jam, an annual 36-hour race to create a short animation, organised by a team of students for students of the Hagenberg Campus, under the Department of Digital Media. It does two jobs:

1. **Run the current jam:** dates, team registration, the timed release of the topic, upload of the finished animations.
2. **Keep the record of the jams:** the jams since 2021 and what their teams made.

Success means that a participant finds what they need for the jam without asking the organisers, and that a visitor understands what the jam is and can see its results.

## Positioning

A jam run by students for students: the organising team looks after the participants during the 36 hours, and the results are screened at an award ceremony at the university, where the audience votes on the prizes.

## Operating Context

- The topic is announced the day before the jam. The jam runs from Saturday, 9 am to Sunday, 9 pm.
- Some time after the jam, the animations are screened at an award ceremony at the university, which is also streamed on the jam's YouTube channel. An audience vote decides which animation receives which prize.
- Prizes: Best Animation, Best Sound, Best Composition, Best Storytelling, Best Shitpost and Best Experimental Animation.
- News and questions go through the jam's Discord server.
- The organising students maintain the content as YAML files and images in this repository. Every push to `main` goes live.

## Capabilities and Constraints

- Static site built with HydePHP and the shared Jam Engine (`vendor/hagenberg-jams/jam-engine`, preset `animation`), hosted on Cloudflare Pages. Views, styles and scripts come from the engine. A change to the look is made in the engine, or as a view override in `resources/views/`. The engine also serves the Hagenberg Game Jam, so it must stay free of content that is specific to one jam.
- Site copy is in English.
- Light and dark mode are both supported.
- The texts and images of an animation come from the teams. Their length, quality and format vary, and team names can be long or contain emoji and special characters.
- **Old years count as much as the newest one.** An early jam must look and work as well as the latest, also with little or missing material.
- A jam's topic never appears before its release time.
- Terminology: jam, animation (project), team, award, topic, award ceremony.
- **Undecided:** no animations are published on the site yet (`_data/projects/` does not exist). How a finished animation is shown on its page has to be settled when the first year is added.

## Brand Commitments

- Name: Hagenberg Animation Jam. Tagline: "Creating Animations in No Time".
- Brand colour set through `--jam-primary-50` to `--jam-primary-950` in `resources/assets/app.css`.
- The site must stay clearly recognisable as an event at the University of Applied Sciences Upper Austria, Department of Digital Media.

## Evidence on Hand

- Jam metadata for 2021 to 2026: `_data/jams/YYYY.yaml`.
- Home page copy, gallery photos and sponsors: `_data/homepage.yaml`, `_media/`.
- Team names of 2026: `_data/teams/2026.yaml`.
- No published animations, testimonials, visitor numbers or press quotes are on hand. Do not invent any.

## Product Principles

1. **The animations lead.** The site exists to show what the teams made. Its own chrome stays behind their work.
2. **Every year is first class.** A design must hold for the oldest and thinnest entries as well as the newest.
3. **Content arrives as it is.** Teams write the texts and deliver the films. The design has to cope with whatever they hand in.
4. **No questions to the organisers.** Dates, registration, topic and upload must be findable by a first-year student without help.
5. **By students, at a university.** It is playful, because students run it, but it stays credible as part of the university.

## Accessibility & Inclusion

WCAG 2.2 AA is the binding standard: contrast, keyboard operation and screen reader support, in light and dark mode.
