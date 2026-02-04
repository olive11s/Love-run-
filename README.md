# Love-run-
<style>
    /* ... (previous styles) ... */
    
    #player {
        position: absolute; 
        bottom: 15%; /* Lifted slightly for better visibility */
        width: 60px; 
        height: 60px;
        font-size: 50px; 
        display: flex; 
        justify-content: center; 
        align-items: center;
        transition: left 0.15s cubic-bezier(0.175, 0.885, 0.32, 1.275); 
        z-index: 1000; /* High z-index to stay on top */
        transform: translateX(-50%);
        pointer-events: none;
    }

    .entity { 
        position: absolute; 
        font-size: 45px; 
        transform: translateX(-50%); 
        z-index: 500; /* Higher than road, lower than player */
    }

    /* Add this to make sure the game area is the coordinate parent */
    #game-area {
        position: relative;
        width: 100%;
        height: 100%;
        background: #2f3640;
        overflow: hidden;
    }
</style>

<script>
    // Ensure the player is positioned immediately on load
    window.onload = () => {
        updatePlayerPos();
    };

    function updatePlayerPos() {
        const player = document.getElementById('player');
        player.style.left = lanes[currentLane] + '%';
        // Debugging: Force visibility
        player.style.display = 'flex';
        player.style.opacity = '1';
    }

    // Inside handleCollision, make sure the books/keys are removed properly
    function handleCollision(entity, type) {
        if (type === 'good') {
            tickets++;
            document.getElementById('tickets').innerText = tickets;
            updateUI();
            if (tickets >= 15) win();
        } else if (type === 'power') {
            activateBoost();
        } else if (type === 'bad' && !isInvincible) {
            gameActive = false; 
            // Give a slight delay so she sees what hit her
            setTimeout(() => {
                alert("The books caught you! Deep breaths... try again ❤️");
                location.reload();
            }, 100);
        }
        entity.remove();
    }
</script>
