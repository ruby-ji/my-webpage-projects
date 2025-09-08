<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Homework Assignment</title>
</head>
<body>
    <h1>Your Name Here</h1>
    <p>My favorite hobby is reading books.</p>
    <img src="https://via.placeholder.com/150" alt="Favorite Superhero or Celebrity">
    <button onclick="alert('Hello! This is a simple alert triggered by your button.')">Click Me!</button>
</body>
</html>

body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    margin: 0;
    padding: 0;
}

header {
    background-color: #4CAF50;
    color: white;
    text-align: center;
    padding: 20px;
}

h1 {
    font-size: 36px;
}

.hobby-section {
    margin: 20px;
    padding: 20px;
    background-color: white;
    border-radius: 8px;
}

.image-section {
    text-align: center;
    margin-top: 20px;
}

.styled-button {
    display: block;
    width: 200px;
    padding: 10px;
    margin: 20px auto;
    font-size: 18px;
    background-color: #008CBA;
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
}

.styled-button:hover {
    background-color: #007B9A;
}

Chat gpt : 
function showAlert() {
    alert("Hello! This is a simple alert triggered by your button.");
}


#Chat gpt help : 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>YouTube Video Player</title>
</head>
<body>
    <h1>YouTube Video Player</h1>

    <!-- Embed YouTube Video -->
    <iframe id="videoPlayer" width="560" height="315" 
        src="https://www.youtube.com/embed/dQw4w9WgXcQ?enablejsapi=1" 
        frameborder="0" allow="autoplay; encrypted-media" allowfullscreen>
    </iframe>

    <br>
    <!-- Play/Pause Button -->
    <button onclick="playPause()">Play/Pause</button>

    <!-- Mute/Unmute Button -->
    <button onclick="muteUnmute()">Mute/Unmute</button>

    <script>
        var player;

        // Function to create the YouTube player
        function onYouTubeIframeAPIReady() {
            player = new YT.Player('videoPlayer');
        }

        // Function to play or pause the video
        function playPause() {
            if (player.getPlayerState() == YT.PlayerState.PLAYING) {
                player.pauseVideo();
            } else {
                player.playVideo();
            }
        }

        // Function to mute or unmute the video
        function muteUnmute() {
            if (player.isMuted()) {
                player.unMute();
            } else {
                player.mute();
            }
        }

        // Load YouTube Iframe API
        var tag = document.createElement('script');
        tag.src = "https://www.youtube.com/iframe_api";
        var firstScriptTag = document.getElementsByTagName('script')[0];
        firstScriptTag.parentNode.insertBefore(tag, firstScriptTag);
    </script>
</body>
</html>
