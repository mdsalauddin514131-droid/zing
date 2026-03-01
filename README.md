<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zing - Premium Social</title>
    <style>
        body { font-family: 'Segoe UI', sans-serif; margin: 0; background-color: #121212; color: white; }
        header { background-color: #1e1e1e; padding: 15px; text-align: center; font-size: 26px; font-weight: bold; border-bottom: 2px solid #333; }
        .container { max-width: 500px; margin: auto; padding: 15px; }
        .upload-section { background: #1e1e1e; padding: 20px; border-radius: 15px; margin-bottom: 20px; }
        textarea { width: 92%; background: #2c2c2c; border: none; border-radius: 10px; padding: 15px; color: white; font-size: 16px; margin-bottom: 10px; }
        .buttons { display: flex; gap: 10px; margin-bottom: 10px; }
        .file-btn { background: #333; padding: 10px; border-radius: 8px; cursor: pointer; flex: 1; text-align: center; font-size: 14px; }
        .post-btn { background: #007bff; color: white; border: none; padding: 12px; border-radius: 10px; width: 100%; font-size: 18px; font-weight: bold; cursor: pointer; }
        .post { background: #1e1e1e; padding: 15px; border-radius: 15px; margin-top: 15px; }
        .post h4 { margin: 0 0 10px 0; color: #007bff; }
        .post img, .post video { width: 100%; border-radius: 10px; margin-top: 10px; }
    </style>
</head>
<body>
<header>ZING</header>
<div class="container">
    <div class="upload-section">
        <textarea id="postText" placeholder="What's on your mind?"></textarea>
        <div class="buttons">
            <label class="file-btn">📷 Photo <input type="file" id="pIn" accept="image/*" hidden></label>
            <label class="file-btn">🎥 Video <input type="file" id="vIn" accept="video/*" hidden></label>
        </div>
        <button class="post-btn" onclick="send()">Post Now</button>
    </div>
    <div id="feed"></div>
</div>
<script>
    function send() {
        const text = document.getElementById('postText').value;
        const feed = document.getElementById('feed');
        const postDiv = document.createElement('div');
        postDiv.className = 'post';
        let html = `<h4>User</h4><p>${text}</p>`;
        const photo = document.getElementById('pIn').files[0];
        if(photo) { html += `<img src="${URL.createObjectURL(photo)}">`; }
        const video = document.getElementById('vIn').files[0];
        if(video) { html += `<video controls src="${URL.createObjectURL(video)}"></video>`; }
        postDiv.innerHTML = html;
        feed.prepend(postDiv);
        document.getElementById('postText').value = "";
    }
</script>
</body>
</html>
