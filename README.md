# Cut's & Craft Unisex Salon

A responsive, single-page website for Cut's & Craft Unisex Salon in Dindoli, Surat. It presents the salon, its services and gallery, and lets visitors prepare an appointment request to send through WhatsApp.

## Project structure

```text
cuts and craft/
|-- index.html   # Complete website: HTML, CSS, JavaScript and embedded photos
|-- README.md    # Project overview and usage
|-- .gitignore   # Ignore rules for generated files and local tooling
|-- .github/
|   `-- workflows/
|       `-- deploy.yml  # Publish the static site to GitHub Pages
`-- LICENSE      # Repository license
```

The site is intentionally self-contained: it has no build step, package manager, or local asset folder. Google Fonts are loaded online; system font fallbacks are provided.

## Three-layer structure visualization

```text
                    +---------------------------------------+
                   / 1. PRESENTATION                       /|
                  / Header, hero, services, gallery,        / |
                 / reviews, contact and responsive styling /  |
                +---------------------------------------+   |
                | 2. INTERACTION                         |   |
                | Mobile navigation, service selection,  |  /
                | booking steps and form validation      | /
                +---------------------------------------+/
                | 3. INTEGRATIONS                         |
                | WhatsApp, Justdial, Google and Maps     |
                +---------------------------------------+
```

## Page and booking flow

```mermaid
flowchart TD
    Visitor --> Home
    Home --> About
    Home --> Services
    Home --> Gallery
    Home --> Reviews
    Home --> Contact
    Services --> Booking
    Booking --> ChooseServices[Choose services]
    ChooseServices --> YourDetails[Enter name and phone]
    YourDetails --> ChooseDate[Choose date]
    ChooseDate --> ChooseTime[Choose available time]
    ChooseTime --> ReviewRequest[Review request]
    ReviewRequest --> WhatsApp[Open WhatsApp message]
    WhatsApp --> SalonConfirmation[Salon confirms availability]
    Reviews --> Justdial
    Reviews --> Google
    Contact --> Maps
```

## Features

- Responsive salon landing page with navigation, service cards, gallery, reviews and contact information.
- Five-step appointment request flow with service selection and validation for name, Indian mobile number, date and time.
- Appointment details are formatted into a WhatsApp message. Visitors must send the message in WhatsApp; the salon confirms availability.
- Click-to-call, WhatsApp, directions, Justdial reviews and a Google review option.
- Embedded salon images and reduced-motion support.

## Run locally

No installation or build is needed. Open `index.html` in a browser.

Alternatively, from this folder start a local server:

```powershell
py -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deploy with GitHub Pages

This is a plain static HTML site, so it does not need Vite, Node.js, or an npm build. The GitHub Actions workflow copies `index.html` into a Pages artifact and deploys it whenever a commit is pushed to `main`. You can also start a deployment manually from the repository's **Actions** tab.

To enable deployment:

1. Open the repository's **Settings → Pages**.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. Push a commit to `main` or run **Deploy salon website to GitHub Pages** from the **Actions** tab.

After the first successful deployment, the site will be available at:

<https://dipeshgirase12-ai.github.io/cuts-and-craft-salon/>

## Updating salon details

The content, styles and behavior are all in `index.html`. Search for the salon configuration in the inline JavaScript to update the WhatsApp number, address, services or gallery. Update the structured data in the document head as well if the salon's name, phone, address or opening hours change.

Review destinations and the directions link are regular anchors in the page markup. The Google quick-review option currently opens the salon's existing Google listing, where visitors can continue to leave a review.

## Technical notes

- Appointment requests are not stored or submitted to a server; WhatsApp is used to complete the request.
- The gallery photos are embedded in the HTML, so there is no separate image directory.
- Google Fonts and external review/directions links require an internet connection.
