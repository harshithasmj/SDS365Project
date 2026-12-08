---
title: Investigating Home-Country Advantage in Professional Tennis
layout: minimal
---

<style>
  figure.chart { margin: 2rem 0; }
  figure.chart h3 { margin-bottom: 0.75rem; }
  figure.chart img { width: 100%; height: auto; display: block; }
  figure.chart figcaption {
    font-size: 0.9rem;
    color: #444;
    line-height: 1.5;
    margin-top: 0.5rem;
    padding-left: 0.75rem;
    border-left: 3px solid navy;
  }
  .key-question {
    border-left: 4px solid navy;
    padding: 0.5rem 1rem;
    margin: 1.5rem 0;
    color: navy;
    font-weight: 600;
  }
</style>

<img src="assets/images/banner.jpg" style="width:100%; height:340px; object-fit:cover; border-radius:8px; margin-bottom:1.5rem;" alt="Multiple-exposure photograph of a tennis player's swing">

# Does Playing at Home Help in Tennis?

### An Analysis of ATP and WTA Match Outcomes from 2022–2026

#### Andrew Wei · Harshitha Sriramoju · Saif Farooq · Sparsh Kumar

## Introduction

In football or baseball, a roaring home crowd and a familiar stadium are well-known advantages. Tennis is different. It's one player against another, and the crowd has to stay quiet during points. So does playing in your home country still help? We looked at about 25,000 professional matches on the men's (ATP) and women's (WTA) tours from 2022 to late 2026, across 131 tournaments in 48 countries, to find out.

<div class="key-question">
Accounting for player ranking, tournament level, and surface, do tennis players have an advantage when playing in their home country versus playing abroad?
</div>

## Takeaway 1: Home players win less than half the time

Home players won just 46% of men's matches and 44.8% of women's matches against foreign opponents. The reason is who they're up against as home players are usually ranked lower than their opponents, partly because tournaments invite local players in with wildcards (special entries for players who haven't qualified on ranking). Ranking is by far the best predictor of who wins, so we accounted for that.

## Takeaway 2: Once rankings are accounted for, home advantage is small but real in close matches

Across all matches, the advantage is only about 1 to 2 percentage points, which could be chance. But in close matchups, it grows. When two players were ranked within 25 spots of each other, home players won about 55% of the time, where rankings alone predicted about 50%. The result was the same when both players were in the world's top 50.

<figure class="chart">
  <img src="assets/images/00001a.png" alt="Bar chart comparing home players' actual win rates with rankings-based predictions. Home players beat predictions in close matchups.">
  <figcaption>
    <strong>How to read this:</strong> navy bars show how often home players actually won. Grey bars show how often rankings alone say they should have won. A navy bar above its grey bar means the home player beat expectations. Black lines show the margin of error. Only matches with exactly one home player are included.
  </figcaption>
</figure>

We chose these groups of matches after looking at the data, and they overlap, so treat this as a strong hint, not a final answer. We also couldn't measure things like travel fatigue or crowd noise.

## In Summary

Playing at home gives tennis players a small nudge, most noticeable in close, high-level matches, but rankings still decide most results.

Home crowd is more likely to help in a toss-up than to rescue an underdog. Tennis crowds have to stay quiet during points, so it makes sense that the advantage is smaller than in team sports. Our results are a strong hint, but not a significant conclusion. Future work could use better measures of player skill, such as Elo ratings or recent form, and cover more seasons to see whether the pattern holds over time. Factors like injuries, travel fatigue and crowd support would also give a fuller picture.
