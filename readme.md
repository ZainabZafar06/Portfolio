# Building a Responsive Portfolio Site with Vanilla JavaScript (No Frameworks)

As part of my Web Development internship at Arch Technologies, one of my first deliverables was a personal portfolio website. The brief was simple on the surface — build a site to showcase my background, skills, and projects — but I wanted to use it as a chance to get genuinely comfortable with plain HTML, CSS, and JavaScript, without reaching for a framework to do the heavy lifting.

This post walks through how the site works under the hood: the theming system, the responsive navigation, and two small JavaScript features (scroll-reveal animations and a typing effect) that make the page feel more polished than a static page usually does.

## Starting Point: A Design Pivot

My first instinct was to build something that looked like a code editor — a dark sidebar, monospace labels, a "developer tool" aesthetic. It was fun to build, but after stepping back, it didn't actually serve the site's purpose: helping a recruiter or reviewer quickly understand who I am and what I've built. I ended up keeping the dark theme and sidebar navigation, but simplified the structure into a more conventional one-page layout with clear sections. It was a good reminder that "interesting to build" and "easy for your audience to use" aren't always the same thing.

## A Single Source of Truth for Theming

Instead of scattering hex codes throughout the CSS, every color, font, and key dimension is defined once using CSS custom properties on `:root`:

```css
:root{
  --bg:#11131a;
  --surface:#181b25;
  --border:#2a2f3d;
  --text:#e7e5e0;
  --text-muted:#8b90a0;
  --accent:#ff8a3d;
  --accent-2:#5ec8ff;
  --radius:12px;
  --mono:'JetBrains Mono', monospace;
  --display:'Space Grotesk', sans-serif;
  --body:'IBM Plex Sans', sans-serif;
}
```

Every other rule in the stylesheet references these with `var(--name)` instead of hardcoding values. The payoff: if I want to tweak the accent color or swap a font, it's a one-line change instead of a find-and-replace across hundreds of lines.

## A Responsive Sidebar Without a Framework

The sidebar is fixed on desktop, but on screens under 780px it needs to act like a slide-out mobile menu instead. That's handled with a CSS transform plus a small bit of JS that toggles a class:

```js
const navToggle = document.getElementById('navToggle');
const sidebar = document.getElementById('sidebar');
const overlay = document.getElementById('sidebarOverlay');

navToggle.addEventListener('click', () => {
  sidebar.classList.toggle('open');
  overlay.classList.toggle('open');
});

overlay.addEventListener('click', () => {
  sidebar.classList.remove('open');
  overlay.classList.remove('open');
});
```

The hamburger button toggles an `.open` class on both the sidebar and a dark background overlay. Clicking the overlay (i.e., tapping outside the menu) closes everything again — a small detail, but it's the kind of thing that makes a mobile menu feel finished rather than half-built.

## Scroll-Reveal Animations with IntersectionObserver

Each section of the page fades and slides into view as you scroll to it. Rather than listening to `scroll` events and doing math on every pixel (which gets expensive fast), I used the `IntersectionObserver` API, which only fires when an element actually enters or leaves the viewport:

```js
const revealEls = document.querySelectorAll('.reveal');

const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      revealObserver.unobserve(entry.target);
    }
  });
}, { threshold: 0.15 });

revealEls.forEach(el => revealObserver.observe(el));
```

Every block that should animate starts with a `.reveal` class (hidden and offset via CSS). As soon as 15% of it is visible, it gets a `.visible` class, which a CSS transition animates into place. I unobserve each element right after it's revealed — there's no reason to keep watching something that's already done animating.

## Highlighting the Active Section While Scrolling

The sidebar also needs to know which section you're currently looking at, so it can highlight the matching link. Same API, different configuration:

```js
const sections = document.querySelectorAll('main section[id]');
const links = document.querySelectorAll('.nav-links a');

const setActive = (id) => {
  links.forEach(l => l.classList.toggle('active', l.getAttribute('href') === '#' + id));
};

const navObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => { if (entry.isIntersecting) setActive(entry.target.id); });
}, { rootMargin: '-45% 0px -50% 0px' });

sections.forEach(s => navObserver.observe(s));
```

The trick here is the `rootMargin`. By shrinking the effective "viewport" the observer cares about down to a thin band near the middle of the screen, a section only counts as "active" once it's roughly centered — which feels much more natural than highlighting a link the instant any pixel of a section appears at the bottom of the screen.

## A Typing Effect, Built From Scratch

The hero section includes a small code snippet that appears to type itself out, character by character. The core idea is to split the source HTML into an array of either single characters or whole tags, then reveal one unit at a time:

```js
function typeWriter(html, el){
  const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  if (reduced) { el.innerHTML = html; return; }

  let i = 0;
  const speed = 8;
  const chars = html.split(/(<[^>]+>)/g).filter(Boolean);
  let buffer = '';

  function step(){
    if (i < chars.length){
      buffer += chars[i];
      el.innerHTML = buffer + '<span class="cursor"></span>';
      i++;
      setTimeout(step, chars[i-1].startsWith('<') ? 0 : speed);
    }
  }
  step();
}
```

Splitting on `/(<[^>]+>)/g` means HTML tags get inserted instantly as whole units, while regular characters are revealed one at a time with a short delay — so you get a typing animation without ever leaving a tag half-open. Before any of that runs, it checks the `prefers-reduced-motion` media query and, if the user has that setting on, just renders the final text immediately instead of animating it.

## What I'd Do Differently Next Time

This project was a good reminder that a lot of "framework features" — reactive-feeling UI updates, smooth scroll animations, responsive navigation — are very achievable with plain JavaScript once you know the right browser APIs. If I were extending this further, I'd probably split the CSS/JS into separate files as the project grows, since a single HTML file starts to feel cramped past a certain size. For a small, single-purpose site like this one, though, keeping everything in one file made it easy to review and deploy.

