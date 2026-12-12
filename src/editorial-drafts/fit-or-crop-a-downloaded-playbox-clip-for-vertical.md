---
title: "Fit or Crop a Downloaded Playbox Clip Into a Vertical Frame"
description: "Make a local vertical copy of a Playbox video, compare a fitted canvas with a crop, and review the full movement before exporting."
publishDate: "2027-01-15"
updatedDate: "2027-01-15"
category: "Practical Guides"
readTime: "6 min read"
answer: "Use a fitted vertical canvas when the story depends on both sides of a downloaded Playbox clip. Use a filled crop when the action stays inside a narrow part of the original frame."
keywords: ["Fit or Crop a Downloaded Playbox Clip Into a Vertical Frame","Practical Guides"]
accent: "blue"
sources:
  - name: "Adobe Premiere Help: Transform effects"
    url: "https://helpx.adobe.com/premiere/desktop/add-video-effects/effects-and-transitions-library/transform-effects.html"
  - name: "Adobe Premiere Help: Auto Reframe overview"
    url: "https://helpx.adobe.com/premiere/desktop/add-video-effects/commonly-used-effects/auto-reframe-overview.html"
---

Use a fitted vertical canvas when the story depends on both sides of a downloaded Playbox clip. Use a filled crop when the action stays inside a narrow part of the original frame. Review the clip from start to finish in either version. A crop that looks good on the opening frame can cut off the hand or object that makes the last moment understandable.

This guide starts with a saved clip you have the right to edit. The editorial sketch uses a fictional, fully clothed adult designer. All the changes described here can happen in a separate local video editor. Keep your original clip and create a named copy for the new frame shape.

## Decide what needs to stay visible for the whole movement

Suppose a landscape clip shows a designer in a dark coat placing a folded fabric sample on a table. At the start, the face is near the middle of the frame. The important object enters from the side, and the final view includes the fabric and the designer's hand. A crop that preserves only the middle can make the gesture difficult to understand even if the subject's face stays sharp.

Look at the starting pose, the largest sideways movement, and the end of the action. Pause on each point and identify which detail carries the story. It might be a face, the object that moves, or the moment a hand touches a surface. Write the answer in one sentence. “Keep the hand and the swatch visible from first contact to release” gives you a useful review criterion.

If the clip is mostly a stationary portrait, a center or carefully positioned crop may succeed with little movement. If the important objects sit far apart, favor a fitted copy during the first comparison. It keeps the edges of the original while you decide whether the smaller image area works in a portrait layout.

## Compare a fit with a fill

Adobe's Premiere documentation distinguishes cropping and changing how the picture fits or fills a frame. In most editors, a fit preserves the whole picture and places unused canvas around it. With a wide clip in a tall frame, that canvas is above and below the picture. A fill expands the clip enough to cover the whole canvas and leaves part of the original beyond the sides.

<img src="/assets/editorial-fit-or-crop-a-downloaded-playbox-clip-for-vertical.webp" alt="Illustrated adult designer in a formal coat beside a table, shown as a fitted wide picture and as a tight portrait crop that excludes the table." width="1110" height="555" loading="lazy" decoding="async" style="max-width:100%;height:auto;" />

The fitted example shows the adult designer and the table together. The filled example makes the designer much larger and leaves the table outside the frame. Use the same point in the source clip when comparing these two results, so a change in the actor's pose does not affect your judgement.

For an example with square pixels, think of a 1,920 by 1,080 landscape source and a 1,080 by 1,920 destination. Fitting the source to the destination width uses a picture height of about 608 pixels. Filling the height uses a narrower slice of the original, about 32 percent of its width if the crop is centered and unrotated. Encoders and editors can round dimensions. Those example numbers explain why far-edge action can disappear, and the final exported frame deserves its own visual check.

In a local check for this guide, a 1,280 by 720 solid-color synthetic input was processed into 360 by 640 fit and fill previews. The fitted frame showed black at the top and bottom, while the filled version had source color at both edges. That checks the geometry of the local FFmpeg filter example on a simple source. It does not predict picture quality or the movement in an individual clip.

## Make the fitted version useful on a tall screen

Start a new project or timeline with the destination aspect ratio. Place the original clip, keep its proportions, and scale it until the full width is visible. Center it first. Open the preview at a reading size similar to the place where the clip will appear. If both the actor and the swatch remain easy to see, keep the full picture rather than making further changes for their own sake.

Choose a plain background if the blank area needs treatment. Keep it quiet enough that the source image remains dominant. You can use the open vertical space for a clearly related title or captions when those are part of your intended output. Keep them readable and avoid covering the point where the important action happens.

If the subject becomes too small in the fitted layout, decide whether a tighter landscape crop could preserve the main action before placing it inside the vertical frame. A moderate crop may save some scale while retaining the edge where the hand moves. Keep at least one version without the crop in your working project so you can inspect what disappeared.

## Review the crop while the subject moves

For a filled version, fix the shape first and position the crop around the main action. Preview from at least a little before the action starts. Then watch until it has fully resolved. A crop that centers a face at rest may not follow a hand reaching sideways. Change the horizontal position before resorting to a more aggressive zoom.

If your editor can automatically reframe, inspect its proposed movement as an edit. Premiere's help describes matching a project or sequence to a new aspect ratio with its reframing tools. If a crop suddenly moves across the face to follow a bright background object, adjust its position or use a steadier manual choice. A pause in the framing can make a deliberate movement easier to see.

When there are two separate actions on opposite sides, a single crop can be a poor fit. A well-framed wide picture inside the vertical canvas can let viewers see both without making the edit pan unexpectedly. You can also choose a different excerpt if one completed action fits a taller view.

## Reopen the exported vertical file

Check frame shape, stretching, captions, and the important moments in exactly the file you intend to use. Compare it with the saved original at the same timestamps. If the actor's hand disappears when the scene reaches the table, the crop fails your earlier criterion. Return to the project and shift the framing or use the fitted version.

Name the export so it stays distinct from the landscape source. Keep both files when different destinations need different shapes. Start the next conversion by choosing one movement you need to preserve, then compare the fitted and cropped versions at the moment that movement uses the most room.
