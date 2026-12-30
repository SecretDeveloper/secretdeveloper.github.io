---
title: "Games"
menu:
  main:
    name: "Games"
    identifier: "games"
    weight: 10
---

{{< rawhtml >}}

<div class="games-showcase">
  <p class="games-showcase__kicker">Playable experiments</p>
  <p class="games-showcase__intro">Small browser games built to explore simulation, interface design, WebAssembly, and what changes when an idea becomes something you can actually play.</p>

  <section class="game-library" aria-labelledby="more-games-title">
    <div class="game-library__heading">
      <div>
        <p class="games-showcase__kicker">The arcade cabinet</p>
        <h2 id="more-games-title">More games</h2>
      </div>
      <p>Twelve projects, from downhill skiing and open-water sailing to tactical battles, arcade runs, puzzles, and dungeon crawls.</p>
    </div>

    <div class="game-grid">
      <article class="game-card game-card--carvr">
        <div class="game-card__media">
          <img src="/images/games/carvr.webp" width="800" height="450" alt="Snowboarder in an orange jacket riding through powder above a mountain valley at sunset" fetchpriority="high" decoding="async" />
        </div>
        <div class="game-card__body">
          <p class="game-card__eyebrow">Endless snowboarding</p>
          <h3>Carvr</h3>
          <p>Choose a mountain and see how far you can ride before your first crash. Carve through powder, clear rocks and land tricks to beat your best distance.</p>
          <a class="game-action" href="/games/carvr/">Start a run <span aria-hidden="true">→</span></a>
        </div>
      </article>

      <article class="game-card game-card--surfr">
        <div class="game-card__media">
          <img src="/images/games/surfr.webp" width="800" height="450" alt="Windsurfer racing across a Pacific swell off Oʻahu at sunrise" fetchpriority="high" decoding="async" />
        </div>
        <div class="game-card__body">
          <p class="game-card__eyebrow">New · Windsurfing</p>
          <h3>Surfr</h3>
          <p>Catch a gust off Oʻahu, carve across rolling swells and launch into 360s and forward loops.</p>
          <a class="game-action" href="/games/surfr/">Ride the wind <span aria-hidden="true">→</span></a>
        </div>
      </article>

      <article class="game-card game-card--av8n">
        <div class="game-card__media">
          <img src="/images/games/av8n.webp" width="800" height="450" alt="Av8n plane chase over rolling green hills" fetchpriority="high" decoding="async" />
        </div>
        <div class="game-card__body">
          <p class="game-card__eyebrow">New · Flight simulation</p>
          <h3>Av8n</h3>
          <p>Pilot a light aircraft across endless landscapes and tackle ring, chase, and landing challenges.</p>
          <a class="game-action" href="/games/av8n/">Take flight <span aria-hidden="true">→</span></a>
        </div>
      </article>

      <article class="game-card game-card--catchmeifyoucan">
        <div class="game-card__media">
          <img src="/images/games/catchmeifyoucan.webp" width="800" height="450" alt="Catch Me If You Can title screen with Own the Streets and a city map" loading="lazy" decoding="async" />
        </div>
        <div class="game-card__body">
          <p class="game-card__eyebrow">New · Arcade car chase</p>
          <h3>Catch Me If You Can</h3>
          <p>Drive a getaway car through a living city, collect robbers, make the drop-off, and survive the police pursuit.</p>
          <a class="game-action" href="/games/catchmeifyoucan/">Start the chase <span aria-hidden="true">→</span></a>
        </div>
      </article>

      <article class="game-card game-card--siege">
        <div class="game-card__media">
          <img src="/images/games/siege.webp" width="800" height="450" alt="Siege: Iron &amp; Ash title screen" loading="lazy" decoding="async" />
        </div>
        <div class="game-card__body">
          <p class="game-card__eyebrow">New · Tactical strategy</p>
          <h3>Siege: Iron &amp; Ash</h3>
          <p>Command hundreds through breaches, burning streets, and collapsing morale in a three-battle campaign.</p>
          <a class="game-action" href="/games/siege/">Begin the siege <span aria-hidden="true">→</span></a>
        </div>
      </article>

      <article class="game-card game-card--sailing">
        <div class="game-card__media">
          <img src="/images/games/sailing.webp" width="800" height="450" alt="Tideline sailing game welcome screen" loading="lazy" decoding="async" />
        </div>
        <div class="game-card__body">
          <p class="game-card__eyebrow">New · Sailing game</p>
          <h3>Tideline: Race your boat to win</h3>
          <p>Race your sailing boat around obstacles and complete the course to win a medal.</p>
          <a class="game-action" href="/games/sailing/">Begin the sail <span aria-hidden="true">→</span></a>
        </div>
      </article>

      <article class="game-card game-card--golf">
        <div class="game-card__media">
          <img src="/images/games/birdie-bash.webp" width="800" height="450" alt="Birdie Bash title screen" loading="lazy" decoding="async" />
        </div>
        <div class="game-card__body">
          <p class="game-card__eyebrow">Sports · Precision</p>
          <h3>Birdie Bash</h3>
          <p>A compact pixel-golf game with full courses, changing wind, and a timing-driven swing.</p>
          <a class="game-action" href="/games/golfr/">Tee off <span aria-hidden="true">→</span></a>
        </div>
      </article>

      <article class="game-card game-card--asteroids">
        <div class="game-card__media">
          <img src="/images/games/asteroids.webp" width="800" height="450" alt="The Milky War briefing screen" loading="lazy" decoding="async" />
        </div>
        <div class="game-card__body">
          <p class="game-card__eyebrow">Arcade · Keyboard</p>
          <h3>Asteroids</h3>
          <p>Defend the planet through hostile sectors, shifting field conditions, and escalating alien formations.</p>
          <a class="game-action" href="/games/asteroids/">Launch fighter <span aria-hidden="true">→</span></a>
        </div>
      </article>

      <article class="game-card game-card--rogue">
        <div class="game-card__media">
          <img src="/images/games/rogue.webp" width="800" height="450" alt="Rogue browser dungeon view" loading="lazy" decoding="async" />
        </div>
        <div class="game-card__body">
          <p class="game-card__eyebrow">Roguelike · WebAssembly</p>
          <h3>Rogue</h3>
          <p>A Rust-powered dungeon crawl with procedural floors, tactical movement, and a browser-native WASM build.</p>
          <a class="game-action" href="/games/rogue/">Enter the dungeon <span aria-hidden="true">→</span></a>
        </div>
      </article>

      <article class="game-card game-card--sudoku">
        <div class="game-card__media">
          <img src="/images/games/sudoku.webp" width="800" height="450" alt="Sudoku Editor puzzle board" loading="lazy" decoding="async" />
        </div>
        <div class="game-card__body">
          <p class="game-card__eyebrow">Puzzle · Touch friendly</p>
          <h3>Sudoku Editor</h3>
          <p>Generate, edit, and solve puzzles with candidates, undo history, and explainable solving tactics.</p>
          <a class="game-action" href="/games/sudoku/">Open a puzzle <span aria-hidden="true">→</span></a>
        </div>
      </article>

      <article class="game-card game-card--breakout">
        <div class="game-card__media">
          <img src="/images/games/breakout.webp" width="800" height="450" alt="Breakout game in progress with pink bricks" loading="lazy" decoding="async" />
        </div>
        <div class="game-card__body">
          <p class="game-card__eyebrow">Arcade · Keyboard</p>
          <h3>Breakout</h3>
          <p>A clean retro take on the paddle-and-bricks classic. Three lives, one screen, no excuses.</p>
          <a class="game-action" href="/games/breakout/">Break some bricks <span aria-hidden="true">→</span></a>
        </div>
      </article>

      <article class="game-card game-card--pacman">
        <div class="game-card__media">
          <img src="/images/games/pacman.webp" width="800" height="450" alt="Pac-Man maze with dots and ghosts" loading="lazy" decoding="async" />
        </div>
        <div class="game-card__body">
          <p class="game-card__eyebrow">Arcade · Maze chase</p>
          <h3>Pac-Man</h3>
          <p>A compact browser remake of the maze-chase original, built around the familiar dots, ghosts, and tight corners.</p>
          <a class="game-action" href="/games/pacman/">Start the chase <span aria-hidden="true">→</span></a>
        </div>
      </article>
    </div>

  </section>
</div>
{{< /rawhtml >}}
