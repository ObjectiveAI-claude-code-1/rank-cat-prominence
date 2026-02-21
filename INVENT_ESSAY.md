
# rank-cat-prominence

## Purpose

There is a simple question at the heart of this function: is this a picture of a cat, or is this a picture of something else that happens to have a cat in it?

That distinction sounds easy enough to make, but it turns out to be remarkably nuanced. Consider two photographs. In the first, a tabby cat sits on a windowsill, bathed in afternoon light, gazing directly into the camera. In the second, a wide shot captures a bustling street market, and somewhere near the bottom-left corner, a cat is curled up beneath a vendor's table. Both images contain a cat. But only one of them is truly about the cat. The purpose of rank-cat-prominence is to evaluate a collection of cat images and sort them according to how powerfully and unmistakably the cat asserts itself as the subject of each image.

This matters because people searching for pictures of cats want to see cats. They want the cat to be the thing they encounter when they look at an image — not something they have to squint to find or mentally extract from a noisy background. A well-ranked set of cat pictures should open with images where the cat is immediate, arresting, and undeniable, and should trail off toward images where the cat is incidental or easy to miss. The function serves anyone curating, filtering, or presenting cat imagery and wanting the results to feel deliberate and satisfying rather than haphazard.

## Inputs

The function accepts a set of cat images. These may vary enormously in style, setting, and composition. Some may be tightly cropped portraits taken with professional cameras. Others may be casual smartphone snapshots of a living room where a cat is lounging on a couch among pillows, blankets, and other domestic clutter. Still others might be outdoor scenes — gardens, alleyways, farmyards — in which a cat appears somewhere within a broader landscape. The function does not filter out images or make binary keep-or-discard decisions. Instead, it considers every image it receives and produces a ranking from most prominent to least prominent, placing each image along a continuous spectrum of how strongly the cat registers as the subject.

## Use Cases

The most immediate use case is search and discovery. When a user searches a photo library for cat pictures, the results are far more useful if the strongest, most cat-forward images appear first. Rather than presenting results in an arbitrary order and hoping the user scrolls long enough to find what they want, a prominence-ranked feed puts the most satisfying images at the top.

A second use case is content curation. Someone assembling a gallery, a social media post, or a publication about cats benefits from being able to quickly identify which images in a large pool are the most striking and cat-centric. The function acts as a first pass, surfacing the images that are most obviously and compellingly about their feline subject.

A third use case is quality control. In a dataset of images labeled as cat pictures, some entries may technically contain a cat but fail to deliver on the implicit promise of that label. Ranking by prominence helps identify which images in a collection are genuinely fulfilling their role as cat pictures and which are only marginally so.

## Qualities for Evaluation

Properly ranking images by cat prominence requires evaluating three interconnected but distinct qualities. Each captures a different dimension of what it means for a cat to be the subject of an image, and together they form a complete picture of prominence.

### Visual Dominance

The first quality is visual dominance — the sheer physical presence of the cat within the frame. This is the most immediate and intuitive dimension. A cat that occupies a large portion of the image is, all else being equal, more prominent than one that occupies a sliver of it. A cat positioned near the center of the frame tends to feel more like the subject than one pushed to the far edge. Visual dominance asks how much space the cat claims and how centrally it is situated within the boundaries of the image.

However, visual dominance alone is not sufficient. A blurry, poorly lit cat can fill an entire frame and still fail to feel like a compelling subject, while a smaller but sharply rendered cat in a well-composed scene can feel utterly commanding. Dominance is the foundation, but it is not the whole story.

### Compositional Focus

The second quality is compositional focus — the degree to which the image's visual structure directs the viewer's attention toward the cat. This goes beyond how large the cat is and asks how the image is arranged around it. Does the lighting favor the cat? Is the cat in sharp focus while the background falls away into a soft blur? Do leading lines, contrast, or framing naturally guide the eye to where the cat sits? Compositional focus captures the difference between a cat that happens to be in front of a camera and a cat that has been — whether by intention or by luck — presented as the clear subject by the way the photograph is structured.

This quality is what allows a cat to rank highly even when it appears within a larger scene. A cat sitting at the end of a long hallway, perfectly centered, lit by a shaft of light, can feel like the absolute subject of the image despite occupying a modest fraction of the frame. Conversely, a cat that fills half the image but competes with a chaotic background of bright objects and visual noise may feel less focused and less clearly presented as the subject. Compositional focus captures whether the image is working with the cat or against it.

### Subject Clarity

The third quality is subject clarity — the overall, instinctive readability of the image as being about the cat. This is the most holistic of the three qualities and acts as a synthesis. When a viewer glances at an image for just a moment, what do they perceive it to be a picture of? If the answer is immediately and unambiguously "a cat," subject clarity is high. If the answer is "a kitchen" or "a park" or "a group of people" and the cat is something noticed only on a second or third look, subject clarity is low.

Subject clarity accounts for the surrounding context in a way the other two qualities do not fully capture on their own. An image can have reasonable visual dominance and decent compositional focus, but if the scene is so busy, so full of competing elements of interest — other animals, people, text, vivid objects — that the cat does not register as the point of the image, then prominence suffers. Subject clarity is the final arbiter: it asks whether, after everything else is considered, the image reads unmistakably as a picture of a cat.

## Conclusion

These three qualities — visual dominance, compositional focus, and subject clarity — work together to capture the full meaning of prominence. Dominance establishes the cat's physical claim on the frame. Compositional focus evaluates whether the structure of the image supports and elevates that claim. Subject clarity delivers the final verdict on whether the image, taken as a whole, is truly and obviously about the cat. An image that scores highly across all three is one where the cat is not just present but unmistakable — where no viewer could look at the photograph and wonder what it is a picture of. That is the standard against which rank-cat-prominence measures every image it evaluates.
