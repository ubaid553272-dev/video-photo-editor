<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Photo + Video Editor</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #111; color: #fff; }
    header { padding: 1rem; background: #222; text-align: center; font-size: 1.5rem; }
    main { display: flex; flex-wrap: wrap; justify-content: center; gap: 2rem; padding: 2rem; }
    section { background: #1c1c1c; padding: 1rem; border-radius: 10px; width: 45%; min-width: 320px; }
    canvas, video { max-width: 100%; border-radius: 10px; background: #000; }
    input[type="file"] { margin: 1rem 0; }
    button { margin: 0.5rem; padding: 0.5rem 1rem; border: none; border-radius: 5px; background: #00b894; color: #fff; cursor: pointer; }
    button:hover { background: #019874; }
    label { display: block; margin-top: 0.5rem; }
    input[type="range"] { width: 100%; }
  </style>
</head>
<body>
  <header>📸🎬 Photo + Video Editor</header>
  <main>
    <section>
      <h2>Photo Editor</h2>
      <input type="file" id="photoUpload" accept="image/*" />
      <canvas id="photoCanvas"></canvas><br>
      <label>Brightness <input type="range" id="brightness" min="0" max="2" step="0.1" value="1"></label>
      <label>Contrast <input type="range" id="contrast" min="0" max="2" step="0.1" value="1"></label>
      <button onclick="downloadImage()">Save Photo</button>
    </section>

    <section>
      <h2>Video Editor</h2>
      <input type="file" id="videoUpload" accept="video/*" />
      <video id="videoPlayer" controls></video><br>
      <label>Speed <input type="range" id="speed" min="0.5" max="2" step="0.1" value="1"></label>
      <button onclick="applySpeed()">Apply Speed</button>
    </section>
  </main>

  <script>
    const photoCanvas = document.getElementById('photoCanvas');
    const ctx = photoCanvas.getContext('2d');
    let img = new Image();

    document.getElementById('photoUpload').addEventListener('change', e => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        img.onload = () => {
          photoCanvas.width = img.width;
          photoCanvas.height = img.height;
          ctx.drawImage(img, 0, 0);
        }
        img.src = ev.target.result;
      }
      reader.readAsDataURL(file);
    });

    function renderImage() {
      ctx.filter = `brightness(${document.getElementById('brightness').value}) contrast(${document.getElementById('contrast').value})`;
      ctx.drawImage(img, 0, 0);
    }

    document.getElementById('brightness').addEventListener('input', renderImage);
    document.getElementById('contrast').addEventListener('input', renderImage);

    function downloadImage() {
      const link = document.createElement('a');
      link.download = 'edited.png';
      link.href = photoCanvas.toDataURL();
      link.click();
    }

    // Video controls
    const video = document.getElementById('videoPlayer');
    document.getElementById('videoUpload').addEventListener('change', e => {
      const file = e.target.files[0];
      if (!file) return;
      video.src = URL.createObjectURL(file);
    });

    function applySpeed() {
      video.playbackRate = parseFloat(document.getElementById('speed').value);
    }
  </script>
</body>
</html>
