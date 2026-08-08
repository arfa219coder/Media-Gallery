# Media-Gallery
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Trail Gallery</title>
</head>
<body>

  <header>
    <h1>Trail Gallery</h1>
    <nav>
      <a href="#gallery">Gallery</a>
      <a href="#video">Video</a>
      <a href="#about">About</a>
    </nav>
  </header>

  <hr>

  <main>

    <h2 id="gallery">Photos from the Trail</h2>

    <!-- Image 1: figure + figcaption -->
    <figure>
      <img src="https://picsum.photos/id/1018/600/400"
           alt="A wide mountain valley with a winding river and pine forest on both banks"
           width="600" height="400">
      <figcaption>The valley floor, photographed just after sunrise.</figcaption>
    </figure>

    <!-- Image 2: figure + figcaption -->
    <figure>
      <img src="https://picsum.photos/id/1015/600/400"
           alt="A narrow river cutting through a steep, forested mountain gorge"
           width="600" height="400">
      <figcaption>The river narrows here before it drops into the gorge below.</figcaption>
    </figure>

    <!-- Image 3: figure + figcaption -->
    <figure>
      <img src="https://picsum.photos/id/1019/600/400"
           alt="A rocky mountain ridge partially covered in snow under a clear sky"
           width="600" height="400">
      <figcaption>The final ridge before the summit, still holding snow in late spring.</figcaption>
    </figure>

    <!-- Image 4: plain img, no figure -->
    <img src="https://picsum.photos/id/1039/600/400"
         alt="A wooden footbridge crossing a shallow stream surrounded by trees"
         width="600" height="400">

    <!-- Image 5: plain img, no figure -->
    <img src="https://picsum.photos/id/1043/600/400"
         alt="A dirt hiking trail leading through a dense pine forest"
         width="600" height="400">

    <!-- Image 6: plain img, no figure -->
    <img src="https://picsum.photos/id/1044/600/400"
         alt="A wide open meadow with tall grass and distant mountains on the horizon"
         width="600" height="400">

    <!-- Decorative image -->
    <img src="https://picsum.photos/id/1050/600/40"
         alt=""
         width="600" height="40">

    <hr>

    <h2 id="video">Trail Walkthrough Video</h2>

    <video controls
           poster="https://picsum.photos/id/1018/600/400"
           width="600" height="400">
      <source src="https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4" type="video/mp4">
      Your browser does not support embedded video. You can
      <a href="https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4">download the trail walkthrough video</a>
      instead.
    </video>

  </main>

  <hr>

  <footer id="about">
    <p>&copy; 2025 Trail Gallery. Photos for demonstration purposes only.</p>
  </footer>

</body>
</html>
