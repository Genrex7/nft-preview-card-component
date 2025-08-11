# Frontend Mentor - NFT preview card component

This is a solution to the [NFT preview card component](https://www.frontendmentor.io/challenges/nft-preview-card-component-SbdUL_w0U) challenge on [Frontend Mentor](https://www.frontendmentor.io/). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Frontend Mentor - NFT preview card component](#frontend-mentor---nft-preview-card-component)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
  - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Useful resources](#useful-resources)
  - [About Me](#about-me)

## Overview

## The challenge

The challenge is to build out this preview card component and get it looking as close to the design as possible.

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![](/preview.jpg)

### Links

- Solution URL: [Github/NFT-preview-card-component](https://github.com/Genrex7/nft-preview-card-component)
- Live Site URL: [Frontend-Mentor/NFT-preview-card-component](https://nft-preview-card-component-sigma-lake.vercel.app/)

## My process

### Built with

- ![Vite][vite]
- ![NPM][npm]
- ![HTML][html]
- ![CSS][css]
- ![Tailwind CSS][tailwind-css]
- ![Google fonts][google-fonts]
- ![Flexbox][flexbox]
- ![Mobile-First-Workflow][mobile-first-workflow]

### What I learned

While building this image hover effect, I practiced and explored several advanced CSS concepts:

1. **Layered backgrounds with gradients**

   - Used multiple `radial-gradient()` and `linear-gradient()` layers to create a colorful, abstract overlay effect.

   - Learned how `background-image` can stack multiple gradients, and how transparency blends them together.

2. **Overlay positioning and blending**

   - Positioned overlays absolutely with `top`, `left`, `right`, and `bottom` to cover the image fully.

   - Used `opacity` changes and `pointer-events: none` to ensure overlays don’t block interactions.

3. **Image scaling and rotation on hover**

   - Applied `transform: scale()` and `rotate()` for subtle movement when hovering.

4. **Backdrops and blur effects**

   - Used `backdrop-filter: blur()` on overlays to soften the background content behind them.

   - Combined with semi-transparent backgrounds for a glassy, neon-glow look.

5. **Transition timing and delays**

   - Added delays on specific child elements (like the icon inside the `overlay`) so they fade in slightly after the overlay expands.

### Useful resources

- [Vite - DOCS](https://vitejs.dev/guide/) - This helped me understand how to set up a project using Vite and connect it to my HTML and CSS files.
- [Tailwind CSS - DOCS](https://tailwindcss.com/docs/installation/using-vite) - This helped me understand how to use tailwind css for styling the html page.
- [Google Fonts](https://fonts.google.com/) - A great resource for importing fonts easily and making text look unique.
- [Gradient Generator](https://colorgradient.dev/gradient-generator/) - This helped me to generate useful radial and linear gradients

## About Me

- ![Frontend Mentor][frontendmentor] - [@Genrex7](https://www.frontendmentor.io/profile/Genrex7)
- ![Twitter][x] - [@DeepakKMeena07](https://x.com/DeepakKMeena07)

<!-- BADGES -->

[frontendmentor]: https://img.shields.io/badge/Frontend%20Mentor-3F54A3?style=for-the-badge&logo=frontendmentor&logoColor=white
[vite]: https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white
[npm]: https://img.shields.io/badge/NPM-green?style=for-the-badge&logo=npm&logoColor=white
[html]: https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white
[css]: https://img.shields.io/badge/CSS-639?style=for-the-badge&logo=css&logoColor=fff
[tailwind-css]: https://img.shields.io/badge/Tailwind_CSS-000?style=for-the-badge&logo=tailwind-css&logoColor=00ADFF
[google-fonts]: https://img.shields.io/badge/Google%20Fonts-4285F4?style=for-the-badge&logo=googlefonts&logoColor=white
[flexbox]: https://img.shields.io/badge/Flexbox-violet?style=for-the-badge&logo=css&logoColor=white
[grid]: https://img.shields.io/badge/Grid-000?style=for-the-badge&logo=css&logoColor=white
[mobile-first-workflow]: https://img.shields.io/badge/Mobile%20First%20Workflow-000?style=for-the-badge&logo=mobile&logoColor=white
[x]: https://img.shields.io/badge/twitter-000?style=for-the-badge&logo=x&logoColor=white
