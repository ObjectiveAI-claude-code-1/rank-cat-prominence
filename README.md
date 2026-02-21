# rank-cat-prominence

Ranks cat images by how prominently the cat asserts itself as the subject of each image. The core question: is this a picture **of** a cat, or a picture of something else that happens to **contain** a cat?

## Input

An array of two or more cat images. These can vary in style, setting, and composition — tightly cropped portraits, casual smartphone snapshots, outdoor scenes, or anything in between. Every image in the array is evaluated and ranked; nothing is filtered out.

```
[image, image, image, ...]
```

## Output

A vector of scores, one per input image, summing to approximately 1. Higher scores indicate greater cat prominence. The scores place every image on a continuous spectrum from most prominent (the cat is immediate and undeniable) to least prominent (the cat is incidental or easy to miss).

## What It Evaluates

The function assesses three distinct qualities to determine how prominently the cat registers as the subject of each image.

### Visual Dominance

How much physical presence does the cat have in the frame? This considers the proportion of the image the cat occupies and where it is positioned. A cat that is large and centrally placed commands more visual dominance than one that is small, tucked into a corner, or pushed to the periphery. This is the most immediate and intuitive dimension of prominence — whether the cat has a strong physical claim on the space of the image.

### Compositional Focus

Does the image's visual structure direct the viewer's attention toward the cat? This evaluates elements like lighting, sharpness of focus, depth of field, contrast, and framing. A cat sharply rendered against a softly blurred background, or naturally highlighted by the way the scene is arranged, demonstrates strong compositional focus. This quality is what allows a cat to rank highly even within a larger environment — and what can diminish a large cat that competes with visual clutter. It captures whether the photograph is working with the cat or against it.

### Subject Clarity

At a glance, does the image read as a cat picture? This is the most holistic quality — the instinctive, gut-level verdict on whether the cat is the unmistakable point of the photograph. An image with high subject clarity leaves no doubt about what it is a picture of. An image with low subject clarity might technically contain a cat, but a viewer's first impression would be of a room, a landscape, a crowd, or some other scene in which the cat is secondary. Subject clarity accounts for competing elements — other animals, people, text, prominent objects — that can dilute the cat's role as subject.

## Use Cases

- **Search and discovery**: Surface the most cat-forward images first when a user searches a photo library for cat pictures, putting the most satisfying results at the top.
- **Content curation**: Quickly identify the most striking, cat-centric images from a large pool when assembling a gallery, social media post, or publication.
- **Quality control**: Audit a dataset labeled as cat pictures to find which images genuinely deliver on that label and which only marginally contain a cat.

## Key Principle

A cat does not need to fill the entire frame to rank well. A cat photographed within a larger environment can still be the unmistakable subject if the composition, focus, and context support it. What matters is not the absolute size of the cat, but whether the image — taken as a whole — reads as a picture of a cat.
