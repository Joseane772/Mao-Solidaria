# Mão Solidária

A front-end prototype of a web platform that connects volunteers with organisations running volunteer campaigns. The interface is in Portuguese. Built in 2024 as a five-person team project at the University of Aveiro.

Live demo: https://joseane772.github.io/Mao-Solidaria/

## What you can do

- Register as a volunteer or as an organisation, and log in.
- Browse volunteering opportunities and apply to a campaign.
- As an organisation, create a campaign.
- View and edit your profile.
- Spend points on rewards: T-shirt (1000), mug (500), backpack (1500).

## How it works

Plain HTML, CSS and JavaScript, with no backend and no build step. Some pages load Tailwind CSS from its CDN. Users, applications, campaigns and points are stored in the browser's `localStorage`, so data stays in your browser and is not shared between visitors. This is a demo: do not enter real passwords, because they are stored in plain text.

```
index.html   home page
paginas/     other pages
js/          page logic
css/         styles
images/      images
```

## Run it locally

```bash
git clone https://github.com/Joseane772/Mao-Solidaria.git
cd Mao-Solidaria
python3 -m http.server 8000
```

Open `http://localhost:8000`. Any static file server will do.

## Using the demo

- **Volunteer:** on the home page choose "Quero ser voluntário", register, then log in.
- **Organisation:** choose "Preciso de voluntários", register, then log in.
- **Apply:** while logged in, open "Oportunidades de Voluntariado", pick one and press the apply button.
- **Rewards:** from your profile press "Ir para a Loja de Pontos" and click a reward. Your profile needs an address first.
- **Create a campaign:** log in as an organisation, open your profile, fill in the new campaign form.

## Known limitations

- Logging in with wrong credentials raises a script error and shows no message.
- The search box on the home page and the footer links do nothing.
- The points shown in the profile and the points used in the reward shop are stored separately and can differ.
- `history.html` and `detalhes_candidatura.html` are not linked from the rest of the site.
- There are no automated tests.

## Team

| Member | GitHub | Main areas, from the commit history |
| --- | --- | --- |
| Joseane Pereira | @Joseane772 (commits as `weza`) | Volunteer and organisation account pages, profile-type chooser, JavaScript for login, volunteer registration, campaigns, applications and profiles, folder structure and navigation |
| Tiago Oliveira | @tiagooliveira95 | Reward shop and points logic, organisation registration script, history and application detail pages |
| Nil Silva | @nilsilva11 | Login and registration pages and their styles |
| Beatriz Ferreira | @Beatriz0509 | Home page and visual design |
| Rafael Leite | @s3yh0 | Opportunities page and its styles |
