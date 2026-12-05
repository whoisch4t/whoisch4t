<h1 align="center">Batuhan Sarısoy</h1>

<p align="center">
  <code>whoischat@github:~$</code><br />
  <b>English</b> · <a href="https://github.com/whoisch4t/whoisch4t/blob/main/readme.tr.md">Türkçe</a>
</p>

<p align="center">
  Full-stack developer. Lead Developer and UI/UX Designer at <a href="https://bleemapp.com"><b>Bleem</b></a>, based in Turkey.<br />
  I build products end to end: mobile and web interfaces, APIs, real-time services, databases and deployment.<br />
  <sub>Open to full-time roles, freelance projects and remote work.</sub>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/whoischat/"><img src="https://skillicons.dev/icons?i=linkedin" width="40" alt="LinkedIn" title="LinkedIn" /></a>&nbsp;
  <a href="mailto:batuhansrsy0@gmail.com"><img src="https://skillicons.dev/icons?i=gmail" width="40" alt="Email" title="batuhansrsy0@gmail.com" /></a>
</p>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/whoisch4t/whoisch4t/output/pacman-contribution-graph-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/whoisch4t/whoisch4t/output/pacman-contribution-graph.svg">
    <img alt="Pac-Man eating my GitHub contribution graph" src="https://raw.githubusercontent.com/whoisch4t/whoisch4t/output/pacman-contribution-graph.svg" width="800">
  </picture>
</div>

<h2 align="center">Stack</h2>

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,vue,tailwind,nodejs,express,go,cs,lua,postgres,mysql,prisma,redis,docker,nginx,linux,githubactions,figma&perline=10" alt="TypeScript, JavaScript, React, React Native, Next.js, Vue, Tailwind CSS, Node.js, Express, Go, C#, Lua, PostgreSQL, MySQL, Prisma, Redis, Docker, Nginx, Linux, GitHub Actions, Figma" />
</p>

<h2 align="center">Work</h2>

<table align="center">
  <tr>
    <td width="150" align="center" valign="middle">
      <a href="https://bleemapp.com"><img src="https://bleemapp.com/logo-blue.png" width="110" alt="Bleem" /></a>
    </td>
    <td valign="top">
      <h3><a href="https://bleemapp.com">Bleem</a></h3>
      <b>Lead Developer · UI/UX Designer</b> · <sub>May 2026 – present · remote</sub><br /><br />
      Ride-hailing platform piloting in Girne, Northern Cyprus, built around a driver subscription instead of a per-ride commission. I lead front-end development and design the product's interface and user experience in Figma.<br /><br />
      Passenger and driver apps for iOS and Android in React Native (Expo), admin and partner dashboards, and the website. Dispatch finds the nearest on-duty drivers with an indexed PostGIS query, offers the ride to one driver at a time with a 15-second window, and widens the search radius from 5 to 10 km when nobody is nearby. Express API and a real-time socket server on PostgreSQL, running in Docker behind Nginx.<br /><br />
      <img src="https://skillicons.dev/icons?i=ts,react,nextjs,tailwind,nodejs,express,postgres,docker,nginx,figma" height="32" alt="TypeScript, React, React Native, Next.js, Tailwind CSS, Node.js, Express, PostgreSQL, Docker, Nginx, Figma" /><br /><br />
      <sub>Live product, private code. The public repos below are the ones you can read.</sub>
    </td>
  </tr>
  <tr>
    <td width="150" align="center" valign="middle">
      <img src="icons/fiveline.png" width="90" alt="FiveLine" />
    </td>
    <td valign="top">
      <h3><a href="https://fiveline.com.tr">FiveLine</a></h3>
      <b>Co-founder · Developer</b> · <sub>2024 – present</sub><br /><br />
      Small studio I run with a friend, selling software to game communities. <b>10+ paying customers.</b><br /><br />
      <b>Discord bot as a service:</b> multi-tenant bots. A payment through PayTR provisions a new bot instance automatically, and the customer configures everything from a web dashboard after linking their Discord account. Also a form builder for application, staff and ban-appeal forms, branded per community.<br /><br />
      <b>FiveM server bridge:</b> server dumps let cheaters read every client-side Lua file, so tokens kept on the client leak. I wrote a resource (C# on the server, Lua on the client) that connects to our socket server with a license key verified against the server's registered IP, so secrets never reach the client. From the dashboard, owners run console commands and watch players and vehicles on a live 3D map, which updates only when a position moves at least 0.5 units.<br /><br />
      <img src="https://skillicons.dev/icons?i=nodejs,cs,lua,mysql,discord" height="32" alt="Node.js, C#, Lua, MySQL, Discord" /><br /><br />
      <sub>Private code.</sub>
    </td>
  </tr>
</table>

<h2 align="center">Selected projects</h2>

<table align="center">
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/whoisch4t/jobflow">jobflow</a></h3>
      Job search tracker: applications on a drag-and-drop board, status history, interviews, offers and CV versions, plus analytics on response, interview and offer rates. Rotating refresh tokens, English and Turkish UI.<br /><br />
      <img src="https://skillicons.dev/icons?i=ts,nextjs,express,prisma,postgres,docker" height="32" alt="TypeScript, Next.js, Express, Prisma, PostgreSQL, Docker" />
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/whoisch4t/convo">convo</a></h3>
      Realtime team chat with workspaces, public and private channels, file sharing, @mentions, presence, typing indicators and read receipts. Raw WebSockets with Redis pub/sub, so it scales past one server.<br /><br />
      <img src="https://skillicons.dev/icons?i=ts,nextjs,express,redis,postgres,docker" height="32" alt="TypeScript, Next.js, Express, Redis, PostgreSQL, Docker" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/whoisch4t/i18n-auto">i18n-auto</a></h3>
      CLI that keeps i18n JSON files in sync and translates only missing or changed keys with DeepL. Placeholders stay intact, and a <code>--check</code> mode fails CI when translations are out of date.<br /><br />
      <img src="https://skillicons.dev/icons?i=js,nodejs" height="32" alt="JavaScript, Node.js" />
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/whoisch4t/daily-onekb-dump">daily-onekb-dump</a></h3>
      A small experiment: leave exactly 1024 bytes of something, every day.<br /><br />
      <img src="https://skillicons.dev/icons?i=vue" height="32" alt="Vue" />
    </td>
  </tr>
</table>

<h2 align="center">Contact</h2>

<p align="center">
  The best way to reach me is email: <b><a href="mailto:batuhansrsy0@gmail.com">batuhansrsy0@gmail.com</a></b><br />
  <sub>I read every message about roles and projects.</sub>
</p>

<p align="center">
  <img src="divider.svg" alt="" width="840" />
</p>
