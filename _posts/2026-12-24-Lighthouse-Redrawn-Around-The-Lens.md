---
layout: post
title: "Lighthouse: Redrawn Around the Lens"
tags: project
image: https://michaelmassie.com/assets/img/lighthouseLens.png
---
*A new look for the map that tells me if my friends are in harm's way, inspired by the glass at the top of the tower.*

![The new Lighthouse mark: a hand-drawn lens outline around a dark dot with a red and blue fringe](https://michaelmassie.com/assets/img/lighthouseLens.png)

This summer I shared [Lighthouse](https://github.com/mmassie/lighthouse), a map that overlays live natural disaster data on the places my friends live. It worked, but its icon was exactly what you'd expect: a little striped lighthouse with beams coming off the top.

For the redesign, I went looking for a better idea, and found it inside the tower.

## The lens is the good part

A lamp on its own throws light in every direction, and most of it is wasted. In the 1820s, the French physicist Augustin-Jean Fresnel worked out how to fix that. Instead of one enormous, heavy piece of glass, he used rings of thin prisms, each one bending a bit of stray light back toward the horizon. The same flame could suddenly be seen from much farther away.

That's also what this app is for. Fires, storms, earthquakes and smoke are all out there as public data, scattered in every direction. Lighthouse gathers it up and points it at one question: is anyone I care about near this?

So the lens became the logo.

## Getting to simple

The first versions were too literal, with stacked prisms, concentric rings and faceted glass. They were tidy, but they felt cold. I wanted something that looked drawn by a person.

What stuck is a wobbly, brush-drawn outline of the lens with a single dot for the lamp. The red and blue slipping out from behind the dot are a nod to what prisms do to light at the edges. I tried adding the facets back in, and a full rainbow, and each time the plain one was better. The only change it needed was a thicker outline.

## The rest of the app followed

- **Color.** Butter yellow, dark ink, and the red and blue from the prism now run through the whole app, in light and dark mode.
- **An opening screen.** Add it to an iPhone home screen and it opens on the lens, full screen.
- **A new map.** The base map is now OpenStreetMap.
- **A lock.** You can encrypt your contacts with a passphrase, so a copy hosted online only holds scrambled data.

What hasn't changed is the point of it. Most days it says "all clear," and you close the tab.

[Github Link](https://github.com/mmassie/lighthouse)
