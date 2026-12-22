---
title: "Open Source"
layout: single
excerpt: "Open source by Serdar Doğruyol: creator of Kemal, the iyi programming language, and gcry, plus Crystal core team work, Crystal for Rubyists, cryload, tren, and fast-http-server."
sitemap: true
permalink: /open_source
author_profile: false
---

I started contributing to open source in 2013 and never stopped. Over the years I've created and maintained programming languages, web frameworks, runtimes, and developer tools downloaded over **5 million times**.

<div class="project-card">
  <div class="project-card__header">
    <h2 class="project-card__title"><a href="https://kemalcr.com/">Kemal ⚡</a></h2>
    <span class="project-card__role">Creator &amp; Maintainer</span>
  </div>
  <p class="project-card__tagline">Fast, Effective, Simple Web Framework</p>
  <p class="project-card__desc">The most popular web framework for Crystal. Built from scratch to combine Ruby's expressiveness with C-like performance. Maintained since 2015.</p>
  <ul class="project-card__stats">
    <li>3,900+ GitHub stars</li>
    <li>5M+ total downloads</li>
    <li>Powers hundreds of production apps worldwide</li>
  </ul>
  <div class="project-card__links">
    <a href="https://kemalcr.com/">Website &rarr;</a>
    <a href="https://github.com/kemalcr/kemal">GitHub &rarr;</a>
  </div>
</div>

<div class="project-card">
  <div class="project-card__header">
    <h2 class="project-card__title"><a href="https://iyi.dev">iyi 🪶</a></h2>
    <span class="project-card__role">Creator</span>
  </div>
  <p class="project-card__tagline">A friendly, fast programming language for people and their agents</p>
  <p class="project-card__desc">A compiled programming language that keeps Crystal's expressive syntax while compiling each module against its dependencies' declarations rather than their bodies, enabling parallel separate compilation and fast rebuilds.</p>
  <ul class="project-card__stats">
    <li>Module-level separate compilation</li>
    <li>Crystal-inspired syntax</li>
    <li>Content-hashed build cache</li>
  </ul>
  <div class="project-card__links">
    <a href="https://iyi.dev">Website &rarr;</a>
    <a href="https://github.com/iyilang/iyi">GitHub &rarr;</a>
    <a href="https://packs.iyi.dev">Package Registry &rarr;</a>
  </div>
</div>

<div class="project-card">
  <div class="project-card__header">
    <h2 class="project-card__title"><a href="https://github.com/sdogruyol/iyl">iyl 🎯</a></h2>
    <span class="project-card__role">Creator &amp; Maintainer</span>
  </div>
  <p class="project-card__tagline">HTTP load testing that tells the truth</p>
  <p class="project-card__desc">A CI-first HTTP load tester written from scratch in pure <code>iyi</code> with zero third-party dependencies. Measures honest user-facing latency (eliminating coordinated omission), bisects service capacity with <code>find-limit</code>, supports traffic stages and post-clock JSON assertions, and ships as a single static binary across Linux, macOS, and Windows.</p>
  <ul class="project-card__stats">
    <li>6,000 lines of pure iyi</li>
    <li>Zero third-party packages</li>
    <li>2–5 MB static binaries &amp; GitHub Action</li>
  </ul>
  <div class="project-card__links">
    <a href="https://github.com/sdogruyol/iyl">GitHub &rarr;</a>
    <a href="https://github.com/sdogruyol/iyl/releases">Releases &rarr;</a>
  </div>
</div>

<div class="project-card">
  <div class="project-card__header">
    <h2 class="project-card__title"><a href="https://github.com/sdogruyol/wtop">wtop ⏪</a></h2>
    <span class="project-card__role">Creator &amp; Maintainer</span>
  </div>
  <p class="project-card__tagline">A Windows resource monitor that can go back in time</p>
  <p class="project-card__desc">A resource monitor for the Windows terminal, written in <code>iyi</code> in the spirit of btop. It keeps the last hour with its processes, so you can jump back to a spike and see what caused it, and it finds who holds a port or has a file open.</p>
  <ul class="project-card__stats">
    <li>An hour of process history</li>
    <li>Single 870 KB exe</li>
    <li>No admin rights or driver</li>
  </ul>
  <div class="project-card__links">
    <a href="https://github.com/sdogruyol/wtop">GitHub &rarr;</a>
    <a href="https://github.com/sdogruyol/wtop/releases">Releases &rarr;</a>
    <a href="/what-was-that-spike-building-wtop">Read the post &rarr;</a>
  </div>
</div>

<div class="project-card">
  <div class="project-card__header">
    <h2 class="project-card__title"><a href="https://github.com/sdogruyol/gcry">gcry ♻️</a></h2>
    <span class="project-card__role">Creator &amp; Maintainer</span>
  </div>
  <p class="project-card__tagline">Crystal's native garbage collector, written in Crystal</p>
  <p class="project-card__desc">A conservative mark-sweep garbage collector built from scratch in pure Crystal. Designed to eliminate Crystal's dependency on Boehm GC while delivering competitive throughput, low RSS, and built-in runtime diagnostics.</p>
  <ul class="project-card__stats">
    <li>Pure Crystal (no C extensions)</li>
    <li>~89% of Boehm throughput</li>
    <li>~0.95x RSS on Linux</li>
  </ul>
  <div class="project-card__links">
    <a href="https://github.com/sdogruyol/gcry">GitHub &rarr;</a>
  </div>
</div>

<div class="project-card">
  <div class="project-card__header">
    <h2 class="project-card__title"><a href="https://crystal-lang.org/">Crystal 💎</a></h2>
    <span class="project-card__role">Core Team Member (since 2018)</span>
  </div>
  <p class="project-card__tagline">Ruby-inspired, statically typed, compiled to native code</p>
  <p class="project-card__desc">One of 14 Core Team members worldwide. Contributing to language design, standard library evolution, and ecosystem growth.</p>
  <div class="project-card__links">
    <a href="https://crystal-lang.org/">Website &rarr;</a>
    <a href="https://github.com/crystal-lang/crystal">GitHub &rarr;</a>
  </div>
</div>

<div class="project-card">
  <div class="project-card__header">
    <h2 class="project-card__title"><a href="https://github.com/sdogruyol/cryload">cryload 🏋️</a></h2>
    <span class="project-card__role">Creator &amp; Maintainer</span>
  </div>
  <p class="project-card__tagline">CI-first HTTP load testing</p>
  <p class="project-card__desc">An HTTP load tester built in Crystal designed to fail CI builds when latency or error regressions occur — single binary, honest latency histograms, and structured JSON output.</p>
  <div class="project-card__links">
    <a href="https://github.com/sdogruyol/cryload">GitHub &rarr;</a>
  </div>
</div>

<div class="project-card">
  <div class="project-card__header">
    <h2 class="project-card__title"><a href="https://www.crystalforrubyists.com/">Crystal for Rubyists 📖</a></h2>
    <span class="project-card__role">Author</span>
  </div>
  <p class="project-card__tagline">Free community book for Ruby developers</p>
  <p class="project-card__desc">A free book helping Ruby developers transition smoothly to Crystal — covering syntax, static typing, concurrency with fibers, macros, and practical patterns.</p>
  <div class="project-card__links">
    <a href="https://www.crystalforrubyists.com/">Read Free &rarr;</a>
  </div>
</div>

<div class="project-card">
  <div class="project-card__header">
    <h2 class="project-card__title"><a href="https://github.com/sdogruyol/tren">tren 🔗</a></h2>
    <span class="project-card__role">Creator</span>
  </div>
  <p class="project-card__tagline">SQL as first-class methods for Crystal</p>
  <p class="project-card__desc">Write plain SQL and call it as first-class typed methods in your Crystal application. Zero ORM overhead, no magic — just clean, composable database queries.</p>
  <div class="project-card__links">
    <a href="https://github.com/sdogruyol/tren">GitHub &rarr;</a>
  </div>
</div>

<div class="project-card">
  <div class="project-card__header">
    <h2 class="project-card__title"><a href="https://github.com/sdogruyol/fast-http-server">fast-http-server 🚀</a></h2>
    <span class="project-card__role">Creator</span>
  </div>
  <p class="project-card__tagline">Zero-configuration command line HTTP server</p>
  <p class="project-card__desc">A super fast, zero-configuration static file and prototype HTTP server written in Crystal.</p>
  <div class="project-card__links">
    <a href="https://github.com/sdogruyol/fast-http-server">GitHub &rarr;</a>
  </div>
</div>

<div class="callout-card">
  <h3>Support Open Source Work</h3>
  <p>All of these projects are built and maintained in the open. You can explore every repository on <a href="https://github.com/sdogruyol">GitHub</a> or support ongoing work via GitHub Sponsors.</p>
  <a href="https://github.com/sponsors/sdogruyol" class="cta-button">Sponsor on GitHub &rarr;</a>
</div>
