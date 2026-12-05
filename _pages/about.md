---
layout: about
title: Home
permalink: /

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false

social: 
  enabled: true
  icons:
    - type: email
      url: mailto:paterne.bashige@kuleuven.be
    - type: file
      url: /assets/pdf/CV_Bashige.pdf

selected_papers: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

<style>
  /* 1. Hide the default "About" title */
  header.post-header .post-title {
    display: none;
  }
  
  /* 2. Style for social icons */
  .social {
    padding-right: 10px; 
  }
  
  /* 3. Name heading: Cormorant Garamond, a classic serif */
  .home-name {
    font-family: "Cormorant Garamond", Georgia, serif;
    font-size: 2.9rem;
    font-weight: 500;
    letter-spacing: -0.01em;
    margin: 0 0 2rem;
  }
  .home-name strong {
    font-weight: inherit;
  }

  /* 4. Profile picture */
  .profile img {
    border-radius: 0 !important; /* sharp corners */
  }

  /* 5. Two columns: text on the left, picture on the right.
        Paragraphs keep clear of the picture column even below it. */
  @media (min-width: 576px) {
    .post article > .profile {
      width: 26%;
      margin-left: 1.75rem;
    }
    .post article .clearfix > p,
    .post article .clearfix > .home-name {
      margin-right: calc(26% + 1.75rem);
    }
    /* Name centered over the text column (not the whole page) */
    .home-name {
      text-align: center;
    }
  }

  /* Wide screens: the text column is exactly as wide as the last sentence
     (".home-last"), so that sentence fits on one line; the photo sits right
     next to the text and the whole block is centered on the page. */
  @media (min-width: 992px) {
    .post article {
      width: max-content;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
    }
    .post article > .profile {
      width: 250px;
    }
    .post article .clearfix > p,
    .post article .clearfix > .home-name {
      margin-right: calc(250px + 1.75rem);
    }
    /* Everything except the last sentence takes the width it is given,
       instead of setting it */
    .post article .clearfix > * {
      contain: inline-size;
    }
    .post article .clearfix > .home-last {
      contain: none;
    }
  }

  /* 6. Contact info, with a separator line above */
  .contact-wrapper {
    clear: both;           /* Forces it below the profile picture */
    width: 100%;
    text-align: center;
    margin-top: 4rem;
    padding-top: 1.5rem;
    border-top: 1px solid var(--global-divider-color);
    color: var(--global-text-color-light);
    font-size: 0.8rem;
    line-height: 1.7;
  }
  .contact-wrapper strong {
    display: block;
    color: var(--global-text-color);
    font-weight: 700;
    letter-spacing: 0.12em;
    margin-bottom: 0.4rem;
  }

  @media (max-width: 576px) {
    .home-name { font-size: 2.3rem; }
  }
</style>

<h1 class="home-name"><strong>Bashige</strong> Musholombo</h1>

Welcome to my website! I am currently a PhD candidate in Economics at [KU Leuven](https://feb.kuleuven.be/research/economics/economics), advised by [Christian Pröbsting](https://sites.google.com/site/proebstingchristian/home). Previously, I completed graduate studies at [Goethe University Frankfurt](https://www.gsefm.eu/home), the [University of Bonn](https://www.econ.uni-bonn.de/en), and [Paris 1 Sorbonne](https://economie.pantheonsorbonne.fr/).

My fields of interest are Macroeconomics, International Macroeconomics and Political Economy.

My research is funded by a fundamental research grant from the [Research Foundation - Flanders](https://www.fwo.be/en/).
{: .home-last}

<div class="contact-wrapper">
  <strong>CONTACT INFORMATION</strong>
  Department of Economics<br>
  Room 02.158, Naamsestraat 69<br>
  3000 Leuven, Belgium
</div>
